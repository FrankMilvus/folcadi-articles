---
layout: post
title: "Linux desktop notifications: why the Flutter app stayed silent"
description: "A Linux desktop showed only an unread badge until two independent gates opened: the app refused to show notifications, and the server sent none."
tags: flutter, linux, showdev, folcadi
published: true
canonical_url: https://frankmilvus.github.io/folcadi-articles/articles/2026-12-17-linux-desktop-notifications-flutter.html
image: https://raw.githubusercontent.com/FrankMilvus/folcadi-articles/main/images/2026-12-17-linux-desktop-notifications-flutter.png
---

On a phone, a new message announces itself. On a Linux desktop, for a while,
nothing did: if the conversation was not open, the only sign of a new message
was an unread badge once you went looking for it. No pop-up, no sound, no way to
notice from the window you were actually working in.

The interesting part is not that one thing was broken. **Two separate gates were
closed**, in two different halves of the product, and opening either one alone
would have changed nothing. The app had no way to display a system notification
on desktop, and the server had no reason to think a desktop was listening.

## What a Linux desktop does now

When a message arrives and you are not looking at that conversation, the
desktop raises a normal system notification. It works for private chats and
groups, and the wording matches what the phone would have shown: the sender's
name, a count when several messages are waiting, and the unread lines themselves
for a private chat. A group notification is titled with the group name and
prefixed with who wrote.

Clicking the notification opens the conversation. If the chat is already open
behind another window, the click raises the window and takes you back instead of
stacking a second copy of the same screen.

The quiet rules are the same ones you set for your phone:

- Muting a conversation suppresses its notifications.
- Quiet hours stay quiet. They are evaluated in your local time, so 22:00–08:00
  means the same thing wherever you are.
- A chat you are actively reading does not notify you.
- Encrypted chats show a generic locked preview, never the message content.
- A burst of photos in one album produces one notification, not one per photo.

The other things that already used the notification path — friend requests,
reactions, group changes, profile views — follow the same route and the same
rules.

## Two gates, both closed

The first gate was on the client. The notification code was written for phones:
it started up only on mobile, and every attempt to display a notification
returned early anywhere else. On Linux, the part of the app that knows how to
talk to the desktop's notification service was never initialised and never
called. Every notification, for every feature, was silently dropped before it
could appear.

The second gate was on the server. Message notifications existed only as pushes
to registered mobile devices. A desktop does not register as a mobile device, so
for a Linux user there was nothing to deliver a push to and no notification was
ever
created. Even a perfect client could not display a message that was never sent.

That is the trap with this kind of bug: fixing the client alone leaves the
feature silent because nothing arrives. Fixing the server alone leaves it silent
because the client ignores it. You have to open both gates in the same change,
which also means you cannot verify either half in isolation.

## One message, two delivery routes

Mobile notifications rely on a push service that can wake an app even when it is
not running. Linux has no equivalent in this setup. The desktop notification
therefore travels a different route: the server hands the same title and body to
the client over the connection the app already keeps open while it is running.

Two consequences fall out of that choice, and both matter.

First, the text has to be decided once. If the desktop built its own message
from the raw event, the wording could drift from the phone — a different
unread count, a different group format, a different quiet-hours result. Instead
the server formats the notification once and sends that exact title and body to
both routes. The desktop cannot disagree with the phone because it never forms
its own opinion.

Second, the phone must ignore the desktop copy. A phone that is already showing
the push would otherwise display the same message twice — once from the push
and once from the open connection — and the two notifications would not collapse
into one because their identifiers differ. The client therefore treats the
socket-delivered copy as a Linux desktop path only. The same rule keeps
platforms that do not set up local notifications, such as Windows and macOS in
this release, from doing pointless work for a notification they cannot show.

There is a small refinement on the server side: the copy that goes over the open
connection is delivered once per announced device. Two clients of the same
installation — for example an installed release and a development build that
share the same application data directory — otherwise both display the same
notification card. A genuinely separate second computer still gets its own
copy, and older clients that do not announce a device are never collapsed.

## When the chat is open in another window

This is where a desktop differs from a phone, and where the rule needs a little
care. On a phone, "the chat screen is open" usually means the person is looking
at it. On a desktop, a chat can stay open in a window that sits behind the
editor, behind a terminal, or minimised.

If the server kept treating that hidden chat as "being viewed", it would
suppress every notification — the exact silence this work set out to remove.
So the open chat only registers as being viewed while the window is focused and
visible. When the window loses focus, or when a profile or settings page covers
the chat, the client clears that marker and registers it again when the chat
comes back on top. The server then delivers the notification as usual.

The client also checks the same two conditions before it paints a card, which
covers the brief moment between losing focus and the server noticing. The
result is the behaviour you would expect: if you are reading the conversation in
the front window, you are not interrupted; if it is open in the background, you
are told.

## What it still does not do

It is worth being plain about the limits, because "it works" can hide a short
list of honest caveats.

- **The app must be running.** The open connection is the transport, so a
  closed app receives nothing. Mobile push can wake a closed app; this desktop
  path cannot, and this release does not pretend otherwise.
- **The desktop needs a notification service.** Most desktop environments ship
  one. A bare window-manager session may need a small notification daemon
  installed before system notifications can appear at all.
- **Calls stay mobile-only.** Incoming calls need an insistent notification
  channel and a full-screen intent, neither of which the Linux notification
  backend offers. Showing a button-less "Incoming call" card next to the
  in-app ringing screen would be worse than showing nothing, so call and
  missed-call cards are explicitly limited to mobile.
- **Windows and macOS are unchanged.** The same approach should carry over, but
  this release only configures settings for Android, iOS and Linux. A platform
  without a settings block would throw during initialisation, so the guard is
  deliberately explicit rather than assuming every desktop behaves alike.

A review pass after the first implementation caught one of those limits the hard
way: widening the notification gate for Linux had also switched on the call
cards, which would have produced a broken-looking tray card beside the in-app
ring. The call notifications now return early off mobile, restoring the rule
the release actually intended.

## FAQ

### Why did I only see an unread badge on Linux?

Because both halves of the delivery path were closed for desktop. The server did
not produce a notification without a registered mobile device, and the client
would have ignored one if it had. The badge was rendered by the app itself and
did not go through either gate.

### Do I get notified if the chat is open in a background window?

Yes. "Open" only counts as "viewing" when the window has focus and the chat is
the visible page. Once you switch to another window, the chat stops counting as
being viewed and new messages notify you normally.

### Will I get two notifications on my phone now?

No. The extra socket-delivered copy is handled only on the Linux desktop path.
A phone already receives the mobile push and ignores the socket copy, so the two
do not stack or alert twice.

### What does an encrypted chat's notification show?

A generic locked preview, the same as on mobile. The server only holds
ciphertext for those conversations, and the desktop notification path never
decrypts anything to build a preview. Tapping it opens the conversation in its
protected state.

### Why are call notifications not on Linux?

They were enabled by the wider gate and then deliberately turned back off. A
ring needs an insistent channel and a full-screen takeover that the Linux
notification backend does not provide. The in-app ringing screen is the right
place for that on desktop.

## For developers

There are two switches to understand: `isLocalNotificationsSupported` on the
client, and the presence of a producer on the server.

### The client gate

`isLocalNotificationsSupported` is `isMobile || isLinuxDesktop`. Both
`NotificationService.initialize()` and the single private `_show()` helper read
it, so web, Windows and macOS reach an early return instead of hitting the
plugin with a platform it has no settings for. On Linux the plugin's backend is
pure Dart over the freedesktop notification interface, so no runner, CMake or
native code changed. Initialisation supplies `LinuxInitializationSettings` with
a `defaultActionName` — without a default action a body click is treated as a
dismissal and never reaches the payload router — and an `AssetsLinuxIcon`
pointing at the bundled transparent brand mark. The plugin's settings object has
no const constructor for that icon, which is why the settings block is built as
a local rather than inline.

One startup detail is easy to miss: `NotificationService.initialize()` used to
live inside the mobile push SDK initialisation path. Notifications on desktop
have nothing to do with that SDK, so the notification initialisation moved out
into its own guarded call while the push SDK stays mobile-only. Two hardening changes
came with it: the constructor's fire-and-forget initialisation catches failures
(a session with no notification daemon, or a corrupt plugin cache, must not
surface as an unhandled asynchronous error at every construction site), and the
show path logs a daemon failure instead of throwing.

### The server producer

The server reuses the existing notification decision path rather than building a
parallel one. In `send_message_notification`, the desktop event is emitted in
the same branch that sends the push — after the active-viewer early return and
under the same mute, quiet-hours and push-disabled conditions. The event
carries the already-formatted `display_title` and `display_body`, plus the
routing fields a tap needs: the conversation or group id, sender id and name,
notification type, the encrypted flag, the recipient account id and the persisted
notification id. It is sent even when the recipient has no registered mobile
devices at all, which is the normal desktop case.

The same helper is used by group, reaction and profile-view notifications, with
`one_per_device=True` so the socket manager delivers once per announced device.
That flag is a deliberate opt-in: clients that do not announce an installation
are never collapsed, and a real second computer keeps its own copy.

### Focus and tap routing

`WindowChrome` tracks the native window focus through the window manager's
focus, blur and minimise events. The open chat sends its active-chat marker only
while focused and visible; on blur, or when a sub-route covers the chat, it
clears the marker, and it registers again on focus or when the sub-route pops.
The client repeats the same check in `handleMessageData` using the visible chat
id and the window focus flag, closing the window between a blur and the server
processing the marker clear.

A tap goes through the existing payload router, not a desktop-specific one, so
the window raises, the conversation resolves from the cached friends snapshot
first and the API second, and an already-mounted chat is not pushed a second
time. That part was later tightened further; the notification tap path resolves
and queues taps that arrive before the shell is ready, and drops a tap stamped
for a different account.

### Tests and trade-offs

On the backend, a dedicated suite covers the new event shape: a direct-message
event, a group title with a `sender: text` body, no event when muted, no event
during quiet hours, no event for the active viewer, and the encrypted generic
preview. The existing mute, album, quiet-hours, publish/subscribe and group
suites were re-run to prove the new branch did not change their behaviour.

On the frontend, a small platform gate test pins the contract: Android, iOS and
Linux claim local-notification support; macOS, Windows and Fuchsia do not.
Notification account-guard and call-notification tests were re-run as well.

The trade-offs are explicit. The socket-only transport means no notification
while the app is closed, and the notification service requirement belongs to the
desktop session rather than the app. The alternative — a background daemon or
OS-level push integration — is a much larger piece of work for a desktop app
that is normally open while in use. The choice matches what the product is: a
chat window you run on your computer, not a phone in your pocket.

If you want the mobile side of the same story, the earlier pieces on
[why Android notifications did not appear](https://frankmilvus.github.io/folcadi-articles/articles/2026-11-09-android-notifications-not-showing.html)
and [push notifications that follow the account](https://frankmilvus.github.io/folcadi-articles/articles/2026-12-14-push-notifications-follow-the-account.html)
cover how delivery behaves on the other side. For the underlying Linux
notification model, the [freedesktop notifications specification](https://specifications.freedesktop.org/notification-spec/latest/)
is the reference.
