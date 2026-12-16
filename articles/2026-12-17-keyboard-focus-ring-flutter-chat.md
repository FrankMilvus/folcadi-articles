---
layout: post
title: "A keyboard focus ring that travels between Flutter chat bubbles"
description: "Why a keyboard chat cursor jumped, slipped off-screen, and scrolled twice — and how a single painted ring makes navigation feel like movement."
tags: flutter, ux, showdev, folcadi
published: true
canonical_url: https://frankmilvus.github.io/folcadi-articles/articles/2026-12-17-keyboard-focus-ring-flutter-chat.html
image: https://raw.githubusercontent.com/FrankMilvus/folcadi-articles/main/images/2026-12-17-keyboard-focus-ring-flutter-chat.png
---

Open a long conversation and put the keyboard away for a moment. Now reach for
the arrow-like chords instead: the app draws a focus ring around one chat bubble
at a time, and pressing the next-message key should move that ring to the next
bubble — like sliding a bookmark one line down a page.

For a while it did not feel like that. The highlight jumped to the bottom when
you had scrolled up to read, sometimes left the bubble it was supposed to
follow, sometimes vanished off-screen, and occasionally one key press moved the
ring *and* scrolled the whole chat underneath it. None of those was a broken
feature. They were three separate mistakes in how the cursor, the scroll view,
and the keyboard were talking to each other.

## What keyboard navigation does now

The chat has a message cursor that you drive with the app's main modifier (Alt
by default, Ctrl if you prefer) and **J**/**K**: one moves to the newer bubble,
the other to the older one. The first press does not jump to the newest message
in the whole conversation. It starts on the newest bubble that is actually on
screen, so you can scroll up to read something and navigate from where you are
instead of being yanked back to the bottom.

The highlighted bubble is always kept fully visible. The list scrolls only when
the bubble is clipped at an edge, and then only by the smallest amount that
reveals it; it does not re-centre on every press. When you hold the key down to
walk through a run of messages, the steps snap rather than queueing a scroll
animation behind each one, so the ring cannot outrun the viewport.

The ring itself is a single layer above the list rather than an outline around
each bubble. A normal key press glides it from the old bubble's position to the
new one over a short, eased movement, so the highlight visibly travels instead
of two separate outlines cross-fading. It follows the list while the viewport
scrolls, hugs short bubbles rather than spanning the row, and fades when the
destination is too far away to have been built yet.

Two more rules keep it out of the way. A mouse click or a long press parks the
cursor on the message you touched, so the direct chords act on that message, but
it does not draw the ring — the ring is a keyboard affordance. And if a message
disappears while it is highlighted, the cursor passes to its nearest neighbour
instead of vanishing.

## The jump-to-latest problem

The first symptom was easy to reproduce: scroll up through history, then tap the
button that jumps you to the newest message. The viewport went to the bottom,
which is what you asked for, but an active cursor stayed behind up the history.
The next keyboard step acted on a bubble that was nowhere on screen.

The fix is one line of intent: when an active cursor exists, jumping to the
latest message takes it along. A jump with no cursor still does not create one,
because touching the button should not turn on a keyboard highlight you did not
ask for. The ring animates to the newest bubble as the list slides down to meet
it.

## The reveal arithmetic that was wrong at both edges

Keeping the cursor visible sounds like a single measurement: ask the list where
the row is, scroll to it, done. But a scroll view can reveal a row in two
different ways — aligning its leading edge or its trailing edge — and the
correct target depends on which edge is clipped and which direction the list is
laid out.

The old code mixed those two offsets with the viewport length. That is wrong
for either edge, and especially for a chat list, which is built reversed so that
newest messages sit at the bottom while the scroll offset grows toward history.
In practice the cursor could slip just outside the viewport, usually toward the
newer end, even though the app had a "reveal" step.

The corrected rule does not care which way the list runs. It takes the minimum
and maximum of the two reveal offsets; the row is fully visible while the
current offset sits between them. Two small insets are added at the edges: the
chat's floating header covers the top of the list in some screens, and the
floating composer covers the bottom, so a bubble revealed flush against either
edge would sit behind glass. The reveal target is the smaller of the two
adjustments, clamped to the real scroll range.

## Lazily built rows and the quiet disappearance

A long chat is not built all at once. The list keeps only the rows near the
viewport, which is the point of a lazy list and also a trap for keyboard
navigation: after a manual scroll, or after stepping across a tall photo or
voice bubble, the next message may not be built at all. Asking the scroll view
to reveal an unbuilt row does nothing, and the cursor appears to stop working.

The reveal now detects that case and estimates where the row should be from its
position in the list, moves there so the row materialises, and tries again on
the next frame. It gives up after a few attempts so a far-away cursor from a
manual scroll cannot enter an endless loop. A generation counter makes an older
pending reveal stop as soon as a newer key press arrives, which is what keeps a
queued reveal for an old target from fighting the newest step.

The list also keeps a little more content alive beyond each viewport edge. That
may sound like an implementation detail, but it is what lets a step from a tall
media bubble know where the next bubble is without an extra scroll first.

## One key press, two handlers

The third bug was the most surprising if you were watching the list: pressing
**J** or **K** moved the highlight *and* scrolled the chat by a step underneath
it. The cursor and the page-level scroll scope were both receiving the same key
event.

In Flutter, a raw hardware keyboard handler is not a chain of responsibility
where reporting that it handled the key stops the next listener. The event is
dispatched to every registered handler. So a handler that said "I handled J" could not stop
another handler from also deciding that J meant "scroll the page by 120 pixels".
The old code assumed registration order would make one win. It did not.

The chat's scroll scope now has an explicit switch for the step keys. When the
message cursor owns **J**/**K**, the scope leaves those two chords alone and
still handles its own half-page scrolling keys. The chat builds its scope with
that switch off, so the cursor owns the two step keys outright — even in states
where the cursor is intentionally inert, such as while searching or in
multi-select, where the page uses the half-page chord instead. This is a good
reminder that keyboard handling is about ownership, not about whoever registered
first.

## What the cursor does when the world changes

Messages are not static. They arrive, get edited, get transcribed, get
translated, get deleted, and sometimes the user scrolls away by hand.

- If the highlighted message is deleted, the old cursor position is used to pick
  the nearest surviving neighbour: the older message first, because it slides
  into the deleted bubble's place, and the newer one only if there is no older
  neighbour. The ring snaps to that replacement.
- If the cursor is no longer on screen after a manual scroll, the next **J** or
  **K** re-anchors on the newest visible bubble instead of dragging the list
  back to a stale highlight that the lazy list may already have disposed.
- Focusing the composer clears the cursor, so reply and voice-recording chords
  return to their typing-mode meanings.
- Entering multi-select clears it too; the selection bar owns the screen.
- A message that grows after it was highlighted — a transcription or translation
  appearing inside the bubble — repaints the ring, so the outline stays around
  the new size instead of leaving the old frame behind.

None of these are new gestures. They are the boring edge cases that make a
navigation feature feel trustworthy.

## FAQ

### Does the focus ring work with a mouse?

The cursor can be parked by clicking or long-pressing a bubble so that the
direct chords act on it, but the outline is only drawn for keyboard navigation.
A tap does not leave an outline behind a menu or on a phone screen.

### Why does the first J/K press not go to the newest message?

Because the newest message in the conversation may be far below where you are
reading. Starting on the newest bubble currently visible keeps your place. If
you are already at the bottom, that is the same message either way.

### What happens when I hold the key down?

Repeated steps are treated as key repeat. The viewport and the ring snap from
bubble to bubble instead of restarting an animation every few milliseconds,
which is what stops the highlight from outrunning the screen.

### Does this affect the other keyboard lists in the app?

The chat has a message cursor because a conversation is a custom list. Menus and
other lists use the shared list cursor, which has its own movement and
activation behaviour.

## For developers

The chat cursor is owned by the message-list state and driven by a raw hardware
keyboard handler in the chat page. The implementation lives around four pieces:
reveal math, a lazy-list retry, key ownership, and a small overlay painter.

### Reveal math

A scroll view can align a row in two ways. Instead of assuming which edge is
clipped, the reveal takes both offsets and works with the interval they form:

```dart
final leading = viewport.getOffsetToReveal(box, 0.0).offset;
final trailing = viewport.getOffsetToReveal(box, 1.0).offset;
final low = math.min(leading, trailing);
final high = math.max(leading, trailing);
final visibleTop = low + topInset;
final visibleBottom = high - bottomInset;
```

In a reversed list, alignment `0.0` is the bottom edge, so the min/max form is
direction-agnostic. If the current offset is below `visibleTop` the target is
`visibleTop`; if it is above `visibleBottom` the target is `visibleBottom`;
otherwise nothing moves. The result is clamped to the scroll position's real
min/max extents. The row's render object is read via `ctx.renderObject` rather
than `ctx.findRenderObject`, because a key can briefly point at an element the
lazy list has just deactivated.

### Lazy rows

If the target row is not built, the reveal estimates an offset from its index:

```dart
final ratio = (items.length - 1 - index) / (items.length - 1);
final target = (ratio * maxScrollExtent).clamp(
  position.minScrollExtent,
  maxScrollExtent,
);
```

It jumps to that estimate, schedules another check on the next frame, and stops
after a fixed number of attempts. A reveal generation counter is bumped on
every cursor move so an older scheduled check exits immediately when a newer
target arrives. A discrete step animates the viewport over 140 ms with an
ease-out curve; steps less than 160 ms apart are treated as repeat and jump
directly. The list's scroll cache extent is raised to 600 px so a neighbouring
media bubble (which can be around 300 px tall) is usually built before the next
step needs it.

### Key ownership

`HardwareKeyboard` dispatches a key event to every registered handler, and a
handler returning `true` does not stop the others. The scroll scope therefore
has a `stepKeys` flag: when it is `false`, the scope ignores the **J**/**K**
step keys entirely and leaves them to the cursor, while still handling the
half-page arrow chords. The chat builds its scope with `stepKeys: false`. While
the actions menu is open, the chat handler forwards movement chords to the menu
and consumes them so the page underneath cannot scroll on the same press.

### The traveling ring

The ring is not a border painted by each bubble. It is a `CustomPainter` in a
`RepaintBoundary` overlay above the list, drawn inside an `IgnorePointer` and a
clipped `Stack`. The painter reads the old and new bubble rectangles at paint
time and interpolates between them with an eased progress value; because the
rectangles are live render-box measurements, the ring stays glued to the
bubbles while the viewport animates and during manual scrolls.

Each bubble exposes two keys: one for the full row and one for the bubble body
(media and caption, excluding the sender/forwarded header). The ring is measured
from the bubble body, walks in the 10 px card inset, then out a 4 px gap; a
floating Speak action beside the bubble is trimmed off the side it occupies. Its
corner radius follows the app's message-bubble radius plus that gap, and it is
painted as a soft 6 px halo under a crisp 2 px stroke.

The painter's `repaint` listenable merges the ring's animation controller, the
scroll controller, and the cursor message's own value notifiers (status,
translation, transcription, displayed text, show-original, and the My Space
translation toggle). That last part matters: a bubble can grow inside its own
listener without rebuilding the list, so an outline that only listened to
scroll and the animation would be left at the old height after a transcription
lands.

`_keyboardCursor` separates the cursor target from the visible highlight:
`moveCursor` turns it on, `focusMessage` (pointer) and `clearCursor` turn it
off. The ring travel snapshots the previous cursor id in `_ringFromId`; a
repeated key step snaps the animation, while a normal step runs it for about
190 ms (shortened or skipped when motion is reduced). When the source or
destination rect is missing — a first focus or a long jump past the built range
— the painter fades the ring instead of interpolating through an unknown path.
A deleted message inherits its cursor to the nearest neighbour and snaps the
ring; `focusNewestMessage()` moves an existing cursor to the newest message
before the chat's own jump-to-latest scroll starts and cancels any pending
reveal so the two animations cannot fight.

### Tests

The cursor and scroll-scope widget tests cover the parts that are easy to
regress:

- a cursor walking 20 rows up and 10 back down inside a small viewport, with the
  bubble asserted fully visible at both ends;
- `focusNewestMessage()` doing nothing without a cursor and moving an active
  cursor to the newest bubble;
- a cursor left off-screen by a manual scroll being re-anchored;
- the ring hugging a short bubble, staying inside the row inset on a wide one,
  and excluding the floating Speak action;
- the ring being keyboard-only and hidden after a pointer tap;
- the ring repainting when a transcription grows its bubble;
- `stepKeys: false` swallowing the step keys while the half-page chord still
  scrolls.

The trade-offs are deliberate. The ratio estimate is only an estimate; it works
because the retry loop asks the real render box once the row materialises. The
cache extent is a memory-for-smoothness trade. And keeping the ring in its own
repaint layer costs one extra composited layer but keeps cursor animation from
repainting the message list underneath.
