# Parcel Yard - Android Downloads

Public download and release-notes repository for **Parcel Yard**, the offline
conveyor-belt logic puzzle by **Bytes2 Ltd**. No ads, no accounts, no tracking.

- **Latest release:** https://github.com/Litas-dev/parcel-yard-android-downloads/releases/latest (v0.7.0)
- **v0.7.0 release page:** https://github.com/Litas-dev/parcel-yard-android-downloads/releases/tag/v0.7.0
- **Direct APK download (v0.7.0):** https://github.com/Litas-dev/parcel-yard-android-downloads/releases/download/v0.7.0/ParcelYard-v0.7.0-arm64.apk
- **Update manifest:** https://github.com/Litas-dev/parcel-yard-android-downloads/releases/download/v0.7.0/update-manifest.json
- **Checksums:** https://github.com/Litas-dev/parcel-yard-android-downloads/releases/download/v0.7.0/SHA256SUMS.txt
- **Release notes:** https://github.com/Litas-dev/parcel-yard-android-downloads/releases/download/v0.7.0/RELEASE_NOTES.md

## Current release file details (v0.7.0)

| Field | Value |
| --- | --- |
| File | `ParcelYard-v0.7.0-arm64.apk` |
| Size | 72,176,495 bytes (~68.83 MiB) |
| Version | `0.7.0` (versionCode 17) |
| Package | `com.parcelyard.game` |
| Architecture | ARM64 (`arm64-v8a`) |
| Android | Android 7.0+ (minSdk 24, targetSdk 36) |
| SHA-256 | `2f56c522ff22bd5f8b778b59ffb7cf2a20eeacfd088af71f9dba3bdf999a3d45` |
| Signing certificate SHA-256 | `f1442f578edb845fd5876a0768e93df934cec55c35f6f59fc2dd0b34b8a16c17` |

The APK is signed with the same original release certificate as v0.6.5,
v0.6.4, v0.6.3, v0.6.2, v0.6.1, v0.6.0, v0.5.3, v0.5.2, v0.5.1 and earlier
releases, so it installs as an in-place update. Package `com.parcelyard.game`,
versionName `0.7.0`, versionCode `17`, ARM64-only ABI, minSdk 24 and targetSdk
36 were verified with `aapt2` and `apksigner` (v2 signature valid, zip integrity
clean).

## Install

1. Download `ParcelYard-v0.7.0-arm64.apk` from the release page.
2. On Android, allow installation from the browser/file manager when prompted.
3. Install over v0.6.5, v0.6.4 or earlier to keep saves, Radio preferences,
   accessibility settings, goal progress and any already installed music pack.

```text
adb install -r ParcelYard-v0.7.0-arm64.apk
```

## Built-in updater (v0.7.0)

The app checks `update-manifest.json` / GitHub releases. If a newer versionCode
exists, it downloads the APK, verifies size/SHA-256/package/signature and
launches Android PackageInstaller. The v0.7.0 manifest points at `v0.7.0` with
versionCode 17. In-app installs are fixed since v0.6.5, so v0.6.5 users can
update in-app; v0.6.4 and older need one manual install.

## What is new in v0.7.0

- **Hints and preview cost stars.** Pressing HINT or PREVIEW marks the run as
  assisted: maximum 2 stars, "ASSISTED" on the completion card, and a toast
  explains the cap. Clean Run and Perfect Delivery need an unassisted solve.
- **Accessibility pack.** Color-blind symbols (circle amber, triangle blue,
  square pink), Reduced motion (no confetti, background drift, board or splash
  motion, screen slide) and Larger text (1.15x).
- **Bonus goals on the same 120 maps.** No Undo, No Hints and On Target per
  map (1 credit when all three are done) plus Zone Perfect (10 credits for 3
  stars on all 12 maps in a zone). Level tiles show goal pips.
- **Optional Daily Depot reminder.** One local notification at 09:00 device
  time, off by default, no server or tracking. Reschedules after reboot or app
  update. Android 13+ asks for notification permission when enabled.
- Save format stays v7 (additive goal data). All 120 levels are unchanged.

## Tests and verification (v0.7.0)

- Level tool 120/120; core 3,657; UI 704 + 704 tall; UX 514; music 500;
  update 195; startup 216; performance 13/13 - all passed.
- `apksigner verify` passed (same certificate); `aapt2` confirmed package,
  versionCode 17, versionName 0.7.0, minSdk 24, targetSdk 36 and the new
  receiver and RECEIVE_BOOT_COMPLETED permission.
- **Not verified:** Android device-only checks (actual color-blind rendering,
  reduced motion on device, large text on device, notification delivery at
  09:00 and reschedule after reboot/update). No phone, emulator or ADB was
  available.

## Privacy and permissions

- No ads, accounts, analytics or tracking. Progress stays on the device.
- `INTERNET`: optional GitHub update checks/downloads and optional music pack.
- `VIBRATE`: haptic feedback.
- `REQUEST_INSTALL_PACKAGES`: hand a verified update to Android's installer.
- `FOREGROUND_SERVICE`, `FOREGROUND_SERVICE_MEDIA_PLAYBACK`: background Radio.
- `POST_NOTIFICATIONS`: Radio notification and optional daily reminder.
- `RECEIVE_BOOT_COMPLETED`: reschedule the optional daily reminder after
  reboot, only when enabled.
