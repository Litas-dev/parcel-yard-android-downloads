# Parcel Yard v0.1.0

First public Android release of **Parcel Yard**, an offline conveyor-belt logic puzzle game.

## What's in this release

- 24 original levels in 3 chapters: Starter Depot (1-8), The Busy Warehouse (9-16) and Night Shift (17-24).
- Core rules: clockwise belt rotation, locked belts, crates, floor gaps, wrong chutes, loop detection and a move limit.
- Smooth animated parcel movement with rotating belts.
- Three-star scoring: at or under the rotation target (3 stars), up to 2 extra rotations (2 stars), any delivery (1 star).
- Undo, reset, hint, rotation counter and objective on every level.
- Saved local progress: completed levels, best stars, best rotation count and unlocked chapters.
- Settings for sound effects and haptic feedback, with a confirmation dialog before resetting progress.
- Original vector graphics, original generated sound effects, local offline saving.
- No ads, no accounts, no analytics, no tracking and no internet permission.

## Download

**File:** `ParcelYard-v0.1.0-arm64.apk`
**Size:** 26,554,940 bytes (about 26.6 MB)

**SHA-256:**
`7e5327c8c75df6cf72bdbdcf0542961d643d3bedfea6bc70721448897870d981`

The APK is attached to this release. The same checksum is in the repository's `SHA256SUMS.txt`.

## Compatibility

- Android 7.0 (API 24) or newer.
- ARM64 devices (`arm64-v8a`). This APK does not include 32-bit or x86 native code.
- Portrait orientation.
- Package name: `com.parcelyard.game`
- Version: `0.1.0` (versionCode 1)
- Permissions: `android.permission.VIBRATE` only.
- Works fully offline.

## Install

1. Download `ParcelYard-v0.1.0-arm64.apk`.
2. Open it on the Android phone and allow installation from this source if prompted.
3. Install and open **Parcel Yard**.

Or with ADB:

```sh
adb install -r ParcelYard-v0.1.0-arm64.apk
```

## Signing

This is a standalone release APK signed with the Parcel Yard release key using APK Signature Scheme v2 and v3. It is suitable for direct side-loading. It is not a Google Play production listing.

## Notes

- Sound effects and haptics can be switched off in Settings.
- Progress and settings are saved on the device only. Uninstalling the app removes them.
- Resetting progress inside Settings erases completed levels, stars and best tap counts, and keeps the sound and haptic settings.
