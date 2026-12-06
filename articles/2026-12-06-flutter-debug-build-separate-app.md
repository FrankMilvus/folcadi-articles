---
layout: post
title: "Two icons on one phone: why Flutter debug replaces your Play app"
description: "Why running a Flutter debug build can uninstall your Play copy — and how a separate debug identity lets both installs coexist."
tags: flutter, android, showdev, mobile
published: true
canonical_url: https://frankmilvus.github.io/folcadi-articles/articles/2026-12-06-flutter-debug-build-separate-app.html
image: https://raw.githubusercontent.com/FrankMilvus/folcadi-articles/main/images/2026-12-06-flutter-debug-build-separate-app.png
---

You plug in your phone, press **Run** in Flutter, and the app you installed
from the Play Store disappears. When testing is over, you download it again —
and your data is gone. It feels like the app crashed, or like the phone
uninstalled it for no reason.

It is not a crash. The phone did exactly what Android is supposed to do when it
is asked to replace an app with a build signed by a different key. That is the
whole story, and once you see it, the fix is small: give the debug build its
own identity.

## What happens on the phone

A normal Flutter debug session installs under the same package name as the
release app. The Play copy and the debug copy look like the same app to
Android, so the installer tries to update one with the other. Halfway through,
it notices that the signatures do not match. Android will not update across a
signing-key change, so the Flutter tool uninstalls the existing app first and
then installs the debug build.

The result is predictable:

- the Play app disappears;
- the debug build takes its place;
- reinstalling from Play later starts with fresh local data;
- every Flutter Run repeats the cycle.

If you only ever test on a phone that has no Play install, you may never notice.
The problem appears the moment a real user's build and your development build
meet on the same device.

## Why the signatures are different

Google Play does not ship the APK or bundle you uploaded. With Play App Signing,
Google removes the upload signature and re-signs the app with Google's
app-signing key. The copy on the phone is therefore signed by Google, not by
the key on your laptop.

A debug build is different. Flutter and Android sign it with the standard
debug keystore generated for development. That is deliberately a throwaway key:
it is not secret, it is not the release key, and every developer has one.

Android compares the two. Two different keys mean two different app identities.
An update has to come from the same signer, so the only way to install the
debug build over the Play app is to remove the Play app first.

The same rule explains a related surprise: a locally built release APK also
cannot update a Play install, because Play re-signed the installed copy. Only a
build that came through Play carries the right signer.

## The fix: stop pretending the debug build is the release app

The clean solution is to make the debug build a separate application, not a
replacement. In Flutter, that means giving the debug build type a distinct
package identity and a distinct label.

The app now installs two icons side by side:

- **Folcadi** — the Play build, signed and delivered by Play;
- **Folcadi Debug** — the build a development run installs, signed with the debug
  key.

Running the app updates only the debug copy. The Play copy, its login session
and its data are untouched. There is no uninstall, no reinstall, and no lost
chat history.

The debug icon also carries a small badge — a red disc with a white d in the
corner — so the two icons are easy to tell apart at a glance. The label alone
helps, but the badge matters on a home screen where both icons sit next to each
other.

## What still changes when two installs exist

Separate identities solve the destructive part, but they do not make the two
apps identical. A few behaviours are worth knowing before you rely on the
debug build for release testing:

- **Push notifications reach both installs.** The debug app is a separate
  installation with its own device registration, so a message or call can ring
  twice while both apps are installed.
- **Play-only features still need a Play install.** Anything that asks Play to
  confirm the installation, such as age signals, does not work in a debug
  build.
- **Links may ask which app to open.** Verified app links belong to the release
  package. While both installs are present, custom-scheme links and share
  intents can show Android's chooser.
- **Release-shaped testing belongs on a Play testing track.** A locally built
  release APK cannot update the Play install either. Use the internal-testing
  track when you need the real signing path.
- **The update banner compares build numbers.** If the Play build is ahead of
  your local checkout, the debug build may show an update prompt that opens the
  Play listing. That is expected, not a bug in the debug build.

None of these brings the original problem back. They are the normal trade-offs
of running two real installations on one phone.

## Why not just uninstall and reinstall every time?

You can. It works, and for a one-off test it is fine. But it is slow, it
destroys local state, and it makes the phone a bad place to reproduce user
reports. A separate debug identity costs a small amount of build
configuration and removes that whole class of accidental data loss.

It also makes the phone more useful for day-to-day development. You can keep
the Play build signed in as a real user, keep the debug build signed in as a
test account, and compare the two without either one fighting the other.

## FAQ

### Will this break Google Sign-In in the debug build?

Not if the debug package is registered with the same Firebase project and its
debug signing certificate is added there. Registering the Android app also
creates the matching OAuth client, so the existing sign-in flow keeps working.
If sign-in returns a developer-error code, the usual cause is a missing debug
package or certificate registration.

### Does the release app still update from Play normally?

Yes. The release application id and signing path are unchanged. Only the debug
build type gets the extra suffix, label and icon.

### Can I use a completely different package name instead?

Yes, but a suffix is the smallest change that preserves the same source set and
build configuration. A completely different id is useful when you want a
completely separate app in the store or in testing, not just a second install
for development.

### Why does a new debug run still install over the old debug build?

That is fine. Both are signed with the same debug key, so Android treats it as
a normal update of the debug app. The Play copy is a different signer and a
different application, so it is not touched.

### Is the debug app safe to leave installed?

It is a development build. Do not ship it, do not add its package id to store
configuration, and do not treat its data as production data. Keeping it around
for testing is the point.

## For developers

The implementation is a build-type change, not a runtime switch.

In the Android build configuration, the debug build type sets a suffix and a
version-name suffix:

```kotlin
buildTypes {
    debug {
        applicationIdSuffix = ".debug"
        versionNameSuffix = "-debug"
        manifestPlaceholders["appName"] = "Folcadi Debug"
    }
    release {
        manifestPlaceholders["appName"] = "Folcadi"
    }
}
```

The manifest reads the label from the placeholder:

```xml
<application android:label="${appName}" ... />
```

The launcher icon is handled with a debug-only resource overlay. A small script
renders the badged icon from the main launcher artwork into the debug source
set, so the Android resource merger picks it up only for debug builds. The
adaptive icon needs one extra step: the foreground is drawn in a coordinate
space that is larger than the visible circle, so the badge has to be positioned
in that inset space to land in the same place on screen. Re-running the script
is idempotent.

A suffixed package is a new Android application as far as Google services are
concerned. The debug package and its debug signing certificate need to be
registered with the same Firebase project, which produces the matching OAuth
client for Google Sign-In. That is a one-time setup per developer machine,
because each machine has its own debug keystore.

The daily flow does not change: `flutter run` installs the debug application,
and the release build still produces the original package. If an older
debug-signed build with the production id is still on the phone, uninstall it
once; it will block the Play install until it is gone.

The source of truth for the setup is the project's Android debug build doc.
