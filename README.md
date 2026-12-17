# Table Tennis Recorder — Android MVP (v0.2.2)

Distribution point for the debug APK of the Table Tennis Recorder dual-camera app for the
OnePlus 10 Pro 5G. This repository does not contain the application source.

## Download

- **Play of Time server — the same address as before, now serving v0.2.2:**
  [table-tennis-recorder-0.2.0-debug.apk](https://playoftime.online/tabletennis/table-tennis-recorder-0.2.0-debug.apk)
- **GitHub release v0.2.2:**
  [table-tennis-recorder-0.2.2-debug.apk](https://github.com/baabroad1-rgb/table-tennis-recorder-diagnostic/releases/download/v0.2.2/table-tennis-recorder-0.2.2-debug.apk)
- Package: `com.tabletennis.recorder`, version `0.2.2` (version code 4), debug-signed
- Size: 21,446,666 bytes
- SHA-256: `46C60B5B4806F24126AC9819C01EEB01AADA00C6E778ED9C211EC7B49E234885`

The server file name is intentionally unchanged from the previous release so the address stored
on the phone does not change. The old GitHub v0.2.0 and v0.2.1 download URLs also serve the
fixed build. If the phone presents the old download from its browser cache, reload the page or
clear the cached download once.

## What v0.2.2 fixes

- **Auto-rotate off:** the app now follows the phone's physical sensor even when Android's
  auto-rotate screen setting is off. It is not fixed to landscape; a physically landscape
  phone gets a landscape UI, and a physically portrait phone gets a portrait UI.
- **Both camera feeds match:** CameraX 1.7.0 composition on the OnePlus returned the front tile
  180° from the rear. v0.2.1 rotated the front tile only for portrait targets, which left the
  front upside down in landscape and over-corrected portrait. v0.2.2 rotates the front
  composition tile by 180° at **every** target orientation. Front and rear should now be
  identically oriented and not mirrored in portrait and landscape.
- **No 30-second limit, microphone sound, built-in player, highest shared quality, and
  `Movies/TableTennis` saving** from v0.2.0 are kept.
- **No `INTERNET` permission**, no uploads and no analysis. Pose analysis is still future work.

## Install and test

Installation, the orientation checks (with auto-rotate off) and the full field checklist are in
[FIELD_TEST.md](FIELD_TEST.md). The target position is the **center of the net**, with the front
camera facing one player and the rear camera facing the other. v0.2.2 has not yet been tested on
the OnePlus; the v0.1.0 diagnostic confirmed that both cameras can record.
