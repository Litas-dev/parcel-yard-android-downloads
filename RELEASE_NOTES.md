# Parcel Yard v0.5.0 - Release Notes

**Status:** published signed release (versionCode 7). All automated checks
pass; Android device-only checks are **Not verified** because no Android
device, emulator or ADB was available.

## Highlights

- **Tenth zone - The Rift Terminal:** a new kind of Parcel Yard environment built
  from dark metallic floor panels, cyan/teal illuminated grid markings, purple
  controlled energy portals and amber/orange switch indicators. The zone has
  its own palette, level-select artwork, icon and animated background.
- **12 large-map levels (109-120):** exact grids from 18x14 to 40x24 (up to 960
  cells). Levels 109-111 teach large-board controls and spatial planning,
  112-114 add portal routing, 115-117 combine sorters/gates/portals with two
  parcels, 118-119 add three-parcel multi-system routing, and 120 is the
  demanding final Rift Core puzzle.
- **Real portal mechanic:** `P` tiles are linked in pairs. A parcel entering a
  portal moves to its partner in the same tick, then leaves along the partner's
  exit arrow on the next tick. Portals never rotate and are shared by the game
  simulation, UI preview, Python solver and exact in-engine validator.
- **Large-map camera controls:** one-finger drag pans the board, pinch zooms
  around the midpoint of the fingers, mouse drag pans and mouse wheel zooms.
  Zoom In, Zoom Out, Fit Map and Reset View buttons sit in a fixed camera row.
  The camera is clamped to the board, HUD controls stay fixed, render and touch
  share the same transform, and normal zoom shows about 9 columns x 7 rows on a
  phone-sized viewport. Fit Map is optional; the game never auto-fits large
  maps. Existing small maps keep the original fit-to-screen behavior.
- **Godot-native visual effects:** reused GPUParticles2D streams only on Rift
  levels, CanvasItem Rift overlay shader with an AnimationPlayer sequence,
  Line2D energy beams between linked portals, pulsing portal rings, procedural
  metallic tiles, animated belt chevrons, switch/gate light pulses and gate
  shutters, smooth parcel movement, portal jump flashes and a reused completion
  burst.
- **Bytes2 Ltd startup splash:** the existing wordmark fades in, stays clearly
  visible for at least 3 seconds and fades out (3.7 s total minimum when loading
  is ready; it stays longer if loading is slower). Splash input is blocked so
  taps cannot leak to the menu.
- **Startup Radio music:** if the offline music pack is installed and valid,
  Parcel Yard Radio starts during the Bytes2 Ltd splash in the existing
  persistent music player, before the main menu. It respects saved Music and
  Master volume, mute, shuffle and repeat, continues into the menu without
  restarting, and never creates duplicate players. If the pack is missing or
  audio is muted/zero, startup stays silent and nothing is downloaded.
- **Save format v7:** automatic, versioned, idempotent migration with a
  `.v6.bak` backup written before the save changes. Completes all 108 old
  levels, keeps stars, rotations, achievements, credits, cosmetics, Daily
  Depot, settings, tutorials, Radio preferences and update cache, unlocks the
  Rift Terminal, and adds optional camera preferences. The one-time warehouse
  refund is not repeated.

## Save migration

- Save format v6 -> v7. The original v6 file is backed up byte-for-byte as
  `<save>.v6.bak` before migration.
- An old 108-level save keeps its progress and unlocks chapter 10 / level 109.
- Existing warehouse refund total (if present) is preserved and never added
  again on repeated launches.
- Verified by automated migration tests: backup byte equality, progress and
  refund preservation, idempotent repeated opens, and camera preference
  persistence/clamping.

## Automated verification

| Suite | Result |
| --- | --- |
| Python level tool (`tools/level_tool.py --check`) | 120/120 levels valid, solutions verified |
| Exact in-engine validator (inside core tests) | 120/120 levels valid, **81,014 search nodes** total |
| Core tests (`tests/test_core.gd`) | **PASSED - 3,568 checks** |
| UI tests 720x1280 (`tests/ui_test.tscn`) | **PASSED - 578 checks** |
| UI tests 720x1599 tall (`-- --tall`) | **PASSED - 578 checks** |
| Music/startup tests (`tests/test_music.tscn`) | **PASSED - 373 checks** |
| Update tests (`tests/test_update.gd`) | **PASSED - 194 checks** |
| Performance tests (`tests/test_performance.gd`) | **PASSED - 14 checks** |

Selected performance numbers on the 40x24 level (headless Godot 4.8):

- Board setup: 4.63 ms; 8 board-related nodes; 3 GPUParticles2D; 2 Line2D.
- Average pan frame work: 0.067 ms; average zoom frame work: 0.067 ms.
- Average frame wall time in the headless run: 20.03 ms (includes frame pacing;
  threshold 25 ms).
- Memory delta during measurement: about 608 KB.
- All 120 levels validated in-engine in 9.13 s total.

These are desktop/headless measurements, not on-device frame rates.

## Android device checks - **Not verified**

No Android phone, emulator or ADB was available. None of the following was run
on a device; they must be checked on hardware before relying on the build:

- [ ] Install v0.5.0 over v0.4.2 (`adb install -r`) and confirm progress, stars,
      credits, cosmetics, achievements, Daily Depot, settings and Radio
      preferences are preserved; confirm `.v6.bak` exists.
- [ ] Upgrade over v0.4.1/v0.4.0/v0.3.0 saves and confirm the warehouse refund
      is not repeated.
- [ ] One-finger drag pans the board in all directions at every zoom level.
- [ ] Short tap rotates the intended belt after panning and after zooming.
- [ ] A drag never rotates a belt or activates a tile.
- [ ] Pinch-to-zoom focuses around the finger midpoint and stays within limits.
- [ ] Zoom In, Zoom Out, Fit Map and Reset View work and fit inside the safe area.
- [ ] Normal zoom shows roughly 8-10 columns x 6-8 rows on the phone.
- [ ] Panning near all four screen edges, over occupied cells and near HUD
      controls never triggers HUD buttons.
- [ ] Undo and Reset work while zoomed in; Android Back closes the level or
      portal popup correctly.
- [ ] All 12 Rift levels load, show Rift visuals and play to completion.
- [ ] Portals teleport in/out correctly and gate/switch, sorter, one-way and
      locked-belt rules behave as on desktop.
- [ ] Sound output, haptics and completion sounds work without duplicates.
- [ ] Bytes2 Ltd splash is clearly visible for at least about 3 seconds.
- [ ] Startup Radio music plays during the splash with the pack installed and
      continues into the menu without restarting.
- [ ] Startup is silent with no pack, with music muted and with Master volume 0.
- [ ] Radio controls, track changes, background/foreground and return to menu
      keep one persistent stream.
- [ ] Existing v0.4.2 built-in updater (`PackageInstaller`) flow still works.
- [ ] Capture screenshots/logs for any issue found.

## Build identity and signing

- Package: `com.parcelyard.game`
- versionName: `0.5.0`, versionCode: `7`
- APK: `ParcelYard-v0.5.0-arm64.apk`
- Size: 70,937,117 bytes (about 67.65 MiB)
- SHA-256: `53c01411d4d4188df29ef5bf98a489e8051d9885d942210dbf7a6e8bd297166b`
- Signing: APK Signature Scheme v2 verified (`apksigner verify`)
- Signer certificate DN: `CN=Parcel Yard, OU=Mobile, O=Parcel Yard, L=Yard, ST=Yard, C=US`
- Signer certificate SHA-256:
  `F1:44:2F:57:8E:DB:84:5F:D5:87:6A:07:68:E9:3D:F9:34:CE:C5:5C:35:F6:F5:9F:C2:DD:0B:34:B8:A1:6C:17`
  (same original Parcel Yard release key as v0.4.2)
- Compatibility: Android 7.0+ (API 24+), `arm64-v8a`, portrait
- Permissions: `INTERNET`, `VIBRATE`, `REQUEST_INSTALL_PACKAGES` (plus AndroidX
  `DYNAMIC_RECEIVER_NOT_EXPORTED_PERMISSION`); no storage permissions.

## New levels

| Level | Title | Grid | Cells | Focus |
| --- | --- | --- | --- | --- |
| 109 | Rift Arrival | 18x14 | 252 | Intro to Rift walls, belts and large-board drag/zoom |
| 110 | Gate Shift | 20x14 | 280 | Switch gates and long locked-belt routing |
| 111 | Rift Relay | 22x16 | 352 | Multi-stage relay route across a larger floor |
| 112 | Portal Draft | 24x16 | 384 | First linked portal pair + switch gate |
| 113 | Twin Rift | 26x18 | 468 | Two independent portal links |
| 114 | Fold Chamber | 28x18 | 504 | Two portal pairs, three gates and thirteen belts |
| 115 | Cross Traffic | 30x20 | 600 | Two parcels, one sorter, one gate and one portal |
| 116 | Relay Handshake | 32x20 | 640 | Two parcels, one sorter, two gates and a portal |
| 117 | Rift Junction | 34x22 | 748 | Two parcels, one sorter, two gates and a portal |
| 118 | Three-Way Fold | 36x22 | 792 | Three coloured parcels, one central sorter, two gates and two portals |
| 119 | Terminal Merge | 36x24 | 864 | Three parcels, two sorters, two gates and two portals |
| 120 | Rift Core | 40x24 | 960 | Finale: three parcels, two sorters, two portals, two gates and dense routing |

## Screenshots (real web build, 412x915 browser viewport)

- `screenshots/v050_splash.png` - Bytes2 Ltd splash captured from the normal web build.
- `screenshots/v050_menu.png` - main menu showing v0.5.0 and 0/120.
- `screenshots/v050_levels.png` - chapter 10 "The Rift Terminal" selection.
- `screenshots/v050_level109_normal.png` - level 109 at normal gameplay zoom.
- `screenshots/v050_level112_normal.png` - level 112 at normal zoom.
- `screenshots/v050_level112_portals_fitmap.png` - level 112 Fit Map with portal link.
- `screenshots/v050_level112_portal_info.png` - portal info popup on level 112.
- `screenshots/v050_level118_midzoom.png` - level 118 at intermediate zoom.
- `screenshots/v050_level120_normal.png` - 40x24 finale at normal gameplay zoom.
- `screenshots/v050_level120_fitmap.png` - 40x24 finale Fit Map overview.
- `screenshots/v050_level120_zoom.png` - 40x24 finale zoomed in.

## Known limitations

- No on-device verification was possible; see the checklist above.
- Fit Map on the 40x24 level is an overview only; individual cells are tiny at
  that zoom, by design. Normal zoom is the default gameplay view.
- The startup splash screenshot could not be captured from a real Android
  device; splash timing and behavior are covered by automated tests and the
  normal web build.
