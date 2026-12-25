---
layout: post
title: "Flutter chat keyboard shortcuts: copy, select, pin, translate, open"
description: "A Flutter chat's keyboard map: copy, select, pin, translate or transcribe a highlighted message, open media with Enter, and the guards that stop double-firing."
tags: flutter, ux, showdev, folcadi
published: true
canonical_url: https://frankmilvus.github.io/folcadi-articles/articles/2026-12-25-flutter-chat-keyboard-shortcuts-cursor.html
image: https://raw.githubusercontent.com/FrankMilvus/folcadi-articles/main/images/2026-12-25-flutter-chat-keyboard-shortcuts-cursor.png
---

Keyboard navigation in a chat is only half the job. Moving a highlight from bubble to bubble is useful, but the moment you want to act on the message you highlighted, you are back on the mouse: open the actions menu, find Copy, click it. Pin needs two clicks because it opens a scope chooser. Opening an image is a tap on the bubble. Paging a gallery is a swipe.

This update closes that gap. A highlighted message now has direct chords for **copy**, **select**, **pin**, **translate** and **open**, plain **Enter** opens its image or video and plays a voice note, and **H**/**L** page the fullscreen viewer. The actions menu keeps working exactly as before — the chords are extra keys for the message already under the cursor.

The whole map was tested on Linux desktop, on **Arch Linux with the niri compositor**, where hardware keys go straight to the window. More on that below.

## The message map

Chords are written with the app's main modifier, **Alt** by default. It can be switched to **Ctrl** in Settings → Shortcuts, and every handler and hint label follows the choice immediately.

| Chord | Action |
|---|---|
| **main+J / main+K** | Move the cursor to the next newer / older bubble. The first press starts on the newest bubble *on screen*, so a scrolled-up history is not yanked to the bottom |
| **main+C** | Copy the highlighted message — the text the bubble shows |
| **main+S** | Select the highlighted message — enters multi-select with it |
| **main+P** | Pin or unpin the highlighted message, with the same “for me / for all” chooser as the menu |
| **main+T** | Translate the highlighted message — or transcribe it when it is a voice note with no text yet |
| **main+R** | Reply to the highlighted message; records a voice message when nothing is highlighted |
| **main+E / main+D** | Edit / delete the highlighted message where you are allowed to |
| **Enter** | Open the highlighted image or video, or play/pause a voice note |
| **main+H / main+L** | In the fullscreen viewer, go to the previous / next image or video |
| **main+G** | Jump to the newest message, same as the “Jump to latest” button, taking an active cursor with it |
| **main+U** | Undo the last delete while its snackbar is still showing |
| **main+Space** | Open or close the actions menu for the highlighted message; inside it H/L/J/K move and Enter runs the focused action |
| **main+↓ / main+↑** | Half-page scroll |
| **F1** | Show the hotkey cheat sheet — only the chords live on the current screen |

The same **C/S/P/T** letters also work as accelerators inside the open actions menu, next to the existing **R/E/D** reply, edit and delete.

**Where it was tested:** the map was exercised on Linux desktop — **Arch Linux running the niri compositor** — with the default **Alt** modifier and after switching to **Ctrl** in Settings → Shortcuts. That is also a handy reminder that the modifier is read at match time, not compiled into a fixed key table: switching takes effect on the next key press, and the hints in the menu, the Help page and the F1 sheet update with it.

## One rule in two places

Every new chord mirrors a menu item, and the first design rule was to make sure the two paths cannot drift apart.

A copy from the menu and a copy from the cursor both call the same helper, so the “what does Copy mean here” rule (which text the bubble is displaying) exists once. Pin goes through one scope-chooser helper for the same reason — the “for me / for all” list is the same whether you arrived from the menu or from **main+P**. Translate eligibility is one predicate shared by the menu entry and the chord, so a message that cannot be translated is never translated by a key the menu would have hidden. And **Enter** opens media through the bubble's own opener, the same one a tap uses: images open in the fullscreen gallery with their edit, share and forward wiring, videos use the gallery when one exists and the standalone player otherwise, and voice notes toggle the single-track playback service.

Pin has one extra detail worth keeping: the menu animates a pinned message into the pinned bar from the bubble's position. The chord reuses that source rectangle, so a keyboard pin gets the same flight animation as a click.

Inside the actions menu the accelerators are built per menu, not fixed globally, because the **P** label switches between Pin and Unpin depending on the message's state. A letter whose action is not offered on this message is still consumed and simply does nothing — it must not fall through and trigger a different action on the page behind the menu.

## Enter has one owner at a time

Plain **Enter** is the busiest key in a chat. It can run the focused item in the actions menu, open the highlighted image or video, play a voice note, send a recording that is waiting in the recording bar, or activate whatever control has focus. Only one of those can win a single press.

The chat handler handles Enter in a deliberate order. The actions menu and the header menu get it first, so their own Enter behaviour is unchanged. Then the media branch runs, and it yields in two cases: while a control has focus (a button, a field, a switch — the same rule list cursors use), and while a recording is in progress, so Enter sends the voice note instead of opening something underneath. Numpad Enter counts as Enter, matching what the sign-in screen already did; not every keyboard sends the same key code.

The “open media” branch is also inert for things that are not ready to open yet: a text-only message has nothing to open, and a pending upload has no final file to show.

## Why C still starts a call

**main+C** was already the chord for “start a call” in a one-to-one chat. It now follows the same cursor-gated pattern as **main+R**, which means Reply when a message is highlighted and Record otherwise.

With a message highlighted, **main+C** copies it. With no cursor, it opens the call start page in a one-to-one conversation, where it is inert in groups and Saved Messages because there is no call button there. The call binding stays completely silent while the cursor is active, so the two meanings can never fire on the same press: you get Copy or a call, never both.

## A click parks the cursor, but does not draw the ring

Some of the reports behind this update were not about a missing shortcut at all. They were about a shortcut acting on the wrong message or not at all, because the keyboard cursor and the pointer were not talking to each other.

Clicking a bubble now parks the cursor on it before the actions menu opens, and a long press on a media bubble or a tap on an image or video does the same before its viewer opens. So after closing a menu or viewer, the direct chords act on the message you just touched instead of falling through to a page-level chord.

The outline is still keyboard-only. A pointer path parks the target silently — no ring is painted — while **J** or **K** turns the highlight on. That keeps the desktop keyboard affordance out of touch flows, and it means clicking a message on a phone leaves no outline behind the sheet. The travel, reveal and lazy-row behaviour of the ring itself are covered in [the focus-ring write-up](https://frankmilvus.github.io/folcadi-articles/articles/2026-12-17-keyboard-focus-ring-flutter-chat.html).

## The race that made Copy start a call

Two small bugs combined into one very visible symptom: pressing **C** on the actions menu occasionally opened the call dialog instead of copying.

The first was that a click only opened the actions menu; it did not place the keyboard cursor. With the menu handling C and no cursor behind it, the page-level call chord was still eligible. The second bug was subtler: the menu dismissed itself *during* key dispatch. Another handler on the same key event then asked “is the actions menu open?” and got the answer **false**, because the menu had just closed. It saw a stale-but-correct state and ran the call chord for the same press.

The fix is in the event, not the state. The menu marks the event it just consumed, and the page-level scope skips that exact event (`canHandleEvent`). One press can belong to one handler, even if the world changed while the event was being delivered. This is the same lesson as the focus ring's “one key, two handlers” bug, applied to time rather than to registration: checking an overlay's current visibility is not enough when the overlay can close underneath the event.

## What stays deliberately narrow

- There are **no per-item letter shortcuts** on lists; lists use a cursor and Enter. That is why the chat chords all use the main modifier — plain **f**, **i**, **r**, **c** and **b** still type those letters in the composer.
- Modifier chords are consumed, so macOS `Option+F` and friends cannot insert “ƒ”, “®” or “∫” into a focused field.
- **main+T** is inert in encrypted chats (there is nothing to translate) and in Saved Messages while translations are turned off there. **main+R** recording is inert in encrypted chats because there is no microphone. The direct chords reuse those existing gates rather than re-deriving them.
- **Enter** yields to focused controls and to an active recording. That is one rule with two conditions, not a list of special cases per screen.

## Tests

The keyboard map is covered by widget tests that drive real key events:

- direct **main+C**, **main+S** and **main+P** on the highlighted message (clipboard text, the selected message's id and content, pinning in Saved Messages and unpinning), plus the menu's **C/S/P** accelerators;
- **main+T** using a seeded in-memory translation cache (no network), the translated-only eligibility predicate, and the menu's **T** accelerator;
- **Enter** opening a highlighted image and video, playing a voice note, and being inert on text;
- **main+H**/**main+L** advancing and clamping at both ends of the fullscreen gallery;
- a click parking the cursor on the bubble it landed on;
- the per-event consumed marker silencing the page scope for exactly one key press and letting the next one through;
- numpad Enter matching Enter;
- the Help page rows and the F1 cheat-sheet group for the new chords.

The desktop pass ran on **Arch Linux + niri** with the default Alt modifier and with Ctrl selected in Settings → Shortcuts.

## FAQ

### Do I have to use Alt?

No. Settings → Shortcuts switches the main modifier between **Alt** (default) and **Ctrl**. Handlers resolve it at match time, so the change applies immediately, and the Help page and F1 cheat sheet display whichever modifier is active.

### When does C copy, and when does it start a call?

With a message highlighted, **main+C** copies it. With no message highlighted, the same chord opens the call start page in a one-to-one chat. Inside the actions menu, **C** always means Copy.

### What does Copy copy when a translation is shown?

It copies the text the bubble is displaying — the in-place translation if one is shown, otherwise the message text.

### Why does Enter not open media while I am typing?

Because nobody is highlighted. The media meaning applies to the highlighted message; when a control has focus or a recording is waiting, Enter belongs to that control or sends the recording. Opening a chat on desktop focuses the message box so you can type immediately.

### How do I page through a gallery once it is open?

**main+H** and **main+L** move to the previous and next item and stop at both ends. Escape closes the viewer, as everywhere else.

### Does this work with a keyboard on a tablet or phone?

The chords work wherever hardware keys reach the app: the desktop builds (Linux, Windows, macOS) and Android with a physical keyboard. On touch, tapping still opens the actions menu and viewers exactly as before; the cursor and its ring are a keyboard affordance. Web builds are the exception — browsers may claim the modifier combinations before the app sees them.

## This is part of a series

The chat cursor is built on the same keyboard layer as the [keyboard navigation](https://frankmilvus.github.io/folcadi-articles/articles/2026-10-31-flutter-keyboard-navigation-on-linux.html) and [focus-ring](https://frankmilvus.github.io/folcadi-articles/articles/2026-12-17-keyboard-focus-ring-flutter-chat.html) write-ups. If you drive a chat from the keyboard, the F1 cheat sheet lists the chords that actually work on the screen you are looking at, and the Help page carries the full reference.
