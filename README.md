# Pack & Go — Releases

[![Latest release](https://img.shields.io/github/v/release/andreyobrezkov/packandgo-releases?include_prereleases&label=latest%20APK)](https://github.com/andreyobrezkov/packandgo-releases/releases/tag/latest)

Public download channel for **Pack & Go**, an offline packing-list app for Android.
The source code lives in a private repository — this repo only hosts the built
APKs, published automatically by CI on every update.

## User guide

📖 **[Read the user guide](https://andreyobrezkov.github.io/packandgo-releases/userguide/)** — a screen-by-screen tour of the app.

## Content editor

🧳 **[Open the content editor](https://andreyobrezkov.github.io/packandgo-releases/editor/)** — build and export shareable content packs (templates, categories, bags) right in the browser, then import the JSON into the app. Runs fully client-side; nothing is uploaded.

## Download

**➡️ [Download the latest APK](https://github.com/andreyobrezkov/packandgo-releases/releases/download/latest/packandgo.apk)**

Or browse the [`latest` release](https://github.com/andreyobrezkov/packandgo-releases/releases/tag/latest) for the version number and release notes.

- Build: **arm64-v8a** (64-bit ARM) — covers essentially every modern physical Android phone.
- Not distributed through Google Play, so you install it by sideloading.
- Won't run on 32-bit-only devices or most emulators.

## Install (sideload)

1. Download `packandgo.apk` (link above) on your phone.
2. Open it. Android will ask to allow installs from this source — enable
   **"Install unknown apps"** for your browser / file manager when prompted.
3. Tap **Install**, then open the app.

Updating later works the same way: download the newest APK and install over the
existing app (the signing key is stable, so your data is kept).

From a computer with `adb`:

```
adb install -r packandgo.apk
```

## Checking for updates

The app has a **Check for updates** button on its main screen that reads this
repo's `latest` release and tells you whether a newer version is available.

## Versioning

`latest` is a rolling tag that is replaced on each release; the actual version
(e.g. `v1.0.9`) is shown in the release name and inside the app.

## About the app

Pack & Go helps you build and reuse packing lists for trips — fully offline,
with reusable templates, categories, per-item "packed in" bags, an RU/EN
interface, and light/dark themes.
