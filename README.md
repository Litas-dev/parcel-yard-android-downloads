# Parcel Yard - Android downloads

Public download repository for **Parcel Yard**, an offline conveyor-belt logic puzzle game for Android.

This repository contains distribution material only: the release APK, checksums, update manifest and release notes. It does not contain game source code, signing keys or credentials.

## Download

- **Latest release:** https://github.com/Litas-dev/parcel-yard-android-downloads/releases/latest
- **v0.2.0 release page:** https://github.com/Litas-dev/parcel-yard-android-downloads/releases/tag/v0.2.0
- **Direct APK download (v0.2.0):** https://github.com/Litas-dev/parcel-yard-android-downloads/releases/download/v0.2.0/ParcelYard-v0.2.0-arm64.apk
- **Update manifest:** https://github.com/Litas-dev/parcel-yard-android-downloads/releases/download/v0.2.0/update-manifest.json
- **Checksums:** https://github.com/Litas-dev/parcel-yard-android-downloads/releases/download/v0.2.0/SHA256SUMS.txt
- **Older release:** https://github.com/Litas-dev/parcel-yard-android-downloads/releases/tag/v0.1.0

## Current file details (v0.2.0)

| Item | Value |
| --- | --- |
| File | `ParcelYard-v0.2.0-arm64.apk` |
| Size | 69,411,436 bytes (about 69.4 MB) |
| Package | `com.parcelyard.game` |
| Version | `0.2.0` (versionCode 2) |
| SHA-256 | `2b532271968b75191a913b7f0b76be8186df9ba7e6e486a17d81adb6fce01a0a` |
| Compatibility | Android 7.0+ (API 24+), ARM64 (`arm64-v8a`), portrait |
| Permissions | `INTERNET`, `VIBRATE`, `REQUEST_INSTALL_PACKAGES` |
| Signing | Original Parcel Yard release key (APK Signature Scheme v2) |

The checksum is also available in [`SHA256SUMS.txt`](SHA256SUMS.txt):

```text
2b532271968b75191a913b7f0b76be8186df9ba7e6e486a17d81adb6fce01a0a  ParcelYard-v0.2.0-arm64.apk
```

## Install on an Android phone

1. Download `ParcelYard-v0.2.0-arm64.apk` from the release page.
2. Open the downloaded file on the phone. If Android asks, allow installing apps from this source for your browser or file manager.
3. Tap **Install**, then open **Parcel Yard**. Updating over v0.1.0 keeps your progress.

With ADB:

```sh
adb install -r ParcelYard-v0.2.0-arm64.apk
```

## Built-in updater

Parcel Yard v0.2.0 and newer check the latest public release in this repository through the unauthenticated GitHub Releases API. The app reads `update-manifest.json` and `SHA256SUMS.txt`, cross-checks the APK SHA-256 and the GitHub asset digest, verifies the package name and version code, and hands the verified APK to Android's own installer using a FileProvider URI. Android still asks the user to confirm every install; nothing is installed silently. No API token or third-party service is used.

## About the game

Parcel Yard is a complete offline logic puzzle game built with Godot 4 and GDScript.

- 48 levels across 6 chapters: Starter Depot (1-8), The Busy Warehouse (9-16), Night Shift (17-24), Sort and Send (25-32), Switchyard (33-40) and Double Dispatch (41-48).
- Coloured parcels and chutes, automatic sorters, switch gates, one-way lanes and multi-parcel collision puzzles.
- Daily Depot: one deterministic offline solvable puzzle per day with completion, stars and personal best.
- Achievements and unlockable conveyor styles, parcel skins, warehouse themes and destination effects earned only through play.
- Preview the next few moves, hints, undo, reset, clear failure explanations and smooth animations.
- Three-star scoring based on the rotation target.
- Saves from v0.1.0 migrate automatically with levels, stars, best tap counts, unlocked chapters, sound and haptic settings preserved.
- No ads, no accounts, no analytics, no tracking and no third-party services. Internet access is used only for official GitHub update checks and downloads.

## Privacy

Parcel Yard stores progress and settings only in the app's local storage on the device. The Android build requests `INTERNET` (GitHub update checks and APK download only), `VIBRATE` (haptic feedback) and `REQUEST_INSTALL_PACKAGES` (opening Android's package installer for user-confirmed updates). There are no advertising, analytics or tracking SDKs.

## Verification

The v0.2.0 release APK passed these checks before publication:

- `apksigner verify`: valid APK Signature Scheme v2 signature from the original Parcel Yard release certificate (`F1:44:2F:57:...:6C:17`, matching v0.1.0).
- Package metadata checked with `aapt2`: `com.parcelyard.game`, versionName `0.2.0`, versionCode `2`, label `Parcel Yard`, `arm64-v8a` native code only.
- ZIP archive integrity checked with `unzip -t`.
- SHA-256 computed from the published APK and cross-checked against `SHA256SUMS.txt`, `update-manifest.json` and GitHub's asset digest.
