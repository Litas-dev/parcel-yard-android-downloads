# Parcel Yard - Android Downloads

Public download and release-notes repository for **Parcel Yard**, the offline
conveyor-belt logic puzzle by **Bytes2 Ltd**. No ads, no accounts, no tracking.

- **Latest release:** https://github.com/Litas-dev/parcel-yard-android-downloads/releases/latest (v0.5.3)
- **v0.5.3 release page:** https://github.com/Litas-dev/parcel-yard-android-downloads/releases/tag/v0.5.3
- **Direct APK download (v0.5.3):** https://github.com/Litas-dev/parcel-yard-android-downloads/releases/download/v0.5.3/ParcelYard-v0.5.3-arm64.apk
- **Update manifest:** https://github.com/Litas-dev/parcel-yard-android-downloads/releases/download/v0.5.3/update-manifest.json
- **Checksums:** https://github.com/Litas-dev/parcel-yard-android-downloads/releases/download/v0.5.3/SHA256SUMS.txt
- **Release notes:** https://github.com/Litas-dev/parcel-yard-android-downloads/releases/download/v0.5.3/RELEASE_NOTES.md

## Current release file details (v0.5.3)

| Field | Value |
| --- | --- |
| File | `ParcelYard-v0.5.3-arm64.apk` |
| Size | 72,142,962 bytes (~68.80 MiB) |
| Version | `0.5.3` (versionCode 10) |
| Package | `com.parcelyard.game` |
| Architecture | ARM64 (`arm64-v8a`) |
| Android | Android 7.0+ (minSdk 24, targetSdk 36) |
| SHA-256 | `08b448d5ca581fc8e56d98d1ee563e3d42197775eae68837828bf6c1cd63a975` |
| Signing certificate SHA-256 | `f1442f578edb845fd5876a0768e93df934cec55c35f6f59fc2dd0b34b8a16c17` |

The APK is signed with the same original release certificate as v0.5.2, v0.5.1
and earlier releases, so it installs as an in-place update. Package
`com.parcelyard.game`, versionName `0.5.3`, versionCode `10`, ARM64-only ABI,
minSdk 24 and targetSdk 36 were verified with `aapt2` and `apksigner` (v2
signature valid, zip integrity clean).

## Install

1. Download `ParcelYard-v0.5.3-arm64.apk` from the release page.
2. On Android, allow installation from the browser/file manager when prompted.
3. Install over v0.5.2 or v0.5.1 to keep saves and Radio preferences.

```text
adb install -r ParcelYard-v0.5.3-arm64.apk
```

## Built-in updater (v0.5.3)

The app checks `update-manifest.json` / GitHub releases. If a newer versionCode
exists, it downloads the APK, verifies size/SHA-256/package/signature and
launches Android PackageInstaller. The v0.5.3 manifest points at `v0.5.3` with
versionCode 10. Update installation was covered by the automated suite, but was
not exercised on a physical Android device for v0.5.3.

## What is new in v0.5.3

- New release with all v0.5.2 fixes included (full mobile UX/UI redesign, tall
  Rift map board and large-map delivery lag fix).

- Complete mobile UX and UI redesign across every screen: large readable text
  (minimum 16 sp), large touch controls (at least 48 dp, main buttons 56-64 dp),
  simpler wording and clearer hierarchy.
- New main menu (CONTINUE when progress exists, CAMPAIGN, DAILY DEPOT, EXTRAS,
  settings icon), new Extras screen, dedicated Daily Depot hub and one central
  Credits & Licences screen.
- Campaign zone list + level grid, fixed gameplay HUD for small and 40x24 Rift
  maps (large-map board fills all free height; tall phones show about 11 rows
  and panning up/down reveals more), simplified pause and large completion card,
  rewritten Skins and
  Achievements, Radio, Settings, tutorial/popup, update and download overlays.
- Large-map delivery lag fixed: RUN DELIVERY on levels 109-120 uses one chained
  tween with linear fast steps, cached board drawing with level of detail, 30 fps
  idle redraw, fewer Rift backdrop draw calls, a cheaper Rift shader and
  throttled step sounds.
- All 120 levels, 10 zones, Rift camera/portals, stars, credits/economy,
  cosmetics, achievements, Daily Depot/streaks, Radio/music/licences, settings,
  haptics, tutorials, Bytes2 Ltd branding, v0.5.1 startup opening/music,
  updater/PackageInstaller and save data (format v7) preserved. No new save
  migration or refunds.

## Verification summary (v0.5.3)

- Python level tool: 120/120; core 3,568; UI 601 (720x1280) + 601 (720x1599);
  UX 476; Music 373; Update 194; Startup 216 - all passed.
- Performance: 14/14 checks pass; headless Rift frame average measured 7.7 ms
  against the 25 ms threshold on this shared VM.
- Visual review in exported web builds at 360x800, 390x844, 412x915, 720x1280
  and 720x1599 (from the v0.5.2 redesign; the v0.5.3 code changes are board
  drawing and animation performance only).
- **Not verified on Android hardware:** no device, emulator or ADB was
  available. Device-only visual, touch, performance, audio, installer and
  install-over-v0.5.1 checks are listed in `RELEASE_NOTES.md`.

## Documents

- [`RELEASE_NOTES.md`](RELEASE_NOTES.md) - full v0.5.3 changes, test results and
  device-test checklist.
- [`update-manifest.json`](update-manifest.json) - machine-readable latest
  release metadata for the built-in updater.
- [`SHA256SUMS.txt`](SHA256SUMS.txt) - APK checksum.
- [`STORE_METADATA.md`](STORE_METADATA.md) - store listing draft.

Private source and signing keys are kept separate from this public distribution
repository.
