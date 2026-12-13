# ChannelReel for Fire TV

Public download of the Android/Fire TV test APK. This repository contains only the installable APK and its checksum; it does not contain an IPTV subscription, account credentials, or channel content.

## Current build

- Version: **2.2.99** (version code 2099)
- File: [channelreel-fire-tv-2.2.99.apk](channelreel-fire-tv-2.2.99.apk)
- Package: `tv.ember.app`
- Minimum Android API: 25 (Fire OS 6)
- SHA-256: `ea6cb7418aaef0d384a810a43c612e36ff4ac314aefdf81f454d4e9a0a9f52d4`

The provider address is fixed to `http://channelreeltv.xyz`. Enter your own username and password in Account; neither credential is built into this public APK. This provider uses unencrypted HTTP.

The existing Downloader code **9616773** still points to [channelreel-fire-tv-2.2.25.apk](channelreel-fire-tv-2.2.25.apk). That filename is retained as a stable compatibility download path and always serves the current APK. Use the 2.2.99 link above for a versioned download.

Download the APK and install it using your device's normal sideloading flow. It updates an existing ChannelReel installation signed with the same test key. You must supply your own provider account in the app.

## In-app updates

Builds from 2.2.33 on check [`latest.json`](latest.json) in this repo on launch (and from **Check for updates** in Account) and offer to install a newer APK. Publishing is automatic: every push to the `linked-login-sync` branch of the source repo that touches the app builds, tests and publishes the APK here under its versioned name and the `2.2.25` path, and rewrites `latest.json` (version, URL, SHA-256, size, notes). Do not add APKs or edit `latest.json` by hand; `publish.sh` is the old manual route.

Note: the files named 2.2.41–2.2.48 are stamped 2.2.1–2.2.8 inside (a numbering fault fixed in 2.2.49), so a TV on one of those keeps offering an update until it installs 2.2.49 or later.

This is a test build, distributed outside the Amazon Appstore. Check the file checksum before installing. The APK was built from commit `9cf4b30` on `linked-login-sync` with the existing ChannelReel test key. Live playback now checks for a sustained black picture and tries an available backup for the same channel or game. Choose a sport and competition to browse games. Under Account, open Playback to choose a startup screen or hide scores. Hold Select on a prepared live game to open Multiview. The guide opens on Live 4K UHD when available, otherwise on regular live channels. Continuous shows have their own 24/7 UHD category. Press Left to switch categories. The guide generates 24/7 listings locally. International sports feeds remain available for soccer matching. Channel resolution depends on the provider and stream.
