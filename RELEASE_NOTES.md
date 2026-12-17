# Parcel Yard v0.6.0 - Release Notes

**Status:** signed release (versionCode 11, versionName 0.6.0). This release adds
30 new lofi tracks to Parcel Yard Radio (60 tracks total) and reworks the Radio
screen into a radio-style player with a fixed tuner deck, station presets,
direct tabs and background playback. All automated test suites pass. Android
device-only visual, touch, background audio, notification and installer checks
are **Not verified** because no Android device, emulator or ADB was available.

## Highlights

### Parcel Yard Radio: 30 new lofi tracks (60 tracks total)

- Added 30 new instrumental lofi tracks from the Free Music Archive:
  - Purrple Cat: 17 new tracks (38 total in the pack)
  - HoliznaCC0: 13 new tracks (17 total in the pack)
  - A. Cooper: 5 tracks (existing)
- Every track is legally redistributable: 43 tracks are CC BY 4.0 and 17 tracks
  are CC0 1.0. All are instrumental (vocal/instrumental check: instrumental) and
  not AI-generated. No NC or ND licences are included.
- New tracks were checked for duplicates: unique source URLs, unique MP3 and
  OGG SHA-256 hashes, unique titles and acoustic similarity checks (chroma) so
  the new tracks are not copies of the existing 30 or of each other.
- New music pack release: `music-v1.1.0` in the public
  `Litas-dev/parcel-yard-music` repository.
  - File: `ParcelYard-Music-v1.1.0.zip`
  - Size: 147,254,879 bytes (~140.4 MiB)
  - SHA-256: `4a1602ad617d862a989614c13d9f20d8c055f8b188dcb442c56453914c565938`
  - Manifest: 60 tracks, version 1.1.0, version_code 2, minimum app
    version_code 11, total duration 10,759 seconds (~179 minutes),
    CC BY 4.0: 43, CC0 1.0: 17.
  - `music-manifest.json` SHA-256:
    `a6b7e6bfa3a85d81368cacc97814e7117990c94d0fe56c94df9b53419ed94de9`
- Backward compatibility: the app still accepts and plays an installed 30-track
  legacy pack (1.0.0), and offers the 1.1.0 update (60 tracks) through the
  existing LIBRARY tab / download flow. A fresh install downloads the 60-track
  pack once and plays offline.
- Credits & Licences now shows all 60 tracks with title, artist, album, licence,
  source URL, licence URL and modification note, plus 43 CC BY 4.0 / 17 CC0 1.0
  counts and the `music-v1.1.0` source link. The download overlay and Radio
  wording show the current track count and size (60 tracks, 140.4 MB).

### Radio rework: easier to control and navigate

- **Fixed tuner deck** at the top always shows the current track, artist, album,
  cover, station, state (`ON AIR`, `PAUSED`, `READY`, `NOT DOWNLOADED`),
  progress, time and transport controls. It stays visible while browsing.
- **Large labelled transport buttons:** `PREV`, `PLAY` / `PAUSE`, `NEXT` with
  icons, plus `SHUFFLE` and `REPEAT` toggles. Controls are disabled cleanly
  before the music pack is downloaded.
- **Three direct tabs** replace one long scroll:
  - `TRACKS`: four station presets plus the track list. Stations filter by
    artist: `ALL TRACKS (60)`, `PURRPLE CAT (38)`, `HOLIZNA CC0 (17)`,
    `A. COOPER (5)`. Selecting a station filters the list; while music is
    playing, the radio tunes to the first matching track if the current track
    is on another station. `NEXT` / `PREV` move within the selected station.
  - `SOUND`: Master, Music and Sound effects volume rows with mute buttons,
    plus a short note explaining that radio keeps playing in the background.
  - `LIBRARY`: first-time welcome, installed version, pack information,
    download/update progress, DOWNLOAD 60 TRACKS action, CHECK FOR MUSIC
    UPDATES and the one CREDITS & LICENCES button.
- Installed radio opens on `TRACKS`; a fresh radio opens on `LIBRARY` so the
  first action is clear. Tapping a track row still starts that track; dragging
  the track list scrolls it without starting a track.

### Background playback and stopping music

- Radio no longer pauses when the game is paused, another screen opens, the
  app goes to the background or the screen turns off. The single persistent
  music player keeps the current voice running, keeps Android audio focus and
  continues crossfade / auto-next while backgrounded.
- Added a native Android foreground media playback service
  (`RadioPlaybackService`, `foregroundServiceType="mediaPlayback"`) with a
  small ongoing "Parcel Yard Radio" notification showing the current track.
  It is declared with `android:stopWithTask="true"`.
- Music stops when the user presses `PAUSE`, when the app shuts down, or when
  the Android task is removed (swiped away from recent apps). The service is
  stopped on pause/shutdown/task removal.
- Android audio focus interruptions (calls, other audio apps) still pause and
  resume playback correctly; user pause is respected through focus changes.
- New manifest permissions are needed for this feature only:
  `FOREGROUND_SERVICE`, `FOREGROUND_SERVICE_MEDIA_PLAYBACK` and
  `POST_NOTIFICATIONS`. No storage, location, camera, microphone, contacts or
  advertising permissions were added.

## Preserved features and data

All 120 levels across 10 zones, Rift Terminal maps and camera controls, stars,
credits and economy, cosmetics, achievements, Daily Depot and streaks, Settings,
haptics, tutorials, Bytes2 Ltd branding, v0.5.1 startup opening and music,
updater/PackageInstaller and save format v7 are unchanged. Save data from
earlier versions (including v0.5.3, v0.5.2 and v0.5.1) installs and loads
unchanged; no new save migration or refunds. Installed 30-track music libraries
stay usable and are offered the free 60-track update.

## Automated verification (v0.6.0)

| Suite | Result |
| --- | --- |
| Python level tool (`tools/level_tool.py --check`) | PASSED - 120/120 levels valid |
| Core tests (`tests/test_core.gd`) | PASSED - 3,568 checks |
| UI tests 720x1280 (`tests/ui_test.tscn`) | PASSED - 621 checks |
| UI tests 720x1599 tall (`-- --tall`) | PASSED - 621 checks |
| UX tests (`tests/test_ux.tscn`) | PASSED - 476 checks |
| Music tests (`tests/test_music.tscn`) | PASSED - 496 checks |
| Update tests (`tests/test_update.gd`) | PASSED - 194 checks |
| Startup suite (`tests/test_startup.tscn`) | PASSED - 216 checks |
| Performance tests (`tests/test_performance.gd`) | PASSED - 14 checks; headless Rift frame avg 15.3 ms vs 25 ms threshold on this VM |

New/updated tests cover: 60-track catalogue and licence counts, legacy 30-track
manifest acceptance, background playback staying active and unpaused, station
presets and filtering, tab navigation, fixed tuner deck, credits with all 60
tracks, dynamic 60-track download wording/progress, and layout at all required
viewports. The music pack build was verified locally (hashes, 60 OGG entries,
manifest counts); the published release assets and digests were verified
through the GitHub API.

## Visual review and screen sizes

The updated Radio screen and 60-track Credits section were exercised in the
headless UI tests at 720x1280 and 720x1599, and the UX layout suite checks
360x800, 390x844, 412x915, 720x1280 and 720x1599. Exported-build screenshots
were not captured for v0.6.0. Android device checks remain **Not verified.**

## Known problems and limitations

- **Android device checks - Not verified.** No Android phone, emulator or ADB
  was available. On-device visual quality, touch accuracy, safe areas, audio
  output, background playback with the foreground service and notification
  (including Android 13+ notification permission behaviour), swiping the task
  away, OEM battery management, PackageInstaller flows and installing v0.6.0
  over v0.5.3/v0.5.2/v0.5.1 while keeping saves were not run on hardware.
- **Background playback depends on Android:** the foreground service is
  designed to keep the process alive while the app is backgrounded and to stop
  when the task is removed, but real-device behaviour (especially aggressive
  battery savers) is not verified.
- **Notification controls:** the ongoing radio notification shows the current
  track and opens the app, but it has no play/pause buttons inside the
  notification yet. Use the in-app controls or open the app to pause.
- **Performance frame-time check:** headless Rift frame average measured
  15.3 ms against the 25 ms threshold on this shared VM. Real-device frame rate
  is still **Not verified.**

## Release metadata

- versionName: `0.6.0`, versionCode: `11` (v0.5.3 was 10, v0.5.2 was 9)
- Package: `com.parcelyard.game`, ARM64 (`arm64-v8a`), minSdk 24, targetSdk 36
- APK: `ParcelYard-v0.6.0-arm64.apk`
- Size: 72,155,438 bytes (~68.81 MiB)
- SHA-256: `2607435d77ee0aaec002c44a1497df6b4e6c356feb381bd25846f11cda414945`
- Signing certificate SHA-256:
  `f1442f578edb845fd5876a0768e93df934cec55c35f6f59fc2dd0b34b8a16c17`
  (same original release certificate as earlier releases; APK Signature Scheme
  v2 valid, zip integrity clean, APK signing verified with `apksigner`)
- Manifest verified with `aapt2`: package `com.parcelyard.game`, versionCode 11,
  versionName 0.6.0, native-code `arm64-v8a`, service
  `com.parcelyard.game.RadioPlaybackService` with `stopWithTask=true`,
  `foregroundServiceType=mediaPlayback`, and permissions INTERNET, VIBRATE,
  REQUEST_INSTALL_PACKAGES, FOREGROUND_SERVICE,
  FOREGROUND_SERVICE_MEDIA_PLAYBACK and POST_NOTIFICATIONS.
- Release assets: APK, README.md, RELEASE_NOTES.md, STORE_METADATA.md,
  update-manifest.json, SHA256SUMS.txt and ECONOMY_AUDIT.md.
