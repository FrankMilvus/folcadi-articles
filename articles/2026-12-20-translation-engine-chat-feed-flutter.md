---
layout: post
title: "Read any chat in your language: one translation setup for all"
description: "Choose On this device, Folcadi AI or Premium AI once, then let chat, feed and an honest fallback path do the rest."
tags: languageexchange, folcadi, flutter, showdev
published: true
canonical_url: https://frankmilvus.github.io/folcadi-articles/articles/2026-12-20-translation-engine-chat-feed-flutter.html
image: https://raw.githubusercontent.com/FrankMilvus/folcadi-articles/main/images/2026-12-20-translation-engine-chat-feed-flutter.png
devto_video: wgpUQJzelIk
---

When you are learning a language, the conversation you can already have is
worth more than the one you are waiting to be ready for. A message arrives
from a friend in Spanish or Portuguese, and the gap between what you can read
and what you want to understand is small — usually one sentence.

Folcadi puts translation under the sentence instead of in a separate tab. Turn
it on once in **Settings → Language → Translation**, and incoming messages are
translated in place. Feed posts use the same setting, so a friend's post in
another language opens with the translation already there. The original text
stays above it, and one tap can hide or bring back the translation whenever
you want to practise reading the real thing.

Prefer to see it in motion?
[Watch translation in action in a 40-second Short](https://youtube.com/shorts/wgpUQJzelIk).

## One place for every translation

Open **Settings → Language → Translation** and the page shows the whole
translation setup at once:

- **Translate messages automatically** — incoming messages appear with a
  translation under the original. You can still read the original at any time.
- **Translation method** — choose **On this device**, **Folcadi AI** or, on a
  paid plan, **Premium AI**.
- **Read messages in** — choose the language you want to read, or leave it on
  your app language.
- **Translate my own messages** — off by default, so your own writing stays as
  you typed it unless you ask for translation too.
- **Translate posts automatically** — the feed uses the same method and
  language as chat.
- **Show original text** — keep the original above the feed translation, or
  show only the translated version.
- **On-device fallback** — keep a language pack on your phone so translation
  can continue when the online service is slow or unavailable. It is on by
  default.
- **Offline languages** — download the packs you want to use without a
  connection.

The same choices follow you between screens. A translation you see in a chat
is produced by the method you picked in Settings, and a feed post uses that
same method rather than a separate feed translator. The controls to hide and
restore a translation live where the text is: tap a message in a chat and
choose **Hide translation** or **Show translation**, or use the translate
button in the feed header to switch the whole feed between translations and
originals.

## Choosing the method that fits you

There is no single best way to translate a message, because people want
different things from it. The three methods make that trade-off explicit.

**On this device** runs on the phone itself. It works without internet, and
your messages stay on your phone. It is available in the Android and iOS app,
using language packs you download ahead of time. This is the option for
privacy, for travelling, and for long study sessions where you do not want a
network round trip between you and the sentence.

**Folcadi AI** is the default. It translates from Folcadi's own engine on every
platform — Android, Windows and Linux — with nothing to download first. It is
the everyday choice when you want good translations without managing language
packs.

**Premium AI** is the paid option for the highest-quality models. It is for
people who want the best wording on longer or more nuanced messages, and it is
clearly marked as Premium in the selector. Free accounts never get routed to a
paid model by accident.

There is one platform detail worth stating plainly: if your account chose
**On this device** on a phone and you sign in on a desktop, the desktop has no
on-device pack to use. It falls back to Folcadi AI for that session, while
leaving your saved account choice as On this device so your phone is not
changed behind your back.

## What happens when the chosen method is not available

Real life is not always online. A phone loses signal, a paid allowance runs
out, a server has a bad minute. The useful question is not whether fallback
exists, but whether the app is honest about what actually happened.

The fallback order is simple and differs by what you chose:

- **Premium AI** can fall back to **Folcadi AI**, then to **On this device**
  when the fallback switch is on and a pack is available.
- **Folcadi AI** can fall back to **On this device** under the same conditions.
- **On this device** never moves to a server on its own. If the pack cannot
  translate the message, the app says why instead of quietly sending your text
  somewhere else.

When a translation came from a backup method rather than the one you picked,
the app says so. A chat bubble labels the result as a backup, and a feed card
adds a backup marker next to its translation label. An offline result is
labelled **Offline Translated**, so it is not confused with the online engine
you normally use. The labels are deliberately visible: a translation that came
from a different engine is still useful, but you deserve to know which one
wrote it.

The app also remembers a failure for a short while. If the paid engine times
out, the next message does not pay the same timeout again; it goes straight to
the fallback and tries the paid engine again after a cool-down. That keeps a
bad minute on one service from turning every following message into a spinner.

The target language has its own safety net. If **Read messages in** is not set,
Folcadi uses the mother language from your profile. If that is missing too, it
uses your app language. An unset preference therefore does not leave messages
untranslated while you look for the setting.

## Why the settings page no longer surprises you

One of the quiet bugs in an earlier version was the settings page itself. It
assumed every translation target needed an on-device language pack, so simply
opening the page could rewrite your read language to a language you had
downloaded. That was wrong for two reasons: the AI methods need no pack at
all, and deleting a pack should not silently change the language you read in.

Now the read language is yours to choose, and the offline packs are clearly
just that — offline packs. Deleting one stops offline translation for that
language; it does not change your preference or move your chat translation to
another engine.

The other quiet bug was in cached results. If a premium translation had
degraded to the standard engine because of a quota or outage, the result was
still stored under the engine that actually served it. After a restart the
label stayed honest instead of turning a backup result into a premium one.
Cached translation is still translation, but the engine name on it has to be
true.

## Why paid translation stays predictable

Premium translation costs real money to run, so it is bounded on purpose. A
daily character allowance is checked per person and across the service before
a paid request is sent. The allowance is reserved before the call, not counted
after it, so simultaneous messages cannot overshoot the limit. If the paid
engine fails, the reserved amount is returned.

When an allowance is used up, the message still translates through the next
engine in the chain, with the backup label, instead of failing or charging
unexpectedly. Free accounts stay on the free engines. The result is a simple
promise: Premium AI improves the translation when it can, but a busy day never
turns into a surprise bill or a wall of errors.

## What translation does not promise

Translation is reading help, not a replacement for learning the language. It
handles short everyday messages well, especially on-device, and it can miss
nuance in idioms, jokes or long arguments. Keeping the original visible is
part of the design because the original is the message; the translation is a
lens over it.

It also does not translate your own messages unless you turn that on, and it
does not touch encrypted conversations. Those boundaries are intentional: a
translation feature should be useful without quietly expanding where your text
travels.

## For developers

Before Babel, manual Translate and feed cards now share one engine selector
and one fallback service, instead of three implementations that drifted apart.

The chain is `Premium AI → Folcadi AI → On this device` for a premium request
and `Folcadi AI → On this device` for the default. On-device is reached only
when the offline-fallback switch is on, the platform supports the on-device
kit, and a pack exists for the detected source language. An explicit On-device
selection is terminal: it never escalates to a server. On a platform without
the kit, the stored preference stays On-device while a degraded flag lets the
session use Folcadi AI, so a desktop login cannot overwrite the phone's
privacy choice.

Each attempt reports both the requested and served engine; a mismatch is
labelled as a backup in chat and feed, and an offline result keeps its own
label. A per-engine cool-down (two minutes for a transient failure, ten for a
premium entitlement failure) skips the failed engine on the next message.
Server-side degradation returns the served engine and a fallback reason, and
the client cools the paid engine down when the server absorbed the failure
instead of retrying the same timeout for every message.

Target resolution is explicit read language → profile mother language → app UI
language. Auto translation backfills the newest eligible messages when a chat
opens and translates newly loaded older pages in chronological order; own
messages are queued after the optimistic bubble is promoted to its real id so
cache keys match history.

Caching keys on target language, engine, model and source text, and stores the
engine that actually served the result. A premium-to-standard degrade is stored
only under the standard engine, so a later premium request is not served free
output as premium. The premium path reserves daily per-person and service-wide
character budgets atomically before calling the hosted model and refunds on
failure; the completion cap is converted to characters so the reservation
reflects billable output. A 4xx request error does not cool an engine down —
the request itself is the problem — while transient failures get bounded
retries with backoff.

The two settings bugs are covered by the same rule set: changing engines does
not require an offline pack, deleting a pack does not rewrite the chosen read
language, and a cached result keeps the label of the engine that produced it
across a restart.
