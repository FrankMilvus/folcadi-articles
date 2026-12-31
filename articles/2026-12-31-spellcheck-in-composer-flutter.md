---
layout: post
title: "A chat spell checker that stays in the composer and learns your words"
description: "An on-device spell checker for a Flutter chat composer: underlines that never leave the draft, a suggestion bar in place, and a personal dictionary."
tags: flutter, ux, showdev, folcadi
published: true
canonical_url: https://frankmilvus.github.io/folcadi-articles/articles/2026-12-31-spellcheck-in-composer-flutter.html
image: https://raw.githubusercontent.com/FrankMilvus/folcadi-articles/main/images/2026-12-31-spellcheck-in-composer-flutter.png
devto_video: 6_Ykvu9j8L8
---

You notice the typo after you press send. The word sits there in the bubble, slightly wrong, and the only repair is a second message that says "sorry, I meant…". A messenger is the one place where spell check is most useful **before** the message leaves the composer — while the text is still a draft and nobody has read it yet.

That sounds like a small feature until you try to do it properly. A chat composer is not an editor. The text is short, mixed-language and often typed in a hurry; a popup menu in the middle of the message is noise; a request per keystroke is slow and leaks the draft; and an encrypted conversation cannot send the text anywhere at all. What we wanted was quieter: red wavy underlines under the words that look wrong, suggestions in a bar above the composer, and a small "add to dictionary" escape hatch for the words you really do use.

This is how spell check works in the Folcadi chat composer, and the design rules that kept it out of the way.

## Why the check runs on the device

The first decision was where not to put the check: on a server. Checking every pause in typing would mean a round trip for every message draft, an answer that arrives after the typo has already been sent, and a copy of half-written messages leaving the device. It would also be impossible in encrypted chats, where the server cannot read the text by design.

So the default check is local. The app ships with an English word list and checks the draft against it while you type — no network call, works offline, works in encrypted chats. On Android and iOS the operating system's own spell checker is asked first when a language pack is available, because it knows the platform's keyboard habits; the local dictionary takes over when the OS has nothing to say. Desktop always uses the local dictionary.

A word is underlined only when at least one dictionary can suggest a fix within two edits (adjacent letter swaps count as one edit). That threshold is deliberately conservative. A tightly typed chat contains names, nicknames, handles and words from two languages; a checker that flags everything unfamiliar turns into visual noise and gets switched off. `@mentions`, URLs, email addresses, acronyms, contractions, words shorter than three characters and a small list of chat slang are left alone before the dictionary even runs.

## Underlining the word and the letters that are wrong

The whole word gets the underline; inside it, the letters that differ from the top suggestion are coloured too. The alignment runs on grapheme clusters rather than code points, so accented letters and scripts with combining marks are never split in half.

You can choose the look in Settings → Language → Spell checking:

- **Underline style:** Wavy (default), Dotted, Solid.
- **Underline colour:** Theme default plus Red, Orange, Amber, Green, Blue and Purple.
- **Check spelling:** a master switch that turns the underlines, the AI button and every related bar off.

The composer re-checks when the text changes, when the app language changes, when a dictionary is installed or removed, and when a saved draft is restored into the field. That last case is an easy one to miss: setting a text controller's value programmatically does not trigger Flutter's built-in spell check, so a draft restored after navigating away would have looked clean until the first keypress. The checker runs itself on mount as well.

Sent message bubbles are never underlined. The check belongs to the draft, not to history.

## A suggestion bar in the same slot as the attach bar

Tapping an underlined word used to open a popup menu near the caret. Popups are fine in a form; in a chat they cover the message you are replying to and make the layout jump. Instead, the suggestions appear in the **same floating glass slot above the composer** that the attach bar and the AI correction bar already use.

That one decision gives the feature a consistent visual language and three practical wins:

- The message list never moves and the composer never changes height.
- Tapping a different underlined word swaps the bar's contents in place.
- Closing the bar returns the composer exactly as it was.

The bar shows the word it is fixing, a horizontally scrollable row of suggestion chips with the changed letters in bold, a dismiss button, and — as the last item in the row — **Add to dictionary**. A small gear in the header opens the spell-check settings, so someone who taps a word immediately has a path to the dictionary downloads or the underline style. On narrow screens the Add chip collapses to a rounded plus icon.

Tapping a suggestion replaces the word in place and keeps the typing point where it was: a caret before the fixed word stays put, one inside or at the edge of the word lands after the replacement, and one after the word shifts by the length difference. For five seconds the composer's leading icon becomes an **Undo** button with a countdown ring (also `main+U`), so an accidental grab of the wrong suggestion is one tap back.

## The keyboard path

The mouse is optional. This is what the keyboard does in the chat composer:

- **Tab**, with no bar open, opens the suggestion bar for the misspelled word at the caret — or the next misspelled word after it — the same hints a click shows. With nothing left to fix, Tab keeps its normal focus traversal.
- **main+H / main+L** move the highlight through the suggestion chips and the Add chip.
- **Tab** or **Enter** accepts the highlighted option. While the bar is showing, Enter does not send the message; a second Enter does.
- **Escape** closes the bar and **skips that word** for the following Tab passes, so you can decline one suggestion and still fix the rest. Editing the text clears the skip set.

That behaviour was learned the hard way: the first iteration made Tab apply the top suggestion immediately through a small preview popup. The top suggestion is often not the right one, and the preview added a surface that appeared and disappeared as you typed. Showing the full bar on Tab and letting Enter accept the highlighted chip does less guessing.

## Dictionaries are local, plural, and downloadable

English is bundled. German, French, Portuguese, Spanish, Russian, Hindi, Korean, Arabic and Indonesian can be downloaded on demand from Settings → Language → Spell checking into the app's support directory, from pinned open word lists (Apache-2.0 or MIT, with attribution shipped beside the data). Downloads work offline afterwards and can be deleted again; the bundled list never is.

Two details made a real difference in use:

- **A word is accepted when any installed dictionary knows it.** An earlier version checked against the app locale's list only, so a Spanish message typed in the English UI had correct conjugations underlined because English had a near word. Now the checker consults every installed list, with the app language first. Suggestions are merged by edit distance, ties broken by dictionary order and then frequency rank.
- **The list itself matters more than its size.** The original Spanish download was derived from Wikipedia and was missing everyday conjugations — `duermo`, `estoy`, `puedo`, `mañana`. Switching to a frequency-based list fixed what no amount of checker tuning could. A downloaded file whose size does not match the pinned source is ignored and offered for download again, so an older list from a previous app version cannot stay trusted forever.

The tokenizer and dictionaries are Unicode-aware: Cyrillic, Hangul, Arabic and Devanagari are checked natively. Chinese is deliberately excluded because its words do not have whitespace boundaries to tokenise on; other locales without a list fall back to English.

## A personal dictionary that syncs

Some "misspelled" words are not mistakes: a name, a nickname, a mixed-language phrase you use every day. The suggestion bar ends with **Add to dictionary**. The word is lower-cased, shared across every installed language, and the underline disappears immediately.

It also follows the account. The list is stored in the profile settings blob rather than a new server table, so it syncs across devices and survives a reinstall with no extra infrastructure. Locally it is cached for offline use; a profile without the key keeps the local words and pushes them on the next profile load, and signing out clears the cache so two accounts on one device never share a word list.

Settings → Language → Spell checking has a **Your words** section with a `count / 500` counter, delete chips, **Clear all** behind a confirmation, and a manual add field that disables itself at the cap. Entries are sanitised and capped at 500 words of 2–40 letters. Adding shows a five-second "Added 'word' to your words" snackbar with **Undo**, which removes the word again and re-pushes the profile.

## An AI pass, only when you ask

A dictionary catches misspellings; it cannot repair a sentence that needs judgement. For that, a plaintext composer has one more option: a small wand icon in the leading slot (**Enhance text with AI**, also `main+Enter`) sends the current draft for one correction pass.

The important word is *explicit*. An earlier iteration ran the AI check automatically after a pause in typing. It spent tokens while people were still thinking, made the bar pop in and out, and sent drafts nobody asked to send. The final behaviour is simple: typing, pausing and moving the caret never send anything. Only the button or the hotkey does. The button is dimmed while the draft is empty, over 1,000 characters, or another bar is open, and a progress ring around the wand is the only indicator while the request is in flight — no "checking…" bar appears and the composer keeps its height.

The result appears in the same floating slot: the corrected sentence with **Use**, an **Original ↔ Corrected** comparison, and **Dismiss**. **Use** replaces the input, moves the caret to the end and shows the same five-second countdown undo. A clean check briefly says *No spelling changes*; a failed one says *Couldn't check spelling — try again*. Stale responses are ignored if the text changed in the meantime.

Two safety rules sit around the AI pass:

1. **Plaintext only.** Encrypted chats do not show the wand and never call the server, and the server refuses an encrypted conversation id even if a client asks.
2. **A correction, not a rewrite.** The server rejects output that changes more than a third of the text (by edit distance), grows too much, loses an `@mention`, URL or email from the input, or comes wrapped in quotes or code fences. If the model "improves" the message into a different sentence, the original is returned and the user sees the failure notice rather than a surprise rewrite.

On the latency side, the engine is a small self-hosted model behind an on-demand endpoint. The first pass measured a few seconds per message; enabling a full sliding-window prompt cache and giving the spell-check and completion prompts their own parallel slots brought warm calls under a second while a cold call stays around two seconds. Prompt caching is not an optimisation you add at the end — for an interactive button it is the difference between a toy and a feature.

## Tests and the edges that remain

The feature is covered at several levels: dictionary loading and tokenisation (including the wrong-letter ranges and the stale-file check), the OS-to-local fallback router, the settings offers and options, the Enhance button and correction bar, the composer's custom text controller and suggestion bar, the personal dictionary round trip through the profile settings, and the server's guardrails around the AI endpoint.

Honest limits of this version:

- **Chinese is not checked** (no whitespace word boundaries); other scripts rely on the installed dictionary's coverage.
- **The personal dictionary is plain text** — no per-language lists yet; a word added once is accepted by every installed language.
- **Android keyboards vary.** Some languages' OS spell checkers return only underlines with no suggestions; for those spans the app enriches the suggestions from the local dictionary without re-checking the whole draft.
- **The AI pass handles one draft, not a thread**, and only when pressed. It is intentionally opt-in, not a background service.

## FAQ

### Does spell check work in encrypted chats?

Yes — the underline check runs on the device and never sends the draft anywhere. The AI Enhance button is the one part that needs the server, so encrypted chats do not show it and cannot call it.

### Does it work offline?

Yes. English is bundled and the other dictionaries are downloaded word lists stored on the device; checking needs no connection. The optional AI pass is the only part that requires a network.

### Why are some correct words still underlined?

The checker only underlines a word when some installed dictionary has a suggestion within two edits, so most names stay quiet, but a rare word or a proper noun in a language whose list is not installed can still be flagged. Tap it and choose **Add to dictionary** — the word will be accepted from then on, across your devices.

### Which languages can I download?

German, French, Portuguese, Spanish, Russian, Hindi, Korean, Arabic and Indonesian, plus the bundled English list. Chinese is excluded because the checker tokenises on whitespace word boundaries.

### Can I change or turn off the underlines?

Yes. Settings → Language → Spell checking has the master switch, an AI button toggle, three underline styles (Wavy, Dotted, Solid) and a colour picker with the theme default plus six presets. A small gear in the suggestion bar takes you straight there.

### Will the app send my draft to an AI automatically?

No. Nothing is sent while you type or pause. Only tapping the Enhance icon or pressing `main+Enter` starts a check, and only in a plaintext chat.

### What happens if I accept the wrong suggestion?

The composer's leading icon becomes Undo for five seconds with a countdown ring, and `main+U` does the same. Escape closes the bar and skips that word, leaving the text as it was.

## Watch it in action

If you would rather see it than read it, the 52-second demo shows a Korean-to-German chat, a typo flagged before sending, the suggestion bar in place, and a word added to the personal dictionary:

[Watch the spell check Short](https://youtube.com/shorts/6_Ykvu9j8L8)

## This is part of a series

The same instinct — keep the chat calm, keep the draft local, make corrections reversible — runs through [original-quality media in a Flutter chat](https://frankmilvus.github.io/folcadi-articles/articles/2026-12-23-original-quality-media-flutter.html) and [a translation engine that reads chats and the feed](https://frankmilvus.github.io/folcadi-articles/articles/2026-12-20-translation-engine-chat-feed-flutter.html). If you would like spell check to cover a language that is missing, work in a different way on mobile, or handle a surface where the bar still gets in the way, tell us which one and what you typed.
