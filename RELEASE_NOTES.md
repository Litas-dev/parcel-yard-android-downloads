# Parcel Yard v0.8.0 - Release Notes

**Status:** signed release (versionCode 20, versionName 0.8.0). This release
adds Daily Depot 2.0, challenge codes, stamp cosmetics, a Campaign Complete hub
and eight Mastery remixes. All automated suites pass. Android device-only
checks remain **Not verified** because no Android device, emulator or ADB was
available.

## What changed in v0.8.0

### Daily Depot 2.0

- New deterministic v2 Daily generator on 86 campaign maps (levels 25-112),
  using gates, sorters, portals, multi-parcel routing and occurrence-based belt
  variation.
- Each Daily records its generator version, a 16-character fingerprint and
  three medals: Delivered, Clean Delivery and Sharp Run. Medals never remove
  earlier progress.
- Milestone stamps appear at 1, 5, 10, 25, 50 and 100 completed Daily puzzles.
- Legacy v1 Daily records remain playable with their original generator.
- A 730-day verification produced 730 unique fingerprints, 84 of 86 maps used,
  0 repeats and 0 fallbacks.
- Daily reminders use native Android alarms, are off by default, de-duplicate
  alarms, reschedule after reboot or update, skip completed days and open Daily
  Depot from the notification.

### Campaign quality

- All 120 objective texts are unique and explain the real puzzle challenge.
- New tutorials cover locked belts (level 13), red chutes (level 14),
  two-sorter routes (level 46) and combined rules (level 58).
- Level data validates 120/120.

### Completion cards, sharing and codes

- Completion cards show level, Daily, challenge or Mastery name, stars, taps,
  moves, best and a puzzle code. The DELIVERED stamp animation respects reduced
  motion.
- Share text includes codes and Daily medals. Native Android sharing and
  clipboard fallback are kept.
- New ENTER CODE screen accepts `PY1-<L|C|D|M>-...-<checksum>` codes for
  campaign levels, challenges, dated Daily puzzles and Mastery remixes.
- Malformed, oversized, impossible or future codes are rejected safely without
  changing save data.

### Stamps and rewards

- New `stamp` cosmetic category: Amber Stamp (free), Airmail Stamp (360) and
  Night Stamp (390). The selected stamp appears on the completion card.
- The shop now has 19 cosmetics across five categories, for a total shop cost
  of 2,910 credits. Existing credits and owned items stay intact.

### Campaign Complete and Mastery

- Clearing level 120 opens a Campaign Complete hub with overall progress and
  access to REVIEW LEVELS, MASTERY, DAILY DEPOT and ENTER CODE.
- CONTINUE on the main menu opens the Campaign Complete hub instead of
  returning to level 1. Replaying levels still works.
- Eight bundled, solver-validated Mastery remixes unlock after all 120 campaign
  levels. Perfect Run rules block undo, reset, hint and preview; first clear
  pays 25 credits once.

### Visual polish

- Ten procedural chapter illustrations in the zone list and zone hero card.
- Restrained zone-unlock card shown once per zone, with a CONTINUE button.
- Travelling belt direction chevrons on standard maps.
- Zone-cleared stamp and Daily medal pills on the completion card.
- All new effects respect reduced motion, colour-blind symbols and large text.

### Save data

- Save format stays v7. New fields are additive and sanitised:
  `mastery.records`, `zone_intros_seen`, daily generator version, fingerprint
  and medals, and chapter-cleared result metadata.
- Existing progress, credits, cosmetics and achievements are never reset.

### Unchanged

- All 120 campaign maps, core puzzle rules, campaign progression and rewards.
- Package `com.parcelyard.game` and the signing certificate stay the same, so
  v0.8.0 installs as an in-place update over v0.7.1 and earlier releases.

## Automated verification (v0.8.0)

| Suite | Result |
| --- | --- |
| Python level tool (`tools/level_tool.py --check`) | PASSED - 120/120 levels valid |
| Core tests (`tests/test_core.gd`) | PASSED - 4,027 checks |
| UI tests 720x1280 (`tests/ui_test.tscn`) | PASSED - 720 checks |
| UI tests 720x1599 tall (`-- --tall`) | PASSED - 720 checks |
| UX tests (`tests/test_ux.tscn`) | PASSED - 684 checks |
| Music tests (`tests/test_music.tscn`) | PASSED - 500 checks |
| Update tests (`tests/test_update.gd`) | PASSED - 195 checks |
| Startup suite (`tests/test_startup.tscn`) | PASSED - 216 checks |
| Performance tests (`tests/test_performance.gd`) | PASSED - 13 checks |
| Daily 730-day check (`tests/test_daily_730.gd`) | PASSED - 730 unique, 0 fallbacks |

Coverage highlights:

- Core tests check mastery data, solver-validated targets, rule enforcement,
  one-time rewards, persistence, save sanitising and that campaign completion
  never returns `next_level_to_play()` to level 1.
- Core tests check Daily v2 determinism, fingerprints, repeat avoidance,
  medals, stamps, generator versions, legacy v1 replay, zone intro flags and
  additive v7 save sanitising.
- UX tests check the Campaign Complete hub, Mastery locking and play, Perfect
  Run blocking, mastery completion card and code sharing, chapter artwork,
  zone-unlock card, zone-cleared stamp, Daily medal pills and reduced motion.
- Layout, touch target and typography checks pass at 360x800, 390x844,
  412x915, 720x1280 and 720x1599.

## APK verification

- `apksigner verify` passed: same release certificate SHA-256
  `f1442f578edb845fd5876a0768e93df934cec55c35f6f59fc2dd0b34b8a16c17`.
- `aapt2 dump badging`: package `com.parcelyard.game`, versionName `0.8.0`,
  versionCode `20`, minSdk 24, targetSdk 36, native-code `arm64-v8a`.
- APK size: 72,270,470 bytes (~68.92 MiB).
- APK SHA-256:
  `e9f6252b53a85c1be67f99e4b02df50d5eaf6107e72cd98fbf69e834723db05b`.

## Known problems and limitations

- **Android device checks - Not verified.** No Android phone, emulator or ADB
  was available. On-device rendering of new screens, the Android share sheet,
  clipboard, notification permission and deep link, touch, audio and frame rate
  were not run on hardware.
- **Sharing is text only.** There is no image card. Available share targets
  depend on the apps installed on the device.
- **Daily timing is desktop-only.** Average generation time was 49.3 ms per
  puzzle with a worst single case of 732 ms in the headless test run; phone
  timing is not measured.
- **Mastery remixes are fixed content.** Eight remixes ship in this release.
