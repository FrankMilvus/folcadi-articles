---
layout: post
title: "Send all 100 photos, not just the first 10"
description: "Picking 24 photos for a chat album used to drop 14 with a toast. Now every pick stays staged and is sent as consecutive albums of 10 in order."
tags: flutter, ux, showdev, folcadi
published: true
canonical_url: https://frankmilvus.github.io/folcadi-articles/articles/2026-12-21-album-split-consecutive-albums-flutter.html
image: https://raw.githubusercontent.com/FrankMilvus/folcadi-articles/main/images/2026-12-21-album-split-consecutive-albums-flutter.png
devto_video: jvVkAUSsxtw
---

You know the moment: you have been out with friends, you pick 24 photos from
the gallery to send in one go, and the app answers with a small toast. **Albums
are limited to 10 photos (14 skipped).** The 14 photos were not sent; they were
not staged; they were simply gone from the selection.

Folcadi is a language-exchange messenger, and photos are part of how people
share what they are doing with a language partner. The right outcome for a big
selection is simple: every photo you picked should be sent, in the order you
picked it. A photo bubble still should not turn into a wall of 100 thumbnails,
so the app now stages every pick and sends it as **consecutive albums of at
most 10**.

Prefer to see the flow?
[Watch 24 photos arrive as three albums in a 42-second Short](https://youtube.com/shorts/jvVkAUSsxtw).

## The 10-photo limit was real; the silent drop was not

The 10-photo cap is not an arbitrary annoyance. It is a contract with the rest
of the chat:

- The server validates an album as a group of **1 to 10** messages, each
  carrying an album id, an index and the group size. A single album cannot be
  larger than that.
- The album grid is designed for up to 10 tiles in one bubble: 2, 3, 4, 5, 6
  and 7–10 each get a deliberate layout. More tiles in one bubble stop being
  readable on a phone.
- Chat history loads in pages of 50 messages. The album's first photo is its
  anchor: it carries the caption, the reply target and the timestamp. Push a
  group past a page boundary and the anchor can sit on a different page from
  the rest of its photos.

Given those constraints, a single unbounded album is a trap. Someone still has
to decide what happens when the selection is bigger than one album. The old
answer was to truncate the selection when you picked it. That is the worst
place to make the decision: the user selected photos, saw them briefly, and
lost most of them to a toast that is easy to miss.

The new answer is to keep the selection whole and split it at send time. A
24-photo pick becomes albums of **10, 10 and 4**. A 100-photo pick becomes ten
albums of ten. The backend contract does not change, and no photo is dropped.

## What sending 24 photos looks like now

Open a chat, tap the attach button and choose **Images**. After you pick the
photos, the composer shows a horizontal staging strip above the input:

- **24 photos · drag to reorder** tells you how many are staged.
- **Will be sent as 3 albums** appears under it as soon as the selection spans
  more than one album.
- Each thumbnail has a ✕ to remove it, and long-pressing a thumbnail lets you
  drag it to a new position. The strip order becomes the send order.
- The message field is still the caption. Whatever you type stays on the
  **first photo of the first album**, not repeated under every album.

When you tap send, the strip closes and the pending bubbles appear in the chat
straight away while the photos compress and upload. The albums upload in order
and land as ordinary album bubbles. Tap any of them and the full-screen viewer
opens at that photo; swiping moves through the album and then through the rest
of the chat's photos in album order.

The same splitting runs in the tunnel chat's album send, so a large pick
behaves the same wherever you send it.

## Why split on the client

The split is a pure list operation. It does not need to know about uploads,
timing or message ids:

```dart
List<List<File>> splitAlbumFiles(List<File> files) {
  final albums = <List<File>>[];
  for (var i = 0; i < files.length; i += KAppConstants.maxAlbumSize) {
    final end = i + KAppConstants.maxAlbumSize;
    albums.add(files.sublist(i, end < files.length ? end : files.length));
  }
  return albums;
}
```

`KAppConstants.maxAlbumSize` is 10 and mirrors the server's `MAX_ALBUM_SIZE`.
Each chunk becomes one album with its own album id, and each photo gets its
index inside that album. The first photo of the whole selection keeps the
caption and the reply target; that is the anchor of the first album. Every
later album starts with an empty caption and no reply. The sender's own bubble
grouping has no special case for this: an album is rendered by the shared album
id and ordered by the album index, not by the order in which the uploads happen
to finish.

There are two small pipeline details worth stating:

- **All pending bubbles are created immediately.** You tap send once for 24
  photos; you should see 24 placeholders right away, not watch three albums
  appear one after another. The uploads then resolve each placeholder as it
  finishes.
- **Concurrency stays bounded.** The upload manager lets at most three sends
  compress or upload at once. That bound was already there for a 10-photo
  album; with 10, 10 and 4 queued at once it matters more, because opening 24
  simultaneous compressions would spike memory and fight for the connection.

Each album is also still made of normal messages. Reactions, read receipts,
delete, forward, save and share, the offline outbox and the server's
per-message cleanup keep working without any album-specific branches. The
album fields are just grouping metadata on top of the one-row-per-media
invariant.

## The strip should guide, not warn

The old strip was built around the cap: if you picked more than it could show,
it displayed a small **+N** badge and the app raised a toast on send. Both are
gone. The strip now shows the full staged selection and adds the split hint
only when it will actually split. Removing the truncation also removed the
`pendingAlbumOmitted` state and the limit message from the send path.

We replaced the old limit string in the translations with a new one for the
hint. English is the source of truth for new copy: other locales fall back to
the English hint until they are translated, which is better than shipping a
stale "skipped" message in every language.

One thing did not change: albums are media-only, and encrypted chats still do
not carry media. A large pick in an encrypted chat is rejected the same way a
single photo is today.

## What we tested

The split helper is covered directly in `album_split_test.dart`: an empty
list, a selection under the cap, an over-cap pick split without dropping
anything, and a 100-photo pick becoming ten albums of ten. The composer and
strip tests cover staging, removing and reordering; the l10n parity test keeps
the new hint key consistent across the ARB files.

The user-visible test is the one in the Short: 24 photos staged, three albums
sent, every photo present and in order. If you want to try it yourself, open a
chat, tap the attach button, choose **Images**, and select as many photos as
you like. The strip will tell you how many albums it is going to be.

## Small follow-up worth knowing

Album photos are uploaded as separate messages, so their server timestamps
follow upload completion rather than the position in the strip. The bubble
already sorts by the album index, and the full-screen gallery and shared-media
view use the same ordering, so the photos read in the order you picked even
when a later photo finishes uploading first.

If you send a caption with a large selection, remember it rides on the first
photo. A short caption on the first album is often all a set of photos needs;
the preview in the chat list shows the first photo and the caption together.

That's the whole change: the limit is still 10 per album, but the selection is
no longer the place where that limit costs you photos.
