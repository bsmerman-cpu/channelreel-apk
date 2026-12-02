# ChannelReel for Fire TV

Public download of the Android/Fire TV test APK. This repository contains only the installable APK and its checksum; it does not contain an IPTV subscription, account credentials, or channel content.

## Current build

- Version: **2.2.84** (version code 2084)
- File: [channelreel-fire-tv-2.2.84.apk](channelreel-fire-tv-2.2.84.apk)
- Package: `tv.ember.app`
- Minimum Android API: 25 (Fire OS 6)
- SHA-256: `b1b67146425de54f7f95eea9a048ee23a31129166b5e59e7a51fb8ecddc8550e`

The provider address is fixed to `http://channelreeltv.xyz`. Enter your own username and password in Account; neither credential is built into this public APK. This provider uses unencrypted HTTP.

The existing Downloader code **9616773** still points to [channelreel-fire-tv-2.2.25.apk](channelreel-fire-tv-2.2.25.apk). That filename is retained as a stable compatibility download path and always serves the current APK. Use the 2.2.84 link above for a versioned download.

Download the APK and install it using your device's normal sideloading flow. It updates an existing ChannelReel installation signed with the same test key. You must supply your own provider account in the app.

## In-app updates

Builds from 2.2.33 on check [`latest.json`](latest.json) in this repo on launch (and from **Check for updates** in Account) and offer to install a newer APK. Publishing is automatic: every push to the `linked-login-sync` branch of the source repo that touches the app builds, tests and publishes the APK here under its versioned name and the `2.2.25` path, and rewrites `latest.json` (version, URL, SHA-256, size, notes). Do not add APKs or edit `latest.json` by hand; `publish.sh` is the old manual route.

Note: the files named 2.2.41–2.2.48 are stamped 2.2.1–2.2.8 inside (a numbering fault fixed in 2.2.49), so a TV on one of those keeps offering an update until it installs 2.2.49 or later.

This is a test build, distributed outside the Amazon Appstore. Check the file checksum before installing. The APK was built from commit `58b6c5c` on the `linked-login-sync` branch, signed with the committed ChannelReel debug key. This build includes cinematic browsing, clean categories and channel artwork, quality-ranked feeds, one-click confirmed sports playback, first-click fullscreen guide playback, and startup and responsiveness fixes for older Firesticks. GitHub's Android build, tests and lint passed. Correct live-game feed playback still needs provider/device verification. This update adds a PIN-free profile picker, a playful Kids interface and same-login cloud sync for separate profile libraries. Sports lookup uses a prepared index with a 4.5-second confirmation deadline; first video timing still depends on the provider. The sync service is deployed and production restore/isolation checks passed; physical Firestick and two-device app testing remain deferred.
