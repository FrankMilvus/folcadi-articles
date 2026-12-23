---
layout: post
title: "Send it in full quality: an original-media switch in a Flutter chat"
description: "Chat photos were always downscaled and re-encoded. Turning compression off keeps the original bytes — and the server had to honour it too."
tags: flutter, ux, showdev, folcadi
published: true
canonical_url: https://frankmilvus.github.io/folcadi-articles/articles/2026-12-23-original-quality-media-flutter.html
image: https://raw.githubusercontent.com/FrankMilvus/folcadi-articles/main/images/2026-12-23-original-quality-media-flutter.png
---

A chat app's default photo path is a chain of lossy edits. Folcadi's chain was
three steps long: the client downscaled every picked photo to about 1024 px on
the short side and encoded it as JPEG at quality 80; the server then re-encoded
that JPEG to WebP at quality 85 and stripped the EXIF; and every video was
transcoded on the way out. For a photo of a receipt or a quick *look at this*,
that is the right trade — small, fast, cheap on mobile data. But if you were
sending a picture you cared about, there was no switch to say **keep this one**.

The new setting is **Settings → Storage & Downloads → Media quality →
Compress photos and videos**. It is on by default for every tier. Turn it off
and the next photo or video you send leaves the device at its original
resolution, in its original format where every client can display it, and the
server stores those bytes without running its own WebP pass.

That last clause is the whole engineering story. A switch on the phone would
have been a lie unless the upload pipeline and the server agreed to keep the
original too.

## What the switch promises — and what it does not

The toggle is deliberately honest about its tradeoffs in the hint under it:

- Larger files use more mobile data and more of your storage.
- The server limits still apply: **512 MB per file** and a **2 GB per-user
  quota**.
- Files over 512 MB are always compressed, even when the switch is off.
- Original media keeps camera metadata, including location.

The last point is not a footnote. A messenger that quietly strips EXIF when it
compresses should not quietly stop stripping it when you ask for originals —
the setting says it keeps the metadata, so the UI says so up front and the user
can decide whether that photo should carry a GPS tag.

## A client-only switch would have lied

Suppose the client simply skipped its image compression step and uploaded the
picked file. The bubble would look right on the sender's device and wrong
everywhere else: the server still ran its image optimisation pass, converted
the upload to WebP q85, and dropped the metadata. The user would have turned
off compression and received a compressed file anyway.

So the flag travels with the bytes. The upload request carries a
**preserve-original** flag:

- On the single-shot upload it is a form field alongside the file.
- On the chunked upload it is part of the start request and is written into
  the on-disk manifest, because a resume or a re-init after an interruption
  must not silently restart the job as a compressed upload.

With the flag set, the server skips image optimisation and stores the original
bytes under the original extension. It also stops buffering the whole file in
memory for that path; a large original streams from disk to storage instead.
Nothing about the flag changes the response shape or the message model — the
message still points at an uploaded URL, and the receiving client still reads
the image dimensions attached to the message so the bubble settles at the
right aspect ratio before the download finishes.

That symmetry is the part worth copying in any app with a "keep original"
option: the choice has to be one piece of state on one request, not a local
preference that only the first hop honours.

## What "original" means in practice

"Original quality" is not "always the exact same bytes". A few edge cases are
part of the feature, not exceptions bolted on afterwards.

### Formats other devices cannot decode

JPEG, PNG, WebP and GIF are safe to send untouched: every Folcadi client can
display them. HEIC/HEIF, TIFF, AVIF, BMP and ICO are not. On a phone, HEIC is
often the camera's default format, so sending it raw would leave recipients on
other platforms with a broken bubble. With compression off, those files are
converted on the device to a **full-resolution JPEG at quality 95 with no
downscale**, and the original file is only used if the conversion itself fails.

The result is the original pixel dimensions; it is not the exact original
bytes. That is a better place to draw the line than "send the HEIC and let
half the recipients see an error".

### Size thresholds

- Originals over **10 MB** use the chunked, resumable upload path. The
  threshold is about size, not file type, so a huge PNG follows the same route
  as a huge video.
- Originals over **512 MB** fall back to the normal compression path. The
  settings hint says this directly, and the client checks the file length
  before deciding.

### Image dimensions without decoding

The compressed path got pixel dimensions for free from the encoder. For an
uncompressed original the client reads them from the encoded header
(`ui.ImageDescriptor`) rather than decoding the whole bitmap into memory. A
50-megapixel photo therefore does not need a 200 MB allocation just to tell
the recipient's bubble how tall it is.

## One setting, read in one place

The preference lives in one app-wide notifier and is synced to the account
profile, like the other appearance and storage settings. It is also cached in
local storage so a cold start applies it immediately instead of using the
compressed default for the first few seconds before the profile request
returns.

The upload pipeline is the only reader that matters. A photo sent from the
main chat, an album, the tunnel chat, the image editor's Send path, or a video
picked from the gallery all pass through the same pipeline, and all check the
same value. That is why there is no per-surface copy of the switch to drift —
the image editor used to have its own send path and now honours the same
setting before it hands the file over.

The new control is also indexed by Settings search, so typing *compress* or
*quality* finds it without remembering which page it lives under.

## Limits and the honest costs

Sending originals trades bandwidth for fidelity, and both sides pay:

- Uploads get larger and take longer on a slow connection. The existing upload
  progress, cancel and retry behaviour is unchanged, and the durable outbox
  still stores the final file path and dimensions so a retry after a restart
  re-sends the prepared file rather than recompressing it.
- Recipients download larger files. A chat photo that used to be a few hundred
  kilobytes can now be several megabytes.
- Storage is bounded as before: the 2 GB per-user quota and 48-hour cleanup
  still apply. The feature does not lift a limit; it spends the existing
  budget on quality instead of letting the server think the file is smaller
  than it is.
- Metadata is retained. If the photo carries a location, the recipient gets
  it. The setting says so, and a user who does not want that should leave
  compression on for those photos.

The default stays **compress**. Most people sharing a quick photo on mobile
data do not want a multi-megabyte upload, and the switch is for the case when
quality matters more than size.

## A stale limit found on the way

While wiring the size check for originals, the client's maximum upload size
turned out to still say **80 MB** — a leftover from before the upload path and
the server were raised to 512 MB. Nothing had surfaced it while the client
always compressed its input below that ceiling; letting a user send an
uncompressed file would have hit the stale check first and failed a perfectly
valid 90 MB upload.

The constant now matches the server and the chunked path, with a parity test
holding the numbers together. The lesson is old and still true: a limit
duplicated in two languages drifts the moment one side moves, and the bug only
shows up when a previously unreachable branch becomes reachable.

## What we tested

- **Backend contract tests** cover a single-shot upload and a chunked upload
  both with and without the preserve-original flag, and assert that the stored
  bytes and extension are the originals when the flag is set.
- **Client pipeline tests** cover original and compressed image and video
  sends, the flag reaching the upload request, HEIC conversion to full-size
  JPEG, the over-512 MB fallback to compression, and large originals taking
  the chunked route.
- **Settings tests** cover the default being on, the limits hint, the toggle's
  notifier, profile sync and local cache round-trip.
- A **limit parity test** keeps the client's maximum in step with the server's.
- The **image editor's send path** is covered by the shared pipeline tests.

## FAQ

**Does turning off compression make my photos arrive as files?**
No. They still arrive as photo or video messages in the chat. The switch
changes the bytes and the size, not the message type.

**Why not just send everything at original quality all the time?**
Most chat photos do not need it, and uncompressed video is expensive for both
the sender and the recipient. A default that compresses keeps the normal case
fast; the switch is there when you know this is the photo that matters.

**Will the other person know the photo was sent as an original?**
The bubble shows the photo at its proper dimensions. There is no badge or
special label, by design — the message is still a normal photo message.

**What happens to a HEIC photo?**
It is converted on the device to a full-resolution JPEG at high quality so
every client can display it. That is the one case where "original quality"
means original resolution rather than the literal original file.

The change is a small switch with a long tail: one preference, one flag on
every upload path, and a server that skips its own optimisation only when the
client asked it to. If you try it, the photo that finally looks the way you
took it is the whole point.
