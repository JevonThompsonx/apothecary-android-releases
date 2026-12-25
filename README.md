# zApothecary for Android

A home reference for teas, herbs and supplements: what is on your shelf, what may help with a
problem, and what should not be combined. This repository holds the signed APKs, for Obtainium and
for direct download.

> **The app needs its own server and an API key, and does nothing without them.** The server and the
> source code are private and not available here. Install the app only if the person who runs your
> server gave you an address and a key.

It is not medical advice. It never diagnoses, and no clinician has reviewed most of its pages.

## Install

You need Android 16 or newer.

**With [Obtainium](https://github.com/ImranR98/Obtainium)**, which also finds updates: tap
[Add to Obtainium](https://apps.obtainium.imranr.dev/redirect?r=obtainium://add/https://github.com/JevonThompsonx/apothecary-android-releases)
on the phone, or add this address as an app:

```text
https://github.com/JevonThompsonx/apothecary-android-releases
```

**Without Obtainium:**

1. Download the `.apk` from the
   [latest release](https://github.com/JevonThompsonx/apothecary-android-releases/releases/latest)
   on the phone.
2. Open it, and allow your browser or file app to install apps when Android asks.
3. To update, install a newer APK over the old one. Do not uninstall first, or you must connect again.

## Connect

1. Open the app and check the address. Replace it if your server has another one.
2. Paste your API key and tap **Connect**. The key opens all data on that server, so keep it private.
3. If the app shows a fingerprint, compare it with the one from the person who runs the server. If it
   is different, stop.

## Check the APK

Every release is package `com.jsquared.apothecary`, signed with the certificate that has this SHA-256
fingerprint:

```text
2829d739a0b69a8d1f9262a0461503b52fb52c0d70a2eb3f741eecd0b7475e4d
```

`apksigner verify --print-certs <file>.apk` shows it. `apksigner` is part of the Android SDK build tools.

## Let an agent install it

Connect the phone to a computer with USB debugging on, and paste this into a coding agent there:

```text
Install the zApothecary Android app on my connected phone.
Releases: https://github.com/JevonThompsonx/apothecary-android-releases

1. Check that `adb` and `apksigner` are available. Ask me before you install any tool.
2. Run `adb devices`. If there is not exactly one authorized device, stop and ask me.
3. Run `adb shell getprop ro.build.version.sdk`. It must be 36 or higher. If not, stop.
4. Download the .apk of the latest release into a new empty folder.
5. Run `apksigner verify --print-certs` on it. The signer's SHA-256 digest must be
   2829d739a0b69a8d1f9262a0461503b52fb52c0d70a2eb3f741eecd0b7475e4d
   If it is different, stop and do not install it.
6. Run `adb install -r <file>.apk`. If it fails, show me the error. Never uninstall the app or
   clear its data without asking me.
7. Confirm with `adb shell dumpsys package com.jsquared.apothecary | grep versionName`.
8. Do not ask for my API key. Tell me to open the app and enter the server address and key myself.
```
