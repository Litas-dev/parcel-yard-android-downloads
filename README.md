# Parcel Yard - Android Downloads

Public download and release-notes repository for **Parcel Yard**, the offline
conveyor-belt logic puzzle by **Bytes2 Ltd**. No ads, no accounts, no tracking.
The game interface is in Lithuanian.

- **Latest release:** https://github.com/Litas-dev/parcel-yard-android-downloads/releases/latest (v0.9.0)
- **v0.9.0 release page:** https://github.com/Litas-dev/parcel-yard-android-downloads/releases/tag/v0.9.0
- **Direct APK download (v0.9.0):** https://github.com/Litas-dev/parcel-yard-android-downloads/releases/download/v0.9.0/ParcelYard-v0.9.0-arm64.apk
- **Update manifest:** https://github.com/Litas-dev/parcel-yard-android-downloads/releases/download/v0.9.0/update-manifest.json
- **Checksums:** https://github.com/Litas-dev/parcel-yard-android-downloads/releases/download/v0.9.0/SHA256SUMS.txt
- **Release notes:** https://github.com/Litas-dev/parcel-yard-android-downloads/releases/download/v0.9.0/RELEASE_NOTES.md

## Current release file details (v0.9.0)

| Field | Value |
| --- | --- |
| File | `ParcelYard-v0.9.0-arm64.apk` |
| Size | 72,323,003 bytes (~68.97 MiB) |
| Version | `0.9.0` (versionCode 21) |
| Package | `com.parcelyard.game` |
| Architecture | ARM64 (`arm64-v8a`) |
| Android | Android 7.0+ (minSdk 24, targetSdk 36) |
| SHA-256 | `214ff1e5dbd63fdb92fd5e400a3cce0a27d8b0dd5c10763e1938cedeb261d7c3` |
| Signing certificate SHA-256 | `f1442f578edb845fd5876a0768e93df934cec55c35f6f59fc2dd0b34b8a16c17` |

The APK is signed with the same original release certificate as v0.8.0 and
earlier releases, so it installs as an in-place update. Package
`com.parcelyard.game`, versionName `0.9.0`, versionCode `21`, ARM64-only ABI,
minSdk 24 and targetSdk 36 were verified with `aapt2` and `apksigner`.

## Install

1. Download `ParcelYard-v0.9.0-arm64.apk` from the release page.
2. On Android, allow installation from the browser/file manager when prompted.
3. Install over v0.8.0 or earlier to keep saves, credits, cosmetics, Radio
   preferences, accessibility settings, Daily records, challenge records and
   any already installed music pack.

```text
adb install -r ParcelYard-v0.9.0-arm64.apk
```

## Built-in updater (v0.9.0)

The app checks `update-manifest.json` / GitHub releases. If a newer versionCode
exists, it downloads the APK, verifies size/SHA-256/package/signature and
launches Android PackageInstaller. The v0.9.0 manifest points at `v0.9.0` with
versionCode 21. In-app installs are fixed since v0.6.5, so v0.6.5 users and
newer can update in-app; v0.6.4 and older need one manual install.

When an update is available, the main menu shows an update card with an
**UPDATE V&lt;version&gt;** button. The button opens the update flow directly;
Settings is not required. Update text is in Lithuanian in v0.9.0.

## What is new in v0.9.0

- **Whole game in Lithuanian.** Menus, level select, gameplay HUD, tutorials,
  hints, completion cards, dialogs, Settings, Rewards, Radio, Daily Depot,
  Challenges, Mastery, Campaign Complete, ENTER CODE, Credits, overlays,
  toasts, share text, error messages and Android notification text.
- **Runtime translation layer.** New `L10n` autoload loads 1,312 Lithuanian
  strings from `src/data/l10n/*.json`. English source text stays in the
  scenes; missing keys fall back to English.
- **Text fits every screen.** Headers, captions, legends, reward meta rows,
  completion columns, board hints, notices, progress labels and long buttons
  wrap to more lines. Large-text headless layout probes passed for every
  window at 720x1280 logical pixels.
- **Shop, buying and ads code removed.** The monetization folder, autoload,
  shop overlay, ad/supporter overlays, debug overlays and their tests are
  gone. `BuildConfig` has only `github` and `play` modes. The 19 cosmetics
  stay and unlock with credits earned in the game; there is no real-money
  purchase and no advertising SDK.
- **Saves stay compatible.** Save format stays v7. Old v0.4.1 warehouse
  purchases still get their one-time credit refund on load.

## Tests and verification (v0.9.0)

- Level tool 120/120; core 4,028; UI 720 + 720 tall; UX 684; music 500;
  update 195; startup 216; performance 13/13; Daily 730-day check passed.
- Lithuanian string QA: 1,312 keys, 0 placeholder mismatches, 0 Cyrillic
  characters, 0 empty values.
- Large-text headless layout probes passed for every window.
- `apksigner verify` passed (same certificate); `aapt2` confirmed package,
  versionCode 21, versionName 0.9.0, minSdk 24, targetSdk 36 and ARM64.
- **Not verified:** Android device-only checks (rendering, fonts, touch, share
  sheet, clipboard, notifications, audio and frame rate). No phone, emulator or
  ADB was available. Layout was not viewed on a rendered screen.
- **Limitation:** the Lithuanian text was not proofread by a native speaker.

## Privacy and permissions

- No ads, accounts, analytics or tracking. Progress stays on the device.
- Sharing opens the system share sheet with plain text, or copies text to the
  clipboard. No data is sent by Parcel Yard itself.
- `INTERNET`: optional GitHub update checks/downloads and optional music pack.
- `VIBRATE`: haptic feedback.
- `REQUEST_INSTALL_PACKAGES`: hand a verified update to Android's installer.
- `FOREGROUND_SERVICE`, `FOREGROUND_SERVICE_MEDIA_PLAYBACK`: background Radio.
- `POST_NOTIFICATIONS`: Radio notification and optional daily reminder.
- `RECEIVE_BOOT_COMPLETED`: reschedule the optional daily reminder after
  reboot, only when enabled.
