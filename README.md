# Parcel Yard - Android downloads

Public download repository for **Parcel Yard**, an offline conveyor-belt logic puzzle game for Android.

This repository contains distribution material only: checksums, release notes and links. It does not contain game source code, signing keys or credentials.

## Download

- **Release page:** https://github.com/Litas-dev/parcel-yard-android-downloads/releases/tag/v0.1.0
- **Direct APK download:** https://github.com/Litas-dev/parcel-yard-android-downloads/releases/download/v0.1.0/ParcelYard-v0.1.0-arm64.apk

## File details

| Item | Value |
| --- | --- |
| File | `ParcelYard-v0.1.0-arm64.apk` |
| Size | 26,554,940 bytes (about 26.6 MB) |
| Package | `com.parcelyard.game` |
| Version | `0.1.0` (versionCode 1) |
| SHA-256 | `7e5327c8c75df6cf72bdbdcf0542961d643d3bedfea6bc70721448897870d981` |
| Compatibility | Android 7.0+ (API 24+), ARM64 (`arm64-v8a`), portrait |
| Permissions | `VIBRATE` only (haptic feedback) |
| Signing | Release APK signed with the Parcel Yard release key (APK Signature Scheme v2 and v3) |

The checksum is also available in `SHA256SUMS.txt`.

## Install on an Android phone

1. Download `ParcelYard-v0.1.0-arm64.apk` from the release page.
2. Open the downloaded file on the phone. If Android asks, allow installing apps from this source for your browser or file manager.
3. Tap **Install**, then open **Parcel Yard**.

With ADB you can also run:

```sh
adb install -r ParcelYard-v0.1.0-arm64.apk
```

The APK is signed for direct side-loading. It is a standalone release build and is not published on Google Play.

## About the game

Parcel Yard is a complete offline logic puzzle game built with Godot 4 and GDScript.

- 24 original levels across 3 chapters: Starter Depot (1-8), The Busy Warehouse (9-16) and Night Shift (17-24).
- Tap conveyor belts to rotate them clockwise, then press RUN to deliver the parcel to the green chute.
- Locked belts, crates, floor gaps and red chutes add challenge in later chapters.
- Three-star scoring: 3 stars at or under the rotation target, 2 stars with up to 2 extra rotations, 1 star for any delivery.
- Hint, undo, reset and replay; best stars and best rotation counts are saved locally.
- Settings for sound effects and haptic feedback, plus a guarded reset-progress option.
- Original vector artwork drawn in Godot, original generated sound effects, local offline saving.
- No ads, no accounts, no analytics, no tracking, no internet permission and no network access at runtime.

See `RELEASE_NOTES.md` for the v0.1.0 release details.
