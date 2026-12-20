# Parcel Yard - Android Downloads

Public download and release-notes repository for **Parcel Yard**, the offline
conveyor-belt logic puzzle by **Bytes2 Ltd**. No ads, no accounts, no tracking.

- **Latest release:** https://github.com/Litas-dev/parcel-yard-android-downloads/releases/latest (v0.7.1)
- **v0.7.1 release page:** https://github.com/Litas-dev/parcel-yard-android-downloads/releases/tag/v0.7.1
- **Direct APK download (v0.7.1):** https://github.com/Litas-dev/parcel-yard-android-downloads/releases/download/v0.7.1/ParcelYard-v0.7.1-arm64.apk
- **Update manifest:** https://github.com/Litas-dev/parcel-yard-android-downloads/releases/download/v0.7.1/update-manifest.json
- **Checksums:** https://github.com/Litas-dev/parcel-yard-android-downloads/releases/download/v0.7.1/SHA256SUMS.txt
- **Release notes:** https://github.com/Litas-dev/parcel-yard-android-downloads/releases/download/v0.7.1/RELEASE_NOTES.md

## Current release file details (v0.7.1)

| Field | Value |
| --- | --- |
| File | `ParcelYard-v0.7.1-arm64.apk` |
| Size | 72,180,231 bytes (~68.84 MiB) |
| Version | `0.7.1` (versionCode 18) |
| Package | `com.parcelyard.game` |
| Architecture | ARM64 (`arm64-v8a`) |
| Android | Android 7.0+ (minSdk 24, targetSdk 36) |
| SHA-256 | `59efd2c91e92ca2a6dacab068019559754d97d48d76bd0dcefc34cad32316799` |
| Signing certificate SHA-256 | `f1442f578edb845fd5876a0768e93df934cec55c35f6f59fc2dd0b34b8a16c17` |

The APK is signed with the same original release certificate as v0.7.0,
v0.6.5, v0.6.4, v0.6.3, v0.6.2, v0.6.1, v0.6.0, v0.5.3, v0.5.2, v0.5.1 and
earlier releases, so it installs as an in-place update. Package
`com.parcelyard.game`, versionName `0.7.1`, versionCode `18`, ARM64-only ABI,
minSdk 24 and targetSdk 36 were verified with `aapt2` and `apksigner`.

## Install

1. Download `ParcelYard-v0.7.1-arm64.apk` from the release page.
2. On Android, allow installation from the browser/file manager when prompted.
3. Install over v0.7.0 or earlier to keep saves, Radio preferences, accessibility
   settings, goal progress and any already installed music pack.

```text
adb install -r ParcelYard-v0.7.1-arm64.apk
```

## Built-in updater (v0.7.1)

The app checks `update-manifest.json` / GitHub releases. If a newer versionCode
exists, it downloads the APK, verifies size/SHA-256/package/signature and
launches Android PackageInstaller. The v0.7.1 manifest points at `v0.7.1` with
versionCode 18. In-app installs are fixed since v0.6.5, so v0.6.5 users and
newer can update in-app; v0.6.4 and older need one manual install.

When an update is available, v0.7.1 shows an **UPDATE AVAILABLE** card on the
main menu with an **UPDATE V&lt;version&gt;** button. The button opens the
update flow directly; Settings is no longer required.

## What is new in v0.7.1

- **Music pack prompt.** When the optional Radio music pack is not installed,
  the main menu shows a **RADIO MUSIC PACK** card: 60 lofi tracks, about
  140 MB, use Wi-Fi, optional download. **GET MUSIC** opens Radio on its LIBRARY
  tab. The card hides during an active download and after install.
- **Wi-Fi advice in Radio.** The Radio LIBRARY screen also recommends Wi-Fi and
  shows the pack size under the download button.
- **Update card on launch/menu.** When an update is available, the main menu
  shows an **UPDATE AVAILABLE** card with the new version and size. Its
  **UPDATE V&lt;version&gt;** button opens the existing full-screen update flow
  directly over the menu.
- **Scrollable main menu.** The menu now uses the shared drag-scroll container
  so cards and buttons remain reachable on smaller screens.
- All 120 levels, saves (v7), economy, Radio playback, accessibility, daily
  reminder and updater security checks are unchanged.

## Tests and verification (v0.7.1)

- Level tool 120/120; core 3,657; UI 710 + 710 tall; UX 520; music 500;
  update 195; startup 216; performance 13/13 - all passed.
- `apksigner verify` passed (same certificate); `aapt2` confirmed package,
  versionCode 18, versionName 0.7.1, minSdk 24, targetSdk 36 and ARM64.
- **Not verified:** Android device-only checks (rendering and touch of the new
  cards, menu scrolling, update overlay, music download, audio and frame rate).
  No phone, emulator or ADB was available.
- **Limitation:** the Wi-Fi advice is text only. The app does not detect Wi-Fi
  versus mobile data and does not block a download over mobile data.

## Privacy and permissions

- No ads, accounts, analytics or tracking. Progress stays on the device.
- `INTERNET`: optional GitHub update checks/downloads and optional music pack.
- `VIBRATE`: haptic feedback.
- `REQUEST_INSTALL_PACKAGES`: hand a verified update to Android's installer.
- `FOREGROUND_SERVICE`, `FOREGROUND_SERVICE_MEDIA_PLAYBACK`: background Radio.
- `POST_NOTIFICATIONS`: Radio notification and optional daily reminder.
- `RECEIVE_BOOT_COMPLETED`: reschedule the optional daily reminder after
  reboot, only when enabled.
