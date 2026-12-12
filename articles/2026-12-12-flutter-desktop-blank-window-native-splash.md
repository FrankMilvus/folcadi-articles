---
layout: post
title: "Flutter desktop: the blank window before your app appears"
description: "A Flutter desktop cold start can show nothing, then an empty window. Here is why the first frame is deferred and how a native splash closes the gap."
tags: flutter, desktop, showdev, dart
published: true
canonical_url: https://frankmilvus.github.io/folcadi-articles/articles/2026-12-12-flutter-desktop-blank-window-native-splash.html
image: https://raw.githubusercontent.com/FrankMilvus/folcadi-articles/main/images/2026-12-12-flutter-desktop-blank-window-native-splash.png
---

You double-click your Flutter desktop app. For a moment, nothing happens. Then a
window appears — empty, or already on the first page, as if it had been there
all along. It feels like the app hesitated, or like the machine was slow to
open it.

It is not slowness. The window is opening on a schedule that has nothing to do
with what the user can see yet, and the first thing Flutter would paint has been
held back on purpose. Once you know the two deferrals involved, the fix is
straightforward: draw the splash in the native window, and let the app tell that
splash when to step aside.

## What you actually see

On a cold start, the desktop runners for Linux and Windows only show the window
when Flutter has produced its first frame. That seems sensible — no half-painted
window — but Flutter has also been told to *preserve* its native splash and
defer the first frame until initialization finishes. So the app waits for a frame
that the app itself has not yet allowed to happen.

The result is a gap:

- no window at all while the engine boots and the Dart entry point runs;
- then a window that appears already past its own splash screen;
- and no visual proof that anything is loading in between.

On a warm start the gap is a blink. On a cold start — first launch after an
update, a slower disk, a machine restoring a session — it is long enough to make
you wonder whether the click registered.

## Why the app's own splash does not help

Flutter apps often ship an in-app splash: a branded image and a spinner on the
first route. On mobile that route is what the operating system shows while the
app starts. On desktop it has a problem: it can only appear after the window is
mapped and after Flutter is allowed to paint. If you have deferred the first
frame until startup finishes, the in-app splash is built but never shown. It is
the fallback nobody sees.

That is the trap. The splash exists, it looks fine in isolation, and it does
nothing during the exact window where the user is staring at an empty screen.

## The fix: paint before Flutter can paint

The desktop runner is native code, and it can draw before the Flutter engine is
ready. Both Linux and Windows runners now create the splash themselves, as part
of the window, from the moment the window is mapped:

- **Linux** uses a GTK overlay: a black background, the brand logo, and a small
  amber spinner. The Flutter view sits underneath it with the same black
  background, so there is no flash when the overlay is removed.
- **Windows** uses a child window that covers the Flutter view and paints the
  same logo and an animated arc with GDI+.

Both load the artwork from the app bundle and scale it for the display's pixel
density, so the logo stays sharp on a HiDPI screen. If the image cannot be read,
the splash degrades to the background colour and the spinner rather than
showing a blank or white window.

The important change is ordering: the window is shown immediately, and the
opaque splash is already inside it. There is no frame in which the user sees an
empty window.

## Telling the splash when to get out of the way

A native splash that never leaves is just a broken app. The handoff needs to be
driven by the Dart side, because only Dart knows when the destination page is
ready.

The app now sends a small "ready" message over a platform channel after the
destination page has rendered its first frame. It does not guess a duration and
sleep for it; it waits for the next rendered frame. That frame is the real
destination, so the splash is removed exactly when the app is ready to be seen.

Two guards make it safe:

- **A minimum visible time.** The splash stays for at least a few hundred
  milliseconds after the window appears. Without it, a warm start would flash
  the brand for a couple of frames, which looks like a glitch rather than a
  splash.
- **A fallback timeout.** If the Dart side never reports in — for example, a
  crash before the app starts — the runner removes the splash after fifteen
  seconds. A stuck splash is worse than no splash.

The ready message is a no-op on platforms whose runner has no native splash,
so mobile, web, and macOS keep their existing behaviour.

## Cut the work before the first frame, too

A splash hides the wait; it does not shorten it. The other half of the fix is to
stop doing unnecessary work before the first frame.

Several preferences — translation fallbacks, offline transcription, the video
call mode, the call ring, and the server list — were being restored before the
app was allowed to start painting. None of them shape the first screen. They now
run alongside the local session read, inside the app's initializer, and only the
preferences that genuinely affect the first frame stay on the earliest path.

That means the first page appears sooner, and the native splash has less dead
time to cover.

## What this does not change

Honest scope matters here:

- **Mobile and web keep the in-app splash.** That is still the right mechanism
  there.
- **macOS is unchanged.** Its runner reveals the window on its own schedule and
  has no native splash, so it now shows the Dart splash without the old
  artificial hold.
- **Windows has not been run end-to-end on every machine.** The release build
  compiles the runner, but the Windows splash has not had the same on-hardware
  verification as Linux. If you are shipping this pattern, test it on a real
  Windows machine before you rely on it.

The pattern is portable, but the last mile is platform-specific. Treat the
native splash as code you have to verify per platform, not as a setting you turn
on once.

## FAQ

### Is this a Flutter bug?

No. It is an ordering problem between two reasonable defaults: don't show a
window until Flutter has something to paint, and don't paint until startup
finishes. When both are on, the gap between them is the blank window.

### Do I need a third-party splash package?

Not necessarily. Packages that generate Android and iOS splash assets do not
cover the desktop runner, which is where this gap lives. A small amount of
native code in the Linux and Windows runners, plus one platform channel, is
enough.

### Why show the splash for a minimum time instead of removing it immediately?

Because "ready" can arrive very quickly on a warm start. Removing the splash in
the same frame makes it flicker, which looks worse than not having one. A short
minimum makes the brand feel deliberate.

### What happens if the app crashes during startup?

The native splash has its own timer. If Dart never sends the ready message, the
runner removes the splash after fifteen seconds so the user is not left with a
frozen brand image.

### Does this help the actual startup time?

Only indirectly. The shorter pre-frame path removes some work before the first
screen, but the splash itself is about perception: the user sees that something
is happening instead of an empty window.

## For developers

The implementation has four parts: a native overlay, a channel, a handshake, and
a shorter pre-frame path.

### 1. A native overlay in the runner

On Linux, the window is shown immediately and a GTK overlay is added above the
Flutter view. The view background is set to the same colour as the splash so
there is no flash at handoff. The logo is scaled by the primary monitor's scale
factor.

On Windows, the runner creates a child window over the Flutter view at window
creation time and paints it with GDI+. The logo is scaled by the window's DPI,
and the spinner is an arc drawn with a timer.

Both overlays are opaque and load their image from the Flutter asset bundle
next to the executable, with a background-and-spinner fallback if the image
cannot be read.

### 2. A method channel

The Dart side exposes one operation:

```dart
class StartupSplash {
  StartupSplash._();

  static const _channel = MethodChannel('…/splash');

  static Future<void> revealAfterNavigation() async {
    if (!isNativeStartupSplashSupported) return;
    await WidgetsBinding.instance.endOfFrame;
    try {
      await _channel.invokeMethod<void>('ready');
    } catch (_) {
      // Older runners have no channel; the Dart splash is already visible.
    }
  }
}
```

`endOfFrame` schedules a frame if one is not already pending, so the wait cannot
hang. The `catch` matters for forward and backward compatibility: a runner
without the channel already shows the app, so the failure is harmless.

### 3. The handshake

The initializer sends `ready` from a post-frame callback after the destination
route has been pushed. On the native side, the handler:

1. records that the message has arrived;
2. cancels the fallback timer;
3. computes the remaining minimum-visible time;
4. removes the overlay now, or after the remaining time.

A typical shape:

```cpp
const gint64 remaining_ms =
    (kMinSplashMicros - (g_get_monotonic_time() - splash_shown_at)) / 1000;
if (remaining_ms > 0) {
  g_timeout_add(static_cast<guint>(remaining_ms), RemoveSplashCb, nullptr);
} else {
  RemoveSplash();
}
```

The minimum should be counted from when the window appeared, not from when
`ready` arrived. Otherwise a fast start still flashes the splash.

### 4. The startup path

Move preference restores that do not affect the first frame into the
initializer, after the local session read. Keep on the earliest path only what
the first screen depends on — for example, the theme and the title-bar choice.
This is the part that actually buys time; the splash only covers what remains.

### Trade-offs

- **Two implementations.** Linux and Windows need separate native splash code.
  There is no shared widget that runs before the engine.
- **Per-platform verification.** A splash that renders in CI is not the same as
  a splash that renders on a real GPU and compositor. Test it where users run
  it.
- **Colour matching.** The Flutter view background must match the splash, or the
  handoff shows a brief flash. Set both from the same value.
- **The fallback is not an error path you can skip.** Fifteen seconds is a
  safety net for a crash, not a normal timing. If you see it in practice, startup
  is broken somewhere else.
