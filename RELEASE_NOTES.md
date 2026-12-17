# Parcel Yard v0.5.1 - Release Notes

**Status:** signed release candidate (versionCode 8, versionName 0.5.1). All
automated checks pass and the startup scene was visually reviewed in a web
build. Android-device-only visual, audio, install and performance checks are
**Not verified** because no Android device, emulator or ADB was available.

## Highlights - cinematic Bytes2 Ltd opening

- **Layered nighttime parcel-terminal artwork:** a new portrait 1080x1920
  cinematic scene replaces the old flat splash: starry dark-blue sky and moon,
  distant industrial skyline, illuminated warehouse with a large blue bay,
  control tower with warm windows and a red beacon, stacked cardboard parcels,
  a forklift with amber beacon, a friendly parcel-handling robot mascot holding
  a parcel, and a perspective foreground conveyor. All scene artwork is
  prepared without baked-in interface text (only the static native boot splash
  PNG uses the official typographic wordmark).
- **Godot animation and lighting:** seven Parallax2D depth layers drift
  independently; CanvasModulate sets the nighttime base; six PointLight2D
  sources and prepared additive glow sprites provide local blue/amber bloom
  (no renderer switch, no full-screen glow dependency); three low-count
  GPUParticles2D systems add dust, occasional conveyor sparks and ambient
  glints (50 particles total). An AnimationPlayer runs the intro and outro
  timeline, while tweens handle looping light pulses, beacon flashes, robot
  bob/blink, fog drift and parallax drift.
- **Shaders:** `shaders/startup_conveyor.gdshader` animates cyan chevrons and
  light bands on the conveyor only; `shaders/startup_light_sweep.gdshader`
  sweeps a soft highlight across the logo and title; `shaders/startup_edge_glow.gdshader`
  gives the progress frame its glowing edge.
- **Object details:** warehouse entrance and side light pulses, control tower
  warm light + slow red beacon, forklift amber beacon pulse, gentle robot body
  float and eye glow/blink, and two parcels that travel slowly down the visible
  belt with smooth fade-in/out and no jump at the loop boundary.
- **Official Bytes2 Ltd branding:** the existing project wordmark
  (`A GAME BY` + `Bytes2 Ltd`, built from the project Barlow font and
  `Branding.COMPANY_NAME`) is rendered as real Godot labels, fades in at
  0.55-1.05 s and scales from 96% to 100%. No AI-generated logo text and no
  invented tagline. The Parcel Yard title is a separate Godot label pair
  (`PARCEL` silver/white + `YARD` amber) with a dark subtitle, soft radial
  backplate for contrast on warm lights and a light sweep.
- **Genuine loading:** Main preloads `res://src/data/levels.json` and the
  Barlow menu fonts with `ResourceLoader.load_threaded_request()`, polls
  `load_threaded_get_status()` every frame and consumes resources with
  `load_threaded_get()`. Real progress drives the loading bar and percentage;
  before progress is reported (and on failure) the bar shows an animated
  indeterminate indicator with no invented percentage. The menu is mounted only
  after loading completes; failures or an 8 s timeout fall back to the built-in
  synchronous data path so the splash can never hang forever.
- **Native boot splash:** `application/boot_splash/show_image=true`, PNG
  `res://assets/startup/boot_splash.png` (720x1280), 600 ms minimum display
  time, filtering on, dark-blue background matching the animated scene. The
  static PNG repeats the Bytes2 Ltd wordmark at the same position/palette as
  the animated logo band so the transition is continuous; the animated scene
  starts on an opaque dark-navy base (no menu bleed, no black flash).
- **Startup Radio music:** unchanged architecture from v0.5.0. If a valid
  installed pack exists, the existing persistent Radio player starts the saved
  track during the splash, before the menu is built. It respects Master/Music
  volume, mute, music-disabled, shuffle/repeat and lasts into the menu without
  restarting or overlapping; missing packs stay silent and never download.
- **Texture handling:** seven large startup layers plus the vignette now use
  Godot VRAM compression (ETC2/ASTC enabled; ETC2 `.ctex` is packaged in the
  APK) with mipmaps; the native boot splash keeps lossless import for sharp
  wordmark edges. Sharp interface text is font-rendered by Godot. Compressed
  textures were reviewed in the web build with no visible banding or lost
  detail.

## Startup timeline

| Time | Animation |
| --- | --- |
| 0.0-0.4 s | Dark navy base and background fade into the night environment |
| 0.4-0.9 s | Lighting/glows and gentle Parallax2D drift appear |
| 0.55-1.05 s | Bytes2 Ltd logo fades in and scales 96% -> 100%; logo sweep |
| 1.05-1.65 s | Loading interface fades in |
| 1.1-1.7 s | Parcel Yard title fades/scales in; title light sweep 1.35-2.2 s |
| 0.8-2.5 s | Conveyor and foreground layers brighten; chevrons loop |
| 2.0-3.0 s+ | Particles, ambient lights, robot/forklift/parcel motion loop |
| >= 3.0 s | Full scene holds while genuine loading completes (3.4 s ready hold before 0.35 s outro; 3.75 s total minimum) |
| When ready | 0.35 s outro fade to the main menu |

## Automated verification (v0.5.1)

| Suite | Result |
| --- | --- |
| Python level tool (`tools/level_tool.py --check`) | PASSED - 120/120 levels valid |
| Exact in-engine validator (inside performance suite) | PASSED - 120/120 levels, 81,014 search nodes (9.74 s) |
| Core tests (`tests/test_core.gd`) | PASSED - 3,568 checks |
| UI tests 720x1280 (`tests/ui_test.tscn`) | PASSED - 578 checks |
| UI tests 720x1599 tall (`-- --tall`) | PASSED - 578 checks |
| Music/startup tests (`tests/test_music.tscn`) | PASSED - 373 checks |
| Update tests (`tests/test_update.gd`) | PASSED - 194 checks |
| Startup suite (`tests/test_startup.tscn`, new) | PASSED - 216 checks |
| Performance tests (`tests/test_performance.gd`) | PASSED - 14 checks |

The v0.5.0 baseline was re-run before changes: core/UI/music/update passed; the
performance suite had one timing failure in that baseline run (repeated Rift
effect frames 46.56 ms vs 25 ms threshold, a headless timing variance); the
post-change run passed all 14 checks (frame average 20.22 ms, setup 6.39 ms,
pan 0.069 ms, zoom 0.068 ms, memory delta ~608 KB).

The new startup suite covers artwork dimensions/missing textures, no baked-in
environment text, scene hierarchy, Parallax2D, PointLight2D, CanvasModulate,
three GPUParticles2D, shaders, label branding, intro keyframes (96%->100% logo,
timing targets), parallax/pulse/robot/parcel loop behavior, loading progress
and error fallback, native boot splash settings, texture import settings,
Main threaded loading, and all five required phone screen sizes.

## Visual review and screen sizes

Reviewed in the exported web build at 360x800, 390x844, 412x915, 720x1280 and
720x1599. Aspect-fill (`cover`) scaling preserves artwork proportions without
stretching or cropping the logo/title/loading interface; title, robot, parcels
and loading bar keep their relative clearances. Screenshots and a short
recording are in `release/screenshots/v051/` and
`release/v051_startup_opening.*`.

## Android device checks - **Not verified**

No Android phone, emulator or ADB was available. The following were not run on
a device and must be checked on hardware before relying on the build:

- [ ] Install v0.5.1 over v0.5.0 (`adb install -r`) and confirm all saves,
      progress, stars, credits, cosmetics, achievements, Daily Depot, settings
      and Radio preferences are preserved.
- [ ] Launch cold/warm and repeatedly after force-close; confirm the native
      boot splash gives way smoothly to the animated scene with no flash.
- [ ] Confirm on-device frame rate, touch responsiveness and memory during the
      startup scene (PointLight2D/GPUParticles2D/shaders on the real GPU).
- [ ] Verify Parcel Yard Radio playback starts during the splash, continues
      into the menu without restarting/overlapping, respects volume/mute/
      disabled/shuffle/repeat/last track, pauses/resumes after backgrounding,
      and never auto-downloads.
- [ ] Verify all five screen sizes on real displays, including safe areas.
- [ ] Verify update-check and PackageInstaller flows still work.
- [ ] Verify campaign gameplay, camera, portals, Rift Terminal, Daily Depot,
      rewards, achievements, cosmetics and settings are unchanged.

## Release metadata

- versionName: `0.5.1`, versionCode: `8` (v0.5.0 was 7)
- Package: `com.parcelyard.game`, ARM64 (`arm64-v8a`), minSdk 24, targetSdk 36
- APK: `ParcelYard-v0.5.1-arm64.apk`
- Size: 72,078,940 bytes (~68.73 MiB)
- SHA-256: `9b3fda80b095309abe3d4e3f734adbb314879c978eda7fb0de67e9cb58316b08`
- Signing certificate SHA-256:
  `f1442f578edb845fd5876a0768e93df934cec55c35f6f59fc2dd0b34b8a16c17`
  (same original release certificate as v0.5.0; APK Signature Scheme v2 valid,
  zip integrity clean)
- Package identifier, permissions (INTERNET, VIBRATE,
  REQUEST_INSTALL_PACKAGES), release signing key, Radio pack/licensing/
  attribution, campaign levels, gameplay systems and renderer
  (`gl_compatibility`) are unchanged.
