---
layout: post
title: "The nav bar that leaves, remembers, and comes back only when you ask"
description: "A Flutter navigation dock that slides away while you scroll, leaves a button to bring it back, or hides completely — and remembers your choice."
tags: flutter, ux, showdev, folcadi
published: true
canonical_url: https://frankmilvus.github.io/folcadi-articles/articles/2026-12-18-hide-nav-bar-while-scrolling-flutter.html
image: https://raw.githubusercontent.com/FrankMilvus/folcadi-articles/main/images/2026-12-18-hide-nav-bar-while-scrolling-flutter.png
devto_video: RV0SRCsAjuk
---

A bottom navigation bar is easy to take for granted: it sits there, always
visible, always in the way. On a phone it covers a strip of whatever you are
reading, and on a small screen that strip is the difference between seeing the
next message and having to scroll again.

Folcadi now lets its floating dock step out of the way. Scroll a page and the
dock slides off the right edge, leaving a small brand button in the corner. Tap
that button and the dock glides back. Or choose to hide the dock completely and
reclaim the bottom space on every page. The app remembers your choice, even
across tab switches.

Prefer to see it move?
[Watch the floating dock in action in a 45-second Short](https://youtube.com/shorts/RV0SRCsAjuk).

## What you can do now

Open **Settings → Appearance** and find the **Navigation bar** section. The
**Hide navigation bar** switch has three states:

- **Off** — the dock stays visible, exactly as before. This is the default.
- **Keep right button** — scrolling a page slides the dock off to the right and
  leaves a small brand button near the bottom-right corner. Tapping the button
  brings the dock back.
- **Hide completely** — neither the dock nor the button is shown. Pages use the
  extra bottom space instead of reserving room for a bar that is not there.

The same section has the **Transparent navigation bar** switch for the frosted
glass effect: turn it on and the dock drops its blur, tint and border so the
content underneath stays sharp. Turn it off and the frosted pill returns.

## Why a button, not just a hidden bar

Hiding the bar completely sounds cleaner, and it is — if you never need to
switch tabs. In practice, a navigation control that disappears with no visible
way back is a navigation control people stop trusting. The small brand button is
the compromise: it takes almost no room, matches the app mark already on the
dock, and is a single tap away when you want the tabs again.

The hidden mode is still there for people who want the whole screen for content.
When the dock is hidden completely, you can still move between tabs with a
horizontal swipe on a page, or with the keyboard on desktop: **Alt+1–5**
(**Ctrl+1–5** if you prefer that modifier) opens More, Search, Folcadi, Friends
and Profile. You can turn the dock back on in **Settings → Appearance** at any
time.

Switching tabs while the dock is auto-hidden or hidden does not undo the
setting. Tap a tab, flick the page or press a shortcut, and the bar stays out of
the way until you ask for it.

## Which mode fits when

The three states are deliberately not a single on/off switch, because people
use a chat app in different postures.

**Keep right button** is the everyday option. If you read long chats and feeds
on a phone, the dock leaves while you scroll, the content gets that little bit
more room, and a single tap on the brand button puts the tabs back. Nothing is
hidden permanently, and the gesture is reversible without opening Settings.

**Hide completely** is for people who navigate with page swipes or keyboard
shortcuts and want the dock out of the picture altogether. The layout also
stops reserving space for a bar that will never appear, so lists reach the
bottom edge and the extra room is real, not just painted over. If you change
your mind, the setting is one switch away.

**Off** stays the default. A navigation bar that moves on its own is a strong
opinion, and an app that respects its first screen has to let people say no.
The **Transparent navigation bar** switch is independent: it works with any of
the three visibility modes, so you can have a clear dock that stays put or a
frosted dock that slides away.

The slide is quick enough not to feel like an interruption. On a phone the dock
leaves as your thumb starts moving the page, and the brand button appears in the
space it left. On desktop the same setting works with a mouse wheel or trackpad,
and the keyboard shortcuts keep working whether the bar is on screen or not.

## For developers

The dock lives in a shared shell that both the home tabs and pushed pages use.
Its geometry is a small set of tokens — the height of the icon row, the gap
under the bar and the side margins — shared with every scroll view that has to
clear it. That shared clearance is what lets the same bar sit on top of the
feed, chat lists and settings pages without each one hard-coding its own
padding.

The hidden animation is an `AnimatedSlide` translated by more than its own
width, so the pill leaves the window completely rather than stopping at an
edge. While it is out, the bar ignores pointers and is excluded from semantics
so screen readers do not announce off-screen destinations. A small brand
`IconButton` takes its place, with a 64 dp hit target around the 48 dp mark. The
completely hidden mode returns an empty box and lets the clearance helper
return zero.

There are three state pieces worth keeping separate:

- the persisted visibility mode (visible, auto-hide, hidden),
- the transient retracted flag for auto-hide, and
- the user's transparent-glass preference.

Keeping the transient flag separate matters when the app starts, when a page is
rebuilt, or when the user changes mode: switching away from auto-hide clears the
retracted flag, while switching tabs does not. The visibility mode is stored
with the rest of the appearance preferences, and pages that calculate bottom
insets listen to the same scope, so the content below the bar and the bar itself
can never disagree about how much space exists.

### Three places scroll detection goes wrong

The animation itself is simple: translate the dock past the right edge and fade
the button in. The hard part is deciding when the user is actually scrolling,
and keeping the state consistent while the rest of the app moves around it.

**Lists inside horizontal pagers report a deeper scroll notification.** The
Friends tab is a vertical chat list inside a horizontal `PageView`. In Flutter,
scroll notifications from a nested list arrive with a non-zero depth. Filtering
on `depth == 0` looks right and silently drops every scroll on that tab. The
fix is to filter by axis instead: a vertical list reports a vertical axis no
matter how deeply it is nested, and a horizontal pager reports a horizontal
one, which should not hide the dock.

**A mouse wheel is not a continuous drag.** A trackpad or mouse wheel sends a
stream of separate scroll-start/update/end cycles, one per tick. Resetting the
travel counter at every start means a slow wheel scroll never accumulates enough
distance to hide the dock. The listener now accumulates travel across wheel
ticks and resets it only when a new touch drag begins.

**A tab switch is not a scroll reset.** When the dock was retracted, switching
tabs through a hotkey, a page swipe or a tab tap used to put it back on screen.
That contradicted the setting: auto-hide is a mode, not a one-off gesture. The
tab-selection path no longer clears the retracted state, so the bar stays
hidden across navigation until the brand button is tapped or the setting is
changed.

The hidden-completely mode is simpler because it never renders the dock at all.
Pages that reserve bottom padding follow the setting and drop that padding when
the dock is gone, so a hidden bar does not leave a phantom gap.

The visible result is a bar that behaves like a helpful control instead of
permanent chrome: it gets out of the way when you are reading, leaves one small
way back, and stays gone only as long as you asked.
