---
layout: post
title: "Push notifications that follow the account, not the device"
description: "One phone, several saved accounts, one push address. How notifications follow the account you switch to — and why a quick reply can't send as the wrong person."
tags: showdev, flutter, mobile, languageexchange
published: true
canonical_url: https://frankmilvus.github.io/folcadi-articles/articles/2026-12-14-push-notifications-follow-the-account.html
image: https://raw.githubusercontent.com/FrankMilvus/folcadi-articles/main/images/2026-12-14-push-notifications-follow-the-account.png
---

Two accounts, one phone. You are chatting as one person, then you switch to the
other — a personal login and a work login, or two language partners on a shared
device. Perhaps a minute later the phone buzzes. You glance down and the
notification is for the account you just left.

Nothing is broken in the obvious sense: the message arrived, the badge updated,
the phone did its job. But the notification belongs to the wrong moment. It is
addressed to a session you already walked away from, and if you act on it
quickly, before your brain catches up, the app can quietly do the wrong thing
with the right message.

This is the story of making notifications follow the account you are actually
using — and of closing the small gap where a fast reply could go out under the
wrong name.

## What changed for you

If you keep more than one account on the same phone, three things are now true:

- **Your notifications follow the switch.** When you move to another saved
  account, new alerts are addressed to that account from the moment you are in
  it, not a few seconds later.
- **The old account's alerts leave with it.** Switching clears the notifications
  that were waiting in the system tray, so the previous account does not leave a
  pile of tappable cards sitting over the new one.
- **A quick reply cannot be sent as the wrong person.** If an alert somehow
  outlives the account it was meant for, the reply is dropped instead of being
  sent from whoever happens to be signed in now.

None of this changes how notifications look or where they appear. The difference
is whose they are, and when.

## One phone has one push address

It helps to know how a push notification actually reaches you, because the whole
problem comes from a single physical fact.

Every installed copy of the app on a phone has exactly **one address** that the
push service uses to reach it. It is not one address per account. It is one
address for the installation. When you sign in, the server writes down a note
that says, in effect, "this address belongs to this account now." Signing into a
second account does not create a second address; it overwrites the note.

That makes the push address behave less like a device detail and more like an
account badge pinned to the phone. And a badge is only useful if it is reprinted
at the right moment.

## The gap that caused the buzz

The old order was reasonable-looking. The app would finish signing in, publish
the new account, reconnect everything, and then update the server's note about
which account this phone's address belongs to.

The trouble is what happens in between. For a short window the new account is
active on screen while the server's note still points at the old one. A message
that arrives during that window is addressed to the person who just left, and it
lands on a phone that has already moved on. That is the buzz for the wrong
person — brief, easy to dismiss as a glitch, and exactly the kind of thing that
gets worse when switching gets faster.

The fix is a matter of ordering, not of adding a feature: re-point the address at
the incoming account *before* the outgoing session is torn down. Once the new
account is validated, the phone tells the server "this address is now this
account's," and only then does it dismantle the old session. A message racing the
switch is now addressed correctly, because the note was updated first.

If that early update cannot be made — a flaky connection at exactly the wrong
second — the app tries again once the new session is live, so a temporary
failure does not leave the address pointed at the wrong person indefinitely.

## The quick reply that almost said the wrong name

Ordering fixes new notifications. It does not fix the ones already sitting in the
tray.

Picture the older failure: an alert for account A is still visible when you
switch to B. The system tray belongs to the phone, not to the app's session, so
the card stays tappable. You tap it, type a reply, and send. The reply is
composed and transmitted using whatever account is active *now* — B. A message
meant for one person went out from another, and the only clue afterward is the
conversation it landed in.

Two changes make that impossible:

1. **Switch clears the tray.** When a session ends, the app removes the
   notifications that belonged to it, along with any queued tap that was still
   waiting to open something. The old account's alerts do not linger into the new
   one.
2. **Every notification carries the account it belongs to.** The server stamps
   each push with the recipient it was sent for, and notifications the app
   generates itself are stamped with the account that is live at the time. Before
   a reply is encrypted or sent — and before a tap opens a chat — the app compares
   that stamp with the account you are actually in. If they disagree, the action
   is dropped and the stale notification is dismissed.

The second change is the safety net. The first is the fix. Together they mean a
notification can only ever do something in the account it was created for.

## What it feels like now

Switching accounts is quiet. You tap the next saved account, and the screen
becomes that person's world: their chats, their notifications, their unread
counts. Nothing from the previous account follows you across, and nothing from
the new one leaks back.

If you are the sort of person who keeps two accounts open and flips between them
during the day, the difference is small but real: you stop having to mentally
check *which* account a notification was for. The phone already did.

## The honest limits

A few things this does not promise, so the picture stays accurate:

- **A second phone is a second address.** Each installation is bound
  separately. This is about multiple accounts on one device, not multiple
  devices watching one account.
- **The binding is re-established when you sign in.** If you reinstall the app or
  clear its data, the address is re-registered at the next login. There is nothing
  to migrate by hand.
- **The stamp is a guard, not a guarantee about delivery.** A push that never
  arrives is a different problem — networks, battery settings, the operating
  system's own throttling. This work is about *whose* notification it is once it
  arrives.
- **This is one part of keeping accounts apart.** Push is the most visible
  surface, but the same discipline applies to cached messages, drafts, and
  encryption keys, which are scoped per account so one login's data never
  surfaces in another.

## For developers

The interesting part is that "which account owns this?" is asked in two very
different places — at sign-in time and at notification-action time — and the two
answers have to agree.

### One token, one owner

A push service issues one registration token per installation. The backend stores
exactly one user per token, which is what turns the token into an account
identity rather than a device identity. That single-row constraint is the reason
the re-map has to happen *during* the switch and not after it.

### Ordering inside the switch

The sequence for moving from account A to account B is:

1. Validate the target account with the incoming credentials.
2. Re-point the device's push token at the target using the target's credential.
3. Tear down the outgoing session (notifications, socket, presence, cached
   identity).
4. Publish the incoming session (tokens, profile, socket, settings).

Step 2 used to run after step 4. Moving it before step 3 removes the window in
which B is on screen but the token still resolves to A. If step 2 fails, the
post-publish setup retries it, so the ordering is the primary fix and the retry is
the fallback.

### Clearing the tray on teardown

Teardown explicitly cancels every system-tray notification and drops any queued
tap intent before the old session's state is cleared. Without that, a card for A
stays actionable after B is active, and the reply path resolves the token at send
time — so the reply goes out as B. The clear and the stamp solve the same failure
from two ends; either alone leaves a gap.

### Stamping the payload

Every push carries the recipient's account id in its data payload. The generic
send path stamps it centrally, so a new notification type cannot forget it; call
pushes default it as well; and local notifications produced from the live socket
use the current session scope. A tap handler can therefore always ask "is this
mine?" with one comparison:

```dart
// Pseudocode: one comparison, done before anything is encrypted or sent.
final target = payload['account_id'];
final live = await currentAccountId(); // live scope, else persisted active id
if (target != null && live != null && target != live) {
  dismissStale(conversationId);
  return; // the notification belongs to an account that is no longer active
}
```

Two details matter. First, the check runs *before* encryption and *before* the
send, so a mismatch never produces a half-written message. Second, the background
isolate has no live scope, so it resolves the persisted active account id instead
— the same value the rest of the background work already reloads.

Unstamped payloads are allowed through, because there is nothing to compare; they
are treated as a transitional case rather than guessed at.

### Tests that catch the reordering

The bugs here are timing bugs, so the tests are written as races:

- **Mid-fetch switch.** An account is seeded with a row before a switch happens
  while a fetch is in flight. The test asserts the late result does not overwrite
  the new account's data.
- **Six accounts, one eviction mid-refresh.** With six saved accounts, activate
  one and evict another while its token refresh is still running. The rotated
  token must persist under the account that started the refresh and must not
  recreate the evicted account's slot — or the current account's slot. A positive
  control runs the same fixture without the eviction and asserts the write
  actually lands, which is what makes the negative case meaningful.
- **Payload stamp and mismatch guard.** A notification stamped for A, acted on
  while B is live, is dropped and dismissed; a matching stamp proceeds.
- **Backend payload tests.** Message and reaction pushes carry the recipient's
  account id, so the client guard has something to compare.

### Trade-offs

- **Ordering over cleverness.** Re-pointing the token inside the switch is a
  one-line move, but it changes what happens when the network is slow. The retry
  after publish is what keeps the rare early failure from being permanent.
- **The stamp adds a field to every push.** Push data payloads have a size
  budget, so small additions are cheap but not free. One string id is well worth
  the safety.
- **A mismatch drops the action.** That is the correct default for a stale
  notification, but it means a user who taps an old card gets nothing rather than
  a confusing "sent as the wrong person." Dismissing the card makes the outcome
  legible.
- **This is push only.** Account separation for messages, drafts and encryption
  keys lives in the same switch but is a separate set of guarantees; push is just
  the surface a user notices first.
