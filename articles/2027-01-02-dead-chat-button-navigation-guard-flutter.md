---
layout: post
title: "The chat button that did nothing: a Flutter route guard"
description: "A duplicate-route guard meant to stop double taps also swallowed a real one. How chat navigation in a Flutter app learns to pop back to the chat underneath."
tags: flutter, ux, showdev, folcadi
published: true
canonical_url: https://frankmilvus.github.io/folcadi-articles/articles/2027-01-02-dead-chat-button-navigation-guard-flutter.html
image: https://raw.githubusercontent.com/FrankMilvus/folcadi-articles/main/images/2027-01-02-dead-chat-button-navigation-guard-flutter.png
---

Open someone's chat. Open their profile from the chat menu. Tap **Chat** on that profile. Nothing happens. Not an error, not a spinner, not a double push — the button simply does nothing, as if it were painted on.

The same dead button showed up on a bot profile opened from its chat header: **Start chat** looked alive, took the tap, and silently did nothing. From the contacts list or search, the very same buttons worked. The difference was not the button or the person — it was whether the chat was already sitting underneath the profile.

That turned out to be a bug about **the lifetime of a guard**. This is the story of why the button was dead, why the fix was to make the navigation helper look at the route stack instead of a flag, and what generalises from the change.

## How a "chat opened twice" guard gets written

A chat screen is heavy: history, media, presence, read receipts. Tapping a contact row twice quickly — or hitting Enter on a highlighted row and then tapping it — can start two pushes before the first route has finished animating. Without a guard you end up with two copies of the same chat in the stack, and pressing back lands on the same conversation again. That is the kind of paper-cut bug that is cheap to prevent and annoying to explain.

So the app had a one-entry guard: before pushing a chat route, it remembered the conversation it was about to open; a second call for the same conversation returned early; the marker was cleared in a `finally` block when the push completed.

The problem is what "completed" meant.

```dart
// The original shape: the marker outlives the push.
if (openingCounter.contains(conversationId)) return;
openingCounter.add(conversationId);
try {
  await navigator.pushNamed('chat', arguments: args);
} finally {
  openingCounter.remove(conversationId);
}
```

`pushNamed` for a chat does not complete until the chat route is **popped**. In every normal flow that is harmless: the user leaves the chat, the marker clears, nobody asks about that conversation again while looking at a different screen. But the marker was not a "push in flight" flag — it was a chat-is-open flag wearing a push guard's clothes. The moment a second screen sits above the chat, "the push has not completed" is true, and any call that asks to open that same conversation gets the silent early return.

The peer's profile opened from the chat is exactly that second screen. Tapping its **Chat** button runs the same navigation helper with the same conversation — the idiomatic way to reuse navigation in a Flutter app — and the guard, still armed by the chat route two levels down, answers "already opening" and returns. No push. No pop. No feedback. A dead button.

## Two guards doing two different jobs

Once you see the lifetime problem, the fix is not to remove the guard — double taps are still real. It is to separate what the guard is protecting.

There are two distinct questions, and they need different answers:

1. **"Is a push for this conversation already in flight?"** — a short-lived dedupe check, covering the gap between the tap and the route being placed on the stack.
2. **"Is this conversation's chat already mounted in this navigator?"** — a question about the current state of the stack.

The old code tried to answer question 2 with the flag from question 1, which is why it could not tell "opening right now" from "open, but covered by a profile". The fix gives each question its own source of truth.

## Asking the navigator what is already there

Flutter's navigation stack is a queryable structure: a route carries its `RouteSettings`, and the app already passes each chat screen a small arguments object with the conversation id on it. That is enough to ask the navigator whether a chat route for this conversation is mounted and active in the same navigator.

When it is, the helper does not push another chat route. It brings the existing route to the front with `popUntil`:

```dart
// Shape of the check, not the app's exact helper names.
final activeChat = mountedChatRouteIn(navigator);
if (activeChat != null && activeChat.conversationId == conversationId) {
  navigator.popUntil((route) => route == activeChat);
  return;
}
```

The behaviour follows from where the mounted chat sits:

- **The chat is the top route.** `popUntil` matches the top route immediately — a no-op instead of a duplicate push.
- **A sub-route covers it** (a profile, the pinned list, a media viewer). The routes above the chat are popped back to it, so the button that looked dead now returns you to the conversation you were already in.
- **A different conversation is open.** Its id does not match, so the new chat opens above the current one as before.

The in-flight flag stays, but only for its own job: between the tap and the route appearing, the same conversation still cannot be pushed twice.

This is the transferable rule, and it is not Flutter-specific: **a dedupe guard should live exactly as long as the operation it dedupes — not as long as the screen that operation opened.** If your guard cannot tell "about to happen" from "happened and still exists", it will eventually swallow a legitimate request.

## Read the identity from the route, not from a notifier

The natural shortcut is to ask the app-wide "which chat is open" state instead of the route. That state exists — it is how the app decides which conversation is on screen for read receipts and presence — but it is deliberately cleared when another screen covers the chat. A covered chat is *not* being viewed; that is the whole point of the visibility signal.

Reading the navigator's route arguments instead gives the assistant three things the selection state cannot:

- it is correct the instant the route is on the stack, even before the chat controller has finished loading;
- it is still correct while the chat is covered by a profile or sub-page;
- it is scoped to the navigator the tap came from, so two navigators cannot confuse each other.

Whatever "identity" a navigation guard relies on should come from the structure that owns the screen — the route — not from a global value that other features legitimately change.

## The bot profile had its own workaround

Bots made the same bug easier to see. A bot profile opened from the chat header showed **Start chat**, but the conversation already existed — the chat was right underneath. The bot profile had learned to pop back to the chat when it knew it came from the chat header, which worked for that one entry point and did nothing for the human profile's **Chat** button.

The fix at the navigation level made the per-screen workaround unnecessary, and the bot profile gained two honest pieces of UI that fall out of the same reasoning:

- **A chat ID row with a copy button**, shown whenever the conversation id is known — opened from the chat, a contact row, or a search result.
- **The action label tells the truth.** When a conversation exists (or the profile was opened from the chat), the button says **Open chat**; only when no conversation exists yet — discovery or search — does it say **Start chat** and create one.

A button labelled *Start chat* that opens the conversation you were just in is a small lie; a button labelled *Chat* that does nothing is a bigger one. Both come from the UI not knowing the state that the navigation layer already had.

## What the tests pin down

The navigation fix is covered as behaviour, not as a flag check:

- **Profile over chat, tap Chat** → the profile is popped, the chat underneath is visible, and no second chat route was pushed. This test fails on the old guard and passes on the new behaviour.
- **Chat on top, request the same chat again** → nothing is pushed, nothing is popped.
- **Rapid double tap** → one chat route, not two; the in-flight guard still holds.
- **A different conversation** → it still opens above the current chat; the route-aware check does not block unrelated chats.
- **Bot profile** → the chat ID row appears with a conversation, stays hidden without one, and **Open chat** pops back to the chat opened from the header.

The first test is the one that matters most: it encodes the bug in a single assertion, so the guard can never quietly grow back to a route-lifetime lock.

## Rules that generalise

Five rules from one dead button:

1. **Guards are scoped to operations, not screens.** A guard that lives for the lifetime of the route it opened becomes a lock on the most common action in the app.
2. **"Open X" means "show X", not "push a copy".** If X is already in the stack, reveal it; if it is the top route, do nothing; do not silently return when X is underneath something.
3. **Read identity from the authoritative structure.** Route arguments survive loading and covering; selection notifiers do not.
4. **A no-op is a bug worth a test.** The dead button did not throw, log or spin. The regression test asserts the navigation result, not that no exception occurred.
5. **Let the label match the state.** *Open chat* vs *Start chat*, and a copyable chat ID when the app already knows it, are cheap ways to make navigation legible.

## Honest edges

The route check only sees chat routes on the navigator the tap was called on; a chat mounted in a different navigator is not detected. It relies on the conversation id being present on the route — every chat push in the app passes it through the same small arguments object, and the bot profile falls back to the id carried by the user when the explicit one is missing. The pop-back keeps the mounted chat's scroll position and state intact; the profile above it is simply closed.

None of this is exotic. It is ordinary imperative navigation in [Flutter's Navigator](https://api.flutter.dev/flutter/widgets/Navigator-class.html), and the fix is a few lines plus a decision about where the guard gets its truth. But "a button did nothing" is rarely a button problem: almost always, some function above it returned early for a reason that was true five seconds ago and is not true now.

If you have built a similar navigation guard in your own app, the interesting question is where its lifetime ends — and whether the same conversation can already be sitting one screen down. For more on how profile surfaces share state with an open chat, see [private contact aliases in a Flutter chat](https://frankmilvus.github.io/folcadi-articles/articles/2026-12-30-private-contact-aliases-flutter.html).
