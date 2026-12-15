---
layout: post
title: "One account, several devices: answer a call once, revoke a lost phone"
description: "Your account on a phone and a laptop: every device rings, the first answer wins, and a lost phone can be signed out from Settings → Devices."
tags: showdev, flutter, privacy, languageexchange
published: true
canonical_url: https://frankmilvus.github.io/folcadi-articles/articles/2026-12-15-one-account-several-devices.html
image: https://raw.githubusercontent.com/FrankMilvus/folcadi-articles/main/images/2026-12-15-one-account-several-devices.png
---

You are signed in on your phone and your laptop. The phone is in your pocket,
the laptop is open on the desk, and a call arrives. Both devices ring. That
part is convenient — right up until you answer on the laptop and the phone
keeps buzzing in your pocket for the next fifty seconds. Or you tap Decline on
the phone, and the call disappears on the laptop too. Or you lose the phone and
discover you cannot even see where your account is signed in, let alone sign
that device out.

None of those is a dramatic failure. Each is a small mismatch between what you
expect an account to be and what a single sign-in actually represents. When the
same account is open on several devices, the real question is no longer "is
this me?" but "which of my devices is this, and what should happen on the
others?"

This is the story of answering that question for calls — so one call rings
everywhere, the first device to answer wins, and the rest stand down — and for
sessions, so the list of where you are signed in is visible and any device can
be signed out, including the phone you no longer have.

## What you can do now

If your account is signed in on more than one device, the rules are simple and
they match how you already expect a phone call to behave:

- **Every device rings, one call is answered.** A new call reaches all your
  signed-in devices. Answer on one and the others stop ringing with a brief
  "Answered on another device" note — not a missed-call card.
- **Decline or hang up from anywhere.** Declining or ending the call on one
  device stops the ringing on the rest. A phone that was still ringing cannot
  cancel the call you have already picked up on your laptop.
- **Busy means busy on that device.** If your laptop is already in a call, an
  incoming call can still ring on your phone. Being busy on one screen no
  longer speaks for every screen.
- **See and end every session.** Settings → Devices lists each place your
  account is signed in, marks the current device, shows when each was last
  active, and offers two actions: terminate one session, or "Terminate all
  other sessions". Terminating a device closes its live connection and removes
  its push registration, so it stops receiving calls and messages immediately.
- **Signing out actually ends the session.** Sign out, remove a saved account,
  or sign out of all accounts, and the session is revoked on the server as
  well as on the screen — even when the short-lived access token has already
  expired and needs a refresh first.
- **A short reconnect grace.** If a live call's media path drops for a few
  seconds, the call shows "Reconnecting…" and keeps trying for up to thirty
  seconds instead of ending at the first failed attempt.

## One call, many screens

Chat messages were always delivered to every device you are signed in on, and
that fan-out is mostly the right default: you want to read a conversation on
whichever screen is in front of you. Calls inherited the same fan-out, but a
ringing phone is not a copied message. Two devices ringing is fine; two devices
both trying to answer is not.

Once you phrase it that way, the missing pieces become obvious. A call needs a
single winner. When one device answers, the others have to be told to stop,
and that stop has to be distinguishable from "the caller hung up" or "you
missed it": an answered-elsewhere notice should never leave a missed-call card
behind. Declining is also an action on the call, not just on that one phone, so
it has to reach the caller and the other ringing devices. And hanging up on the
phone should stop the laptop's ring instead of leaving it ringing in another
room.

The busy case needed the opposite instinct. A blanket rule that "the account
is busy" is convenient until you realise it silences the phone simply because
the laptop is on another call. Busy belongs to the device that is in the call,
not to the account, so the phone still rings while the laptop is talking.

## The phone you cannot find

Losing a phone is the moment when "I am signed in somewhere" stops being an
abstraction. In the old model, sign-out was local: the app forgot its tokens,
but the server still accepted them. A device that disappeared under a sofa
cushion — or into someone else's hand — stayed signed in until its refresh
token aged out. There was no list to look at and no way to cut it off.

Settings → Devices changes that. Each installation that signs in becomes a
session with a name, a platform icon, a last-active time and a current-device
marker. That list is what turns "my account is somewhere" into "my account is
on these three devices, and this one is the phone I no longer have."

Terminating a session is deliberately more than deleting a row. It revokes the
session's credentials, so the next refresh is refused. If the device is online,
its open real-time connection is closed from the server side. Its push
registration is removed too, which is the difference between "the app will
refuse me next time I open it" and "the phone stops lighting up with my
messages right now." Signing in again on the same device replaces its old
entry rather than piling up duplicates, so the list stays a list of devices,
not a history of logins.

Signing out yourself had a quieter version of the same bug. The request to
revoke a session used the current access token as it was in memory; after that
token expired, the request failed, and the longer-lived refresh token was left
valid. The fix is unglamorous: refresh first when necessary, then revoke the
session. "Sign out all" does the same for every saved account at once instead
of waiting on each one in turn.

> This is the same principle as [Push notifications that follow the account,
> not the device](https://frankmilvus.github.io/folcadi-articles/articles/2026-12-14-push-notifications-follow-the-account.html):
> a sign-in is not just a cached badge on the screen. It has an identity on the
> server, and that identity has to move — or end — when the device does.

## A call that flickers back for thirty seconds

Calls already had a way to recover when the network path changed, such as
moving from Wi-Fi to cellular. What they did not have was a state for "the
media stopped, but the call is not over." A few seconds of packet loss or a
brief server blip could exhaust the retry budget, and the call would end with
both people still staring at a connected screen.

Now a live call whose media path drops enters a reconnecting grace. The status
pill and the small call window both say "Reconnecting…", the hang-up button
stays reachable, and the app keeps the connection and microphone alive while it
tries again. If the app's signalling connection comes back while that grace is
running, the call retries immediately instead of waiting for the next timer to
expire. A successful connection clears the state. Hanging up, or the other
person ending the call, cancels the grace so a finished call cannot be
resurrected by a late timer.

The grace lasts thirty seconds. When it runs out without a working path, the
call ends with "Reconnecting failed" instead of spinning forever. That is a
deliberate bound: a brief interruption should not feel like a dropped call, but
a dead connection should not keep a microphone and camera open indefinitely.

## What a behavioural review caught

The feature looked finished while the test suite was green. A behavioural pass
over the change found three defects that ordinary unit tests did not see:

- **A stale decline could tear down an answered call.** You answer on the
  laptop; the phone in your pocket had already been ringing. If a decline
  arrived from that still-ringing phone a moment later, it could reach the
  caller as a rejection and end the live call — and the call log could be
  written as missed. The fix is a rule at the call's centre: once a call has
  been answered, a terminal event from a device that did not answer is ignored.
- **Signing out could leave the session alive.** Because the logout request
  did not refresh an expired access token first, the server rejected it and
  the session remained listed. The fix is the refresh-before-revoke step
  described above, with a test that seeds an expired token.
- **A revoked device could keep reconnecting.** The server was refusing a
  revoked session's connection before the handshake was complete. To the app
  that looked like an ordinary network failure, so it retried instead of
  signing out. Completing the handshake and then closing with an explicit
  revoked-session signal lets the client recognise the state and leave.

None of these was caught by the compiler or by a test of the happy path.
All three are timing or contract bugs — exactly the kind that appear only when
two devices behave at the same moment.

## The honest limits

A few things this deliberately does not promise:

- **A killed app is still dead.** The thirty-second grace covers a media or
  signalling interruption while the app is running. If the operating system
  suspends the process or you force-close the app, the call ends; resuming a
  call after a cold start is a different problem.
- **Each side keeps its own clock.** Both peers run their own reconnect
  window, so one side may give up slightly before the other. The call ends
  either way.
- **One-to-one calls, not group calls.** This coordination is about a call
  between two people where either person may have several devices.
- **The devices list is per installation.** Each app installation is its own
  session. An older app version that signs in before it knows how to report a
  name appears as an unnamed device until it signs in again.
- **Revoking stops the device; it does not erase it.** Terminating a session
  cuts off its access and its push registration. Local data already downloaded
  on a device you no longer control is its own problem — a reason to keep a
  screen lock on a phone.

## For developers

The problem splits into two contracts: **per-device delivery** for signalling
and **durable session identity** for authentication.

### Per-device delivery and one answer

Each installation generates a stable device identifier once and sends it when
it opens its real-time connection and when it registers for push. The server
maps live connections to that identifier, so it can address one device while
keeping account-wide fan-out as the default. Clients that do not send an
identifier keep the old account-wide behaviour, which makes the rollout
backward-compatible.

The first-answer rule needs to hold even when two devices' events land on
different server processes. The call keeps an atomic first-answer claim for
the conversation; the first answer wins and later answers are dropped and
logged. The claim uses a shared store when available and falls back to
process-local state if that store is unhealthy, because losing the claim is
better than breaking call signalling. Once the call is answered, a terminal
`end` or `reject` from a callee device that did not answer is dropped before it
reaches the caller. That single guard prevents the stale-decline bug.

When a device answers, declines or ends, the acting device's other devices are
notified over the signalling socket with `answered_elsewhere` and a reason;
devices whose socket is closed get a cancel push instead. `answered` and
`reject` leave no missed-call card, while `end` does. The cancel push is only
sent to devices that announced an identifier, so an older client cannot
receive a cancel for its own action and hang itself up. A busy rejection is
sent with a device-local flag and is not relayed or logged account-wide, which
is what keeps the laptop's call from silencing the phone.

The call log is rebuilt from the call's merged state at the terminal event:
if one process saw the offer and another saw the answer, the answer time is
carried along so a completed call is written as completed with a duration
rather than missed.

### Session identity and revocation

Each installation login creates a session record: identifier, device identifier, name,
platform, app version, created/last-seen/revoked timestamps. The session
identifier is embedded in both the access token and the refresh token. A
re-login on the same device revokes the previous session and creates a fresh
one, so the Devices screen shows one entry per installation; the refresh flow
keeps the same session identifier when it rotates a token. Tokens minted
before sessions existed have no identifier and keep working until their next
refresh migrates them.

Revocation is checked on refresh against the database record (the source of
truth) and on access tokens through a revocation marker, failing open only when
that marker store is unavailable. A real-time connection checks the session on
connect and can be closed from the server side when the session is revoked.
Because push registrations now store the device identifier, revoking a session
also deletes that device's push token, which is why the phone goes quiet
immediately rather than at its next request.

Sign-out goes through the revoke path: refresh the access token if it has
expired, then call logout, and do the same for every saved account in
parallel. On the client, the socket-revoked rejection has to be an observable
close signal after the handshake — refusing the connection before it is
accepted turns into a generic HTTP failure in some servers, which the app
cannot distinguish from a flaky network.

### Reconnect grace

The call service exposes a `reconnecting` flag that both the full call screen
and the mini window listen to. When the per-attempt connection budget is
exhausted, the service does not tear down the call; it starts a thirty-second
deadline, resets the attempt budget and retries when the current attempt's
fifteen-second signalling timeout expires — roughly two attempts inside the
window. A successful `connected` clears the state, and every terminal path
(hang-up, peer end, rejected elsewhere, cleanup, dispose) cancels the timer.

A signalling restore hook is called when the app's real-time connection comes
back; if a live call's connection is not healthy, it starts a recovery attempt
immediately — unless an attempt is already in flight, in which case it returns
and lets that attempt's timeout retire it. That guard matters: without it, a
socket reconnect during an in-flight renegotiation produced two offers for the
same connection.

Tests for this area are written as races and cross-process cases: first answer
relayed and second suppressed, other devices notified, decline/end echoed,
busy rejection kept device-local, old clients still relayed; re-login
superseding a device, revoke one and revoke others, push-token cleanup,
revoked refresh rejected, rotated token keeping its session identifier,
per-session socket close; a stale reject not reaching the caller or the log,
an answer recorded by another process still logging a duration, and an expired
access token being refreshed before logout.

## FAQ

### I answered a call on my laptop. Why did my phone stop ringing?

That is the intended behaviour. Both devices receive the incoming call, the
first answer claims it, and the other devices get an "Answered on another
device" notice without a missed-call card.

### How do I sign out a phone I lost?

Open Settings → Devices, find the device in the list and terminate it. Its
session is revoked, any open connection is closed, and its push registration is
removed. You can also use "Terminate all other sessions" to keep only the
device you are using.

### What happens if one device is in a call and another device receives a new one?

The new call still rings on the other device. Being busy is local to the device
that is already in a call, not a status for the whole account.

### Does a call survive closing the app?

No. The thirty-second reconnect grace handles a temporary network or signalling
interruption while the app is running. Closing the app or having the operating
system suspend it ends the call.
