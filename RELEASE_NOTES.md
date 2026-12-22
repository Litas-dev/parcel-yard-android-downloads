# Parcel Yard v0.9.0 - Release Notes

**Status:** signed release (versionCode 21, versionName 0.9.0). This release
translates the whole game into Lithuanian and removes the shop, buying and ads
code. All automated suites pass. Android device-only checks remain **Not
verified** because no Android device, emulator or ADB was available.

## What changed in v0.9.0

### Lithuanian language

- The whole game now uses Lithuanian: main menu, level select, gameplay HUD,
  tutorials, hints, completion cards, failure and pause dialogs, Settings,
  Rewards (skins and achievements), Radio, Daily Depot, Challenges, Mastery,
  Campaign Complete, ENTER CODE, Credits, overlays and toasts.
- Dynamic text is localized too: level goals, tooltips, share text, challenge
  and update error messages, download progress, and the Android notification
  and reminder text.
- 1,312 Lithuanian strings are loaded at runtime through a new `L10n` autoload
  (`src/data/l10n/*.json`). Missing keys fall back to the English source text.
- The translation is natural Lithuanian with a little dry humor. Plurals use
  clean patterns, and the text was checked for placeholder mismatches (0) and
  leftover Cyrillic characters (0).
- "Parcel Yard" and "Bytes2 Ltd" stay as brand names.

### Text fits every screen

- Screen headers, level-select captions, legend, reward card meta rows and
  completion summary columns can wrap to more lines.
- Buttons get smaller text padding when a label is long.
- Radio pack labels, installed button, board hints, notice and progress labels
  wrap instead of clipping.
- Large-text headless layout probes covered the main menu, level select,
  Rewards, Settings, Extras, Credits, Challenges, ENTER CODE, Mastery,
  gameplay, Campaign Complete, Daily Depot, tutorial, completion panels, zone
  unlock, pause, confirm, info, failure, Radio tabs, update and download
  overlays at 720x1280 logical pixels. All passed.

### Shop, buying and ads code removed

- Removed the monetization folder, monetization autoload, shop overlay, ad and
  supporter overlays, debug overlays and their tests.
- `BuildConfig` now has only two build modes: `github` and `play`.
- The game still has 19 cosmetics. Players unlock them with credits earned in
  the game; there is no real-money purchase, no shop and no advertising SDK.
- Old saves from v0.4.1 and earlier still get their one-time warehouse credit
  refund on load. Save format stays v7 and existing progress is kept.

### Unchanged

- All 120 campaign levels, Daily Depot 2.0, 12 Challenges, 8 Mastery remixes,
  puzzle rules, rewards, save format v7 and Android permissions.
- Package `com.parcelyard.game` and the signing certificate stay the same, so
  v0.9.0 installs as an in-place update over v0.8.0 and earlier releases.

## Automated verification (v0.9.0)

| Suite | Result |
| --- | --- |
| Python level tool (`tools/level_tool.py --check`) | PASSED - 120/120 levels valid |
| Core tests (`tests/test_core.gd`) | PASSED - 4,028 checks |
| UI tests 720x1280 (`tests/ui_test.tscn`) | PASSED - 720 checks |
| UI tests 720x1599 tall (`-- --tall`) | PASSED - 720 checks |
| UX tests (`tests/test_ux.tscn`) | PASSED - 684 checks |
| Music tests (`tests/test_music.tscn`) | PASSED - 500 checks |
| Update tests (`tests/test_update.gd`) | PASSED - 195 checks |
| Startup suite (`tests/test_startup.tscn`) | PASSED - 216 checks |
| Performance tests (`tests/test_performance.gd`) | PASSED - 13 checks |
| Daily 730-day check (`tests/test_daily_730.gd`) | PASSED - 730 unique, 0 fallbacks |
| Lithuanian string QA | PASSED - 1,312 keys, 0 placeholder mismatches, 0 Cyrillic |
| Large-text layout probes (headless) | PASSED - all listed windows |

## APK verification

- `apksigner verify` passed: same release certificate SHA-256
  `f1442f578edb845fd5876a0768e93df934cec55c35f6f59fc2dd0b34b8a16c17`.
- `aapt2 dump badging`: package `com.parcelyard.game`, versionName `0.9.0`,
  versionCode `21`, minSdk 24, targetSdk 36, native-code `arm64-v8a`.
- APK size: 72,323,003 bytes (~68.97 MiB).
- APK SHA-256:
  `214ff1e5dbd63fdb92fd5e400a3cce0a27d8b0dd5c10763e1938cedeb261d7c3`.

## Known problems and limitations

- **Android device checks - Not verified.** No Android phone, emulator or ADB
  was available. On-device rendering of the Lithuanian text, fonts, touch,
  share sheet, clipboard, notifications, audio and frame rate were not run on
  hardware.
- **Layout was not viewed on a screen.** Text fit was checked with headless
  control-rect tests at large text sizes, not with rendered screenshots.
- **Translation proofreading.** The Lithuanian text was reviewed by automated
  checks and manual reading, not by a native Lithuanian proofreader.
- **Old docs stay in English.** This release note, the README and the store
  metadata are in English; the game interface is Lithuanian.
