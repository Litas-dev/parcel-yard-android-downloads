# Parcel Yard - Android Downloads

Public download and release-notes repository for **Parcel Yard**, the offline
conveyor-belt logic puzzle by **Bytes2 Ltd**. No ads, no accounts, no tracking.

- **Latest release:** https://github.com/Litas-dev/parcel-yard-android-downloads/releases/latest (v0.8.0)
- **v0.8.0 release page:** https://github.com/Litas-dev/parcel-yard-android-downloads/releases/tag/v0.8.0
- **Direct APK download (v0.8.0):** https://github.com/Litas-dev/parcel-yard-android-downloads/releases/download/v0.8.0/ParcelYard-v0.8.0-arm64.apk
- **Update manifest:** https://github.com/Litas-dev/parcel-yard-android-downloads/releases/download/v0.8.0/update-manifest.json
- **Checksums:** https://github.com/Litas-dev/parcel-yard-android-downloads/releases/download/v0.8.0/SHA256SUMS.txt
- **Release notes:** https://github.com/Litas-dev/parcel-yard-android-downloads/releases/download/v0.8.0/RELEASE_NOTES.md

## Current release file details (v0.8.0)

| Field | Value |
| --- | --- |
| File | `ParcelYard-v0.8.0-arm64.apk` |
| Size | 72,270,470 bytes (~68.92 MiB) |
| Version | `0.8.0` (versionCode 20) |
| Package | `com.parcelyard.game` |
| Architecture | ARM64 (`arm64-v8a`) |
| Android | Android 7.0+ (minSdk 24, targetSdk 36) |
| SHA-256 | `e9f6252b53a85c1be67f99e4b02df50d5eaf6107e72cd98fbf69e834723db05b` |
| Signing certificate SHA-256 | `f1442f578edb845fd5876a0768e93df934cec55c35f6f59fc2dd0b34b8a16c17` |

The APK is signed with the same original release certificate as v0.7.1 and
earlier releases, so it installs as an in-place update. Package
`com.parcelyard.game`, versionName `0.8.0`, versionCode `20`, ARM64-only ABI,
minSdk 24 and targetSdk 36 were verified with `aapt2` and `apksigner`.

## Install

1. Download `ParcelYard-v0.8.0-arm64.apk` from the release page.
2. On Android, allow installation from the browser/file manager when prompted.
3. Install over v0.7.1 or earlier to keep saves, credits, cosmetics, Radio
   preferences, accessibility settings, Daily records, challenge records and
   any already installed music pack.

```text
adb install -r ParcelYard-v0.8.0-arm64.apk
```

## Built-in updater (v0.8.0)

The app checks `update-manifest.json` / GitHub releases. If a newer versionCode
exists, it downloads the APK, verifies size/SHA-256/package/signature and
launches Android PackageInstaller. The v0.8.0 manifest points at `v0.8.0` with
versionCode 20. In-app installs are fixed since v0.6.5, so v0.6.5 users and
newer can update in-app; v0.6.4 and older need one manual install.

When an update is available, v0.8.0 shows an **UPDATE AVAILABLE** card on the
main menu with an **UPDATE V&lt;version&gt;** button. The button opens the
update flow directly; Settings is not required.

## What is new in v0.8.0

- **Daily Depot 2.0.** A deterministic v2 generator uses 86 campaign maps
  (levels 25-112) with gates, sorters, portals and multi-parcel routing, plus
  occurrence-based belt variation. Each Daily stores a generator version,
  fingerprint and three medals: Delivered, Clean Delivery and Sharp Run.
  Milestone stamps appear at 1, 5, 10, 25, 50 and 100 completions. Old v1
  Daily records remain playable. A 730-day check produced 730 unique puzzles
  with 0 repeats and 0 fallbacks.
- **Daily reminders.** Native Android reminders are off by default. They
  de-duplicate alarms, reschedule after reboot or update, skip completed days
  and open Daily Depot from the notification.
- **Campaign quality.** All 120 objectives are unique and describe the real
  puzzle. New tutorials cover locked belts, red chutes, two-sorter routes and
  combined rules.
- **Completion and codes.** Completion cards show stamps, stars, taps, moves,
  best and a puzzle code. New ENTER CODE screen accepts safe
  `PY1-<L|C|D|M>-...-<checksum>` codes for levels, challenges, dated Daily
  puzzles and Mastery remixes. Bad, oversized or future codes fail safely.
- **Stamps and rewards.** New stamp cosmetics: Amber Stamp (free), Airmail
  Stamp (360) and Night Stamp (390). The shop now has 19 cosmetics across
  five categories, for a total shop cost of 2,910 credits.
- **Campaign Complete and Mastery.** Clearing level 120 opens a Campaign
  Complete hub with REVIEW LEVELS, MASTERY, DAILY DEPOT and ENTER CODE.
  CONTINUE no longer returns to level 1. Eight solver-validated Mastery remixes
  unlock after all 120 levels; Perfect Run blocks undo, reset, hint and preview,
  and first clear pays 25 credits once.
- **Visual polish.** Ten procedural chapter illustrations in the zone list and
  hero card, a restrained zone-unlock card shown once per zone, travelling belt
  direction chevrons, a zone-cleared stamp and Daily medal pills on the
  completion card. New effects respect reduced motion.
- **Save data.** Still save format v7 with additive, sanitised fields only:
  daily extras, `challenges.records`, `mastery.records`, `zone_intros_seen`.
  Existing progress, credits, cosmetics and achievements are preserved.

## Tests and verification (v0.8.0)

- Level tool 120/120; core 4,027; UI 720 + 720 tall; UX 684; music 500;
  update 195; startup 216; performance 13/13 - all passed.
- Daily 730-day verification passed: 730 unique fingerprints, 84 of 86 maps
  used, 0 repeats, 0 fallbacks, average 49.3 ms per puzzle.
- `apksigner verify` passed (same certificate); `aapt2` confirmed package,
  versionCode 20, versionName 0.8.0, minSdk 24, targetSdk 36 and ARM64.
- **Not verified:** Android device-only checks (share sheet, clipboard,
  notification permission and deep link, rendering and touch of new screens,
  audio and frame rate). No phone, emulator or ADB was available.
- **Limitation:** sharing sends plain text only; available share targets depend
  on the apps installed on the device. Daily generation timing was measured on
  desktop only.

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
