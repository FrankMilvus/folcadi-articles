---
layout: post
title: "Encrypted chats, honestly: what the lock does not promise"
description: "Encryption hides what you say, not who you talk to or when. An honest look at what opt-in encrypted chats cover in Folcadi — and the risks they do not remove."
tags: encryption, privacy, security, folcadi
published: true
canonical_url: https://frankmilvus.github.io/folcadi-articles/articles/2026-12-08-encrypted-chats-not-privacy-first.html
image: https://raw.githubusercontent.com/FrankMilvus/folcadi-articles/main/images/2026-12-08-encrypted-chats-not-privacy-first.png
---

A lock icon is a promise about one thing. It says the words inside this conversation are scrambled before they leave your device, and only the person you are talking to can unscramble them. It does not say the app cannot see that you are talking, how often, for how long, or to whom.

That distinction matters more than most product pages admit. Folcadi has encrypted chats. It is not a privacy-first messenger, and it is not trying to be one. This post is the honest version of that sentence: what the lock covers, what it deliberately costs, and what it leaves exposed.

## What the lock actually promises

An encrypted chat in Folcadi is opt-in. You start it from a friend's profile or from the chat menu, and it becomes a second conversation with the same person — a separate thread with a lock next to its name. Your normal chat is still there, unchanged, because the two are different conversations rather than one conversation in two modes.

Inside the encrypted thread, messages are encrypted on your device before they are sent. The service stores and relays ciphertext. It does not hold the keys, so it cannot read the message body, and it cannot reconstruct it later. The keys live on your device, not on a server.

That is the whole promise. It is a real one, and it is worth having. It is also narrower than "private".

## What an encrypted chat costs you

Confidentiality is not free, and the price is paid in features. An encrypted thread is text-only today. You cannot attach a photo, send a voice note, or start a video call in it. Translation, transcription, and search are switched off there too, because each of those features needs the service to understand the content, and the service cannot.

The app also stops being able to help in smaller ways. The chat list cannot show what the last message said; it shows a locked placeholder instead. A notification can say that an encrypted message arrived, but not what it said. If you are the kind of person who relies on searching a year of chat history from a new phone, an encrypted thread will feel like a step backwards.

None of that is a bug report. It is the same trade every encrypted messenger makes: the less the server can read, the less it can do for you. Folcadi chose to make that trade explicit and per-conversation instead of applying it to everything and hoping nobody noticed the missing features.

## What encryption does not hide

This is the part that deserves a plain list.

### Who you talk to, and when

The service still has to deliver the message, so it knows which accounts are in a conversation. It sees that a message was sent, when it was sent, and roughly how large it was. It can see a message arriving even when it cannot read it. Repeated patterns — a conversation that lights up every morning, a burst of short messages late at night — are visible as patterns even when every individual message is opaque.

Typing indicators, read state, and presence are separate signals too. They are not inside the encrypted payload, and an encrypted chat does not make them disappear.

### Who you are

Encryption protects content, not identity. Your account has a profile, a friends list, and a history of connections. Someone who can see the social graph can learn a lot without reading a single message. An encrypted chat does not make you anonymous, does not hide that you use the app, and does not stop the service from knowing that two accounts are connected.

If anonymity is the requirement, encryption alone will not deliver it. You need a product whose threat model starts there, with no persistent identity, no friend graph, and no metadata trail. That is a different product, and it is fair to choose it.

### The device in your hand

End-to-end encryption protects a message in transit and on the server. It does not protect the screen you are reading it on. Once a message is decrypted for display, it is plain text in the app's memory, and the app caches recent messages locally so a weak connection does not erase your history. A stolen unlocked phone, a compromised operating system, or a malicious app with the right permissions can read what the encryption protected.

The same is true of backups and screenshots. A screenshot is a copy the encryption never covered. A device backup may contain the app's local data. Encryption is a property of the channel, not a force field around the phone.

### The parts that are still missing

Encrypted chats are one-to-one today. Group conversations are not end-to-end encrypted, and the same account on a second device is not part of the encrypted session yet. Those are deliberate limits of the first version, not claims about what the app does. If your plan depends on either, the honest answer is: not yet.

## Why ship encryption at all?

Because some conversations deserve it, and because the alternative — quietly pretending that server-readable chat is private — is worse.

Folcadi is a language-exchange messenger. Its main job is to help people practise a language with another person, which means translation, transcription, and search are not side features; they are the product. Encrypting everything would remove the reason most people open the app. Encrypting nothing would leave the people who want a confidential thread with no option at all.

So the app offers both, side by side, and labels them clearly. A normal chat is readable by the service so the smart features can work. An encrypted chat is not, and the app tells you which one you are in. That is a convenience feature for the people who want it, not a mission statement for the whole product.

## When encryption is the wrong tool

If your threat model includes a determined adversary who can compel the service, correlate metadata, or seize devices, an app like this is not the right choice — even with the lock switched on. You want a tool built around anonymity from the first line of code, where the default is encrypted, the metadata is minimised by design, and the product does not need to read your messages to function.

Encryption is a lock on a door. It is useful. It is not a guarantee about the building, the street, or who is watching from across the road.

## FAQ

**Does an encrypted chat hide who I am talking to?**
No. The service delivers the message, so it knows which accounts are connected and when messages move between them. It does not know what the messages say.

**Can I use translation in an encrypted chat?**
Not today. Translation needs the service to read the text, and an encrypted chat is specifically the place where it cannot. Use a normal chat for that.

**Are group chats encrypted?**
No. Encrypted chats are one-to-one in this version. Group conversations are normal chats with the normal features.

**Is my chat history safe if I lose my phone?**
The encryption protects the message while it travels and while it sits on the server. It does not protect a copy that has already been decrypted onto a device. Treat your phone's lock screen and your backups as part of your security, because they are.

## For developers

The implementation is deliberately boring, because the interesting part of end-to-end encryption is what you refuse to build.

**Two conversations, not one mode switch.** A private pair can hold a plaintext conversation and an encrypted one at the same time. The uniqueness rule for a private pair includes the encryption flag, so starting an encrypted chat never migrates or overwrites the existing thread. That keeps the rollout opt-in: users who never touch the feature see no change, no migration, and no lost history.

**The server is a relay, not a participant.** It publishes public key bundles, hands out one-time prekeys with an atomic consume so two clients cannot claim the same one, and stores ciphertext. It never runs the ratchet and never sees plaintext. A message carries a per-message encryption flag, and both directions are validated: a plaintext body is rejected for an encrypted conversation, and a ciphertext body is rejected for a plaintext one. There is no downgrade path.

**Feature guards live on the server.** Hiding the translate button in the UI is not a security boundary. Translation, transcription, and search reject encrypted conversations server-side as well, so a modified client cannot ask the service to process content it cannot read. Uploads skip server-side image processing when the conversation is encrypted; in this version the input bar is text-only, so that path is mostly a guard against future mistakes.

**Own messages need a local cache.** With a double ratchet, the outbound chain advances and the sender cannot decrypt its own ciphertext afterwards. The client therefore writes the plaintext of each sent message into a local sidecar keyed by the server message id, and on a later reload it reads that sidecar before trying to decrypt. Incoming messages get the same treatment after a successful decrypt, so leaving and reopening a chat does not turn the history into "unable to decrypt" markers.

**Notifications and previews carry no content.** Push payloads and conversation-list previews use a generic encrypted-message string. Encrypted media is not part of the send path in this version; the input remains text-only.

**Honest limits.** No multi-device session, no group encryption, no server-side search, and no smart features inside the thread. Those are architecture choices, not backlog accidents: each one would require the service to see something it currently cannot.
