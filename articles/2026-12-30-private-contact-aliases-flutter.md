---
layout: post
title: "Private contact aliases: a name you choose, visible only to you"
description: "A chat contact alias belongs to the viewer, not the account: showing your name for someone without leaking it to them or to any other viewer."
tags: flutter, ux, showdev, folcadi
published: true
canonical_url: https://frankmilvus.github.io/folcadi-articles/articles/2026-12-30-private-contact-aliases-flutter.html
image: https://raw.githubusercontent.com/FrankMilvus/folcadi-articles/main/images/2026-12-30-private-contact-aliases-flutter.png
---

A chat list is full of names other people chose for themselves. Some are a delight; some are hard to scan at a glance — a handle with symbols on both sides, an email prefix, a single character, or two people whose display names look almost the same. You cannot ask everyone to rename themselves, and you should not have to. What you want is to call your mum **Mum** in your own list.

That is what a **private contact alias** is: a display name the viewer saves for another account, visible only to the viewer. This is the story of how it works across a chat app, and of the one design rule that carries the whole feature — the alias belongs to the relationship, not to the account it points at.

## What a private contact alias is

A signed-in user can give any other account a private label — up to 60 characters. From then on, that label is used wherever the app shows that person to *this* viewer: the chats list, the open chat header, contacts, search cards, the profile page, group member lists and read receipts.

Three things stay exactly as they were:

- **The other account keeps its real name.** Its own profile, its chat header on their device, and what anyone else sees do not change.
- **The other account is never told.** Saving or removing an alias sends a refresh event to the owner's own devices only. There is no "you were renamed" signal to the target.
- **Other viewers are unaffected.** A third person still sees the real profile name, or their own alias if they saved one.

It is also deliberately distinct from two related features. The public `@nickname` is a handle the account chooses for itself and everyone sees. A global rename changes the account's public name for everybody. A contact alias is neither: it is a personal lens, not a change to the account.

## The rule: the alias belongs to the relationship

The tempting place to store a custom name is a column on the user account. It is also the wrong place: that renames the person for everyone and is exactly the global rename that already exists.

Instead, the alias is a row keyed by the pair **(viewer, target)**, with a uniqueness constraint on that pair. "Which name does this card show?" is not a property of the person — it is a property of the *edge* between two people. Deleting either account removes the row with it, so there is no orphaned label pointing at nobody.

The same idea shows up in the validation. The server trims the input, turns control characters into spaces and collapses whitespace runs, so "  Ana   B.  " and "Ana B." normalize to the same label. A blank result is rejected rather than stored, renaming yourself is rejected, and an unknown target is not found. Because the key is the pair, an update is an upsert on `(viewer, target)` — saving a second time does not create a second row.

The transferable lesson is broader than contacts: when data means *how I see you*, model it on the edge, not on the node. The same pattern fits per-viewer pins, per-viewer filters, or any "my view" preference.

## One viewer, every surface

A label is only useful if it follows the person everywhere you see them. That means the friends list, search results and random-user cards, the other person's profile, group member lists and message read receipts all have to carry the same viewer-scoped field.

The important part is *how* it arrives. The server attaches the alias while building the response, for the authenticated caller only — one batched lookup for a whole page of users rather than a query per row, then the matching label is stamped onto each card. The client never sends "here is my alias map"; it cannot ask for someone else's aliases, and a request for your own profile always comes back without one. Public payloads omit the field entirely.

That shape also keeps a subtle class of bug out of the codebase: because the viewer id comes from the session and not from the request body, two people looking at the same profile at the same moment receive two different labels, each computed independently, with no shared mutable state.

## The label the app shows

On the client, display name resolution is a single precedence rule:

1. the viewer's alias, when one is set;
2. otherwise the account's name and surname;
3. otherwise the email.

The account's original name is kept alongside the alias rather than overwritten, which is what makes the profile header work: the alias is the title, and the real name sits beneath it, with the `@nickname` below that, so you never lose track of who the label refers to.

One small framework detail worth knowing: in Dart, a `copyWith` that treats a `null` argument as "keep the existing value" cannot express "remove the alias". Clearing it needs an explicit flag, and code that rebuilds chat objects when a chat is cleared has to carry the alias forward, or the custom name quietly vanishes after an unrelated reset. Both are the kind of thing the model-level tests pin down.

## Two doors, one dialog

There are two ways to set an alias, and they share one dialog so the rules cannot drift:

- **On the profile** — a small pencil beside the name on another account's page. It is hidden on your own profile, where a self-alias is meaningless.
- **From the chats list** — select a single friend or bot with a long press, and the action row offers **Set custom name**.

The dialog is prefilled with the current label, limits input to 60 characters, and offers Save, Cancel, and — only when an alias already exists — **Remove**, which resets the card to the real name. The profile and the chat list update from the returned value straight away: a row is patched locally, and an open chat updates its header and reply names without a refetch. The server's refresh event to the owner's other signed-in devices covers the rest. Across the app, the alias feeds the same resolved display name that call screens, the create-group picker, group member lists and notification lookups already read.

## What it does not do yet

An honest list of the edges of this first version:

- **Server push notification text** still uses the sender's real name. An alias is a display label for surfaces that render your contact data; it does not rewrite notification copy generated elsewhere.
- **Global server-side search does not match an alias.** The Contacts screen filters locally by the displayed name, so typing the alias narrows that list, but the server's user search searches real names. An alias-aware search is a sensible follow-up, not something to pretend exists.
- **It is a display label.** Message content and the stored account are untouched.
- **60 characters, plain text.** No formatting, no icons.

## Tests

The feature is covered on both sides of the API:

- normalization and validation (trim, whitespace collapse, empty and over-long rejection, no self-alias);
- set, update and clear, including the upsert on the viewer–target pair;
- owner-only visibility in friend and search payloads, and group-member isolation;
- the route wiring for set and delete;
- profile and user fetches carrying the viewer's alias while the own profile carries none;
- on the Flutter side: display-name precedence, the clear flag, profile and group parsing, and the exact set/clear requests against a mock HTTP client;
- the shared dialog's prefill and its Save / Remove / Cancel results.

## FAQ

### Does the other person see the name I gave them?

No. The alias is stored against the pair you and them, and every response that carries it is built for the signed-in viewer. Their own profile and their own device show their real name.

### Will they be notified or know something changed?

No. A change emits a refresh to your own signed-in devices so your lists reload. Nothing is sent to the target.

### Is this the same as a nickname or a global rename?

No. A public `@nickname` is chosen by the account and visible to everyone. A global rename changes the account's public name for everybody. A private contact alias is visible only to you.

### What happens if the other person changes their name?

Your alias still wins while it is set. Remove it and the card falls back to whatever name the account uses now.

### Can I rename myself?

No — the server rejects it, and the profile pencil is hidden on your own page.

### How long can an alias be, and what about odd characters?

Up to 60 characters; surrounding whitespace is trimmed and runs of spaces and control characters are collapsed. An alias that is blank after normalization is rejected.

### Does it work for bots as well as people?

Yes. A bot row in the chats list can be selected like any single friend, and the same action row offers **Set custom name**. The alias is your label for that chat either way.

## This is part of a series

Viewer-scoped labels are the same instinct as [a friend count you can switch off](https://frankmilvus.github.io/folcadi-articles/articles/2026-11-12-friend-counts-privacy-flutter.html): the data you see about other people should be shaped by who is asking. If you would like an alias-aware server search or an alias on a surface this version does not cover, say which one and what you would want to see.
