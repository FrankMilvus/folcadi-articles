---
layout: post
title: "Green tests, wrong behaviour: what a behavioural review caught"
description: "A clean analyzer and green tests still hid a cursor that could forward to the wrong chat, an Enter that ran twice, and a test that failed one minute a day."
tags: flutter, testing, showdev, folcadi
published: true
canonical_url: https://frankmilvus.github.io/folcadi-articles/articles/2026-12-20-behavioural-review-flutter-keyboard-cursor.html
image: https://raw.githubusercontent.com/FrankMilvus/folcadi-articles/main/images/2026-12-20-behavioural-review-flutter-keyboard-cursor.png
---

Everything compiled. The analyzer reported no issues. Both test suites were
green, apart from one known failure that was already present before the change.
On paper, Folcadi's keyboard-driving update was ready to ship.

Then the review pass asked a different question: what happens when someone
actually presses the keys?

That question turned up a set of defects that no automated check had noticed. A
recipient picker could quietly point its keyboard cursor at a different row than
the one highlighted. One press of Enter could run two actions at once. Two
features had claimed the same shortcut. A quiet-hours test failed for exactly
one minute a day. And a desktop notification change had switched on call cards
for Linux, even though calls were documented as mobile-only.

None of these were compile errors or failed assertions. They were behaviours
that build, run, and quietly do the wrong thing.

## What a behavioural review is

Automated tests answer the questions you thought to ask. A behavioural review
tries the questions you did not write down: what has focus when the key arrives?
What order did two loads finish in? What happens at the edge of the list or the
last second of the day? What else sits behind the flag we just widened?

For Folcadi's keyboard-cursor sweep, the pass used parallel read-only reviewers
over disjoint slices of the change, followed by one strict rule: every medium or
high finding had to be re-checked by hand against the real code before anyone
called it a defect. The reviewers were looking for problems, not editing the
code. Keeping finding and fixing separate made it easier to disagree, and the
disagreements were often the most useful part.

The starting baseline was healthy: no analyzer issues, a passing test suite on
both the app and the server, clean formatters, and even a localization parity
check at six languages. The defects below were hiding behind all of that.

## The picker that re-sorted itself under your finger

Picture choosing a friend from a list, pressing Enter, and discovering the app
sent your photo to a group instead. That was the shape of the first defect.

The forward sheet has two sections: groups and friends. It loaded them
independently, and each loader cleared the loading flag as soon as it finished.
The friends usually came back first, so the sheet rendered a friends-only list
while the groups were still on the way. When the groups arrived, they were
prepended above the friends — and every keyboard cursor position shifted down
with them.

Nothing crashed. The highlight simply moved onto a different row than the one
the person had chosen. A keyboard user who moved to a friend and pressed Enter
could select a group, and the message would go to the wrong conversation. That
is a privacy problem as much as a UI bug: the app must send content exactly
where the person pointed.

The fix was to make the list final before a cursor can exist. Both loads are
awaited together, and only then does the sheet render. Two smaller guards
followed the same idea: the highlighted row is snapshotted at build time so a
filter change cannot make activation read a different row, and the search field
owns Enter while it has focus. Typing a name and pressing Enter should never
toggle a recipient in the list behind the keyboard.

## One Enter, two actions

The second defect was about who receives a key press. A keyboard cursor often
listens for keys globally, while the rest of the app uses the normal focus
system: if a button or text field is focused, Enter activates it. Those two
paths are not exclusive in the way it is easy to assume.

In this framework, a global key handler runs first, but it cannot stop the
focus system from also acting on the same key afterwards. So with the cursor on
a row and a small button focused elsewhere on the screen, one Enter could run
both: activate the highlighted row and press the focused button.

The concrete example was an account switcher. The cursor sat on "Sign out all"
while the account row's remove button had focus. Pressing Enter opened two
confirmations stacked on top of each other. A person sees one action, a
confirmation, and then a second dialog appearing behind or after it.

The rule that fixed it is simple to state: if a focused control inside the
route already owns Enter, the list cursor leaves Enter alone. The cursor still
moves with the arrow-style chords and still activates rows when nothing else has
focus, but one key press never belongs to two features.

## Two shortcuts, one chord

Every keyboard-driven app eventually hits a shortcut collision. This one was
found by looking at the controls that can be on screen at the same time.

Removing a saved account in the switcher used **Alt+X**. Ignoring an incoming
call used the same chord. Individually, both worked and both were documented.
Together, with a call ringing and the switcher open, one press did both: the
account removal confirmation opened behind the call screen, leaving the person
confused about what they had just agreed to.

Global key handlers are additive. Each feature only sees its own condition and
no feature knows what another has bound. The fix was to give Ignore its own
chord — **Alt+N** — and update every place that described it: the incoming-call
overlay, the built-in cheat sheet, the static help page, the keyboard reference
and the tests. The account switcher kept Alt+X exclusively.

The lesson is not "use more obscure keys". It is that a shortcut needs one
clear owner, and the collision test has to try the combinations a real session
produces, not each screen in isolation.

## The test that failed for one minute a day

One test failed rarely enough that it looked like noise. It checked that quiet
hours emit no desktop notification, using the window 00:00–23:59.

The quiet-hours rule is not "inside that minute range": the start is inclusive
and the end is exclusive. At 23:59 the end is exclusive, so for the single
minute between 23:59:00 and 23:59:59 the test was outside the window and
failed. The rest of the day, it passed. A test that fails once a day, in a time zone you
are not watching, reads as a flaky test.

It was not flaky. It was a boundary reported honestly by a test that happened to
sit on it. The fix was to build the window around the current time — two hours
before to two hours after — so it stays inside quiet hours whatever the clock
says, while keeping the overnight branch covered.

When a test fails occasionally, the first question is what state is different at
that moment. Empty lists, single items, midnight, a repeated key and a second
load finishing late are all more useful suspects than "the test runner is
random".

## The notification flag that did two jobs

The last catch came from widening one capability on the Linux desktop. Message
notifications were enabled on a desktop platform by broadening a "can this
platform show a local notification?" check. That looked like one small
condition, and the message path worked.

But the same check also guarded call notifications. Linux started showing a
button-less "Incoming call" card beside the in-app ring, and a "Missed call"
card when it ended. The desktop support notes said calls remain mobile-only, and
the change's own notes claimed the same thing. The code and the documentation
disagreed, and nobody noticed until the review read both.

The fix was to keep the wider capability for messages and make the incoming and
missed call helpers return early on non-mobile platforms. The broader lesson is
worth keeping: a capability check is not a product decision. When a flag is
widened, every branch behind it is part of the change, whether or not it was in
the diff you had in mind.

## Why green tests missed all of this

Each defect had a clear reason to escape the suite:

- The picker tests started from already-loaded data. None raced two loaders.
- The cursor test activated a row directly. None pressed Enter while a button
  had focus.
- Shortcut tests checked one feature at a time. None opened the switcher with a
  call ringing.
- The quiet-hours test used the middle of the day, not the boundary.
- The notification test exercised messages, not the call helpers.

These are all normal test shapes. They are also why a green build is a starting
point, not a verdict. A test proves that the assertions you wrote pass; it says
nothing about the assertions you did not think to write.

One disagreement during the review was settled by reading the framework source
itself rather than trusting either reviewer's memory. That is a useful default
when two people have confident, opposite answers about event ordering: find the
line that dispatches the event and read it.

## Rules worth keeping

1. **Event routing beats local handlers.** Know who else sees the key before
   deciding what your handler does with it.
2. **Make data final before the cursor exists.** A list that can change under a
   highlighted row will eventually act on the wrong row.
3. **Snapshot what you will act on.** Validate the count and the action against
   the same list.
4. **One owner per shortcut.** Test combination states, not only single screens.
5. **Test boundaries on purpose.** Midnight, the last item, the first frame and
   the second load are where the quiet bugs live.
6. **Separate finding from fixing.** Hand-verify findings before changing code,
   then add a regression test that fails before the fix.

## What you can expect now

The user-facing result is smaller than the story behind it, which is usually a
sign the fixes are in the right place:

- In the forward, share and add-members pickers, the keyboard cursor stays on
  the row you see. Activating it sends to the recipient you highlighted.
- Typing in the search field only types. Enter submits the search, not a hidden
  row action.
- When a button has focus, Enter presses that button once, not the button and a
  list row at the same time.
- **Alt+X** removes a saved account in the switcher; ignoring a call is
  **Alt+N**, and the help sheet says so.
- On Linux the desktop shows message notifications, while call cards stay on
  mobile as documented.
- The quiet-hours check no longer fails at the last minute of the day.

If you have not tried driving Folcadi with the keyboard yet, the
[chat keyboard cursor](https://frankmilvus.github.io/folcadi-articles/articles/2026-12-17-keyboard-focus-ring-flutter-chat.html)
is the place to start. The Linux notification behaviour is described in
[why the desktop stayed silent until recently](https://frankmilvus.github.io/folcadi-articles/articles/2026-12-17-linux-desktop-notifications-flutter.html).

## For developers

The common thread in these fixes is that the app mixes two key-delivery
mechanisms: raw `HardwareKeyboard` handlers for global shortcuts and the Flutter
focus tree for text fields and buttons. The
[`HardwareKeyboard`](https://api.flutter.dev/flutter/services/HardwareKeyboard-class.html)
class runs raw handlers first and then dispatches to the focus tree
unconditionally, so returning `true` from a raw handler cannot suppress a focused
button's `Enter`. The shared list cursor now checks
`FocusManager.instance.primaryFocus` against `FocusScope.of(context)`; if focus
belongs to a control inside the route, it yields `Enter` instead of claiming it.

The picker fixes live in the loader and build path. Both recipient loads are
combined with `Future.wait` before `_loading` is cleared, so the flat row list
is complete before any cursor index can exist. Each build snapshots the filtered
rows and uses the same snapshot for `itemCount` and the activation callback,
closing the window where a filter change between frames could read a different
index. Search fields get their own `FocusNode`, and the cursor's `canHandle`
callback returns false while that field has focus.

The shortcut collision was resolved by moving the incoming-call Ignore action
from `main+X` to `main+N` in the overlay, the hotkey help group, the static help
page, the keyboard reference and the tests, leaving `main+X` exclusively for
the account-switcher row action. The quiet-hours test now builds its window as
`now - 2h` to `now + 2h`, preserving the overnight branch. The desktop
notification gate keeps `isLocalNotificationsSupported` for message display,
while the incoming-call and missed-call notification helpers return early when
the platform is not mobile; the socket listener's gate was aligned to the
capability it actually needs.

Verification was clean after the changes: `flutter analyze` had no issues,
`flutter test` passed with only the pre-existing unrelated failure (confirmed on
a clean worktree at the parent commit), and new widget tests cover the loader
ordering, search-field Enter ownership, and Enter yielding to a focused control.
Both the app and server suites, formatting and localization parity were green.

## FAQ

### Why can green tests hide bugs?

Because tests only check the assertions that were written. Races between two
loads, focus ownership when a key arrives, shortcut combinations, and clock
boundaries are rarely in the happy-path assertions. A behavioural review looks
for those situations explicitly.

### Why can't a Flutter raw keyboard handler stop a button from also seeing Enter?

Raw handlers run before focus dispatch, but the framework still sends the key
through the focus tree afterwards. Returning true from the raw handler cannot
cancel the focused control's activation. Check whether a control in the route
owns focus and yield the key instead.

### How do I tell a flaky test from a real boundary bug?

Reproduce the failure at the edge instead of at the middle: end of day, last
list item, empty list, immediate repeat. Compare against a clean checkout at the
same commit, and ask what state is true only at that moment. In this pass, the
"flaky" quiet-hours test was failing honestly at the one minute where the end
of the window became exclusive.
