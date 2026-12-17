# Table Tennis Recorder — Android MVP (v0.2.1)

Distribution point for the debug APK of the Table Tennis Recorder dual-camera app for the
OnePlus 10 Pro 5G. This repository does not contain the application source.

## Download

- **Play of Time server — the same address as before, now serving v0.2.1:**
  [table-tennis-recorder-0.2.0-debug.apk](https://playoftime.online/tabletennis/table-tennis-recorder-0.2.0-debug.apk)
- **GitHub release v0.2.1:**
  [table-tennis-recorder-0.2.1-debug.apk](https://github.com/baabroad1-rgb/table-tennis-recorder-diagnostic/releases/download/v0.2.1/table-tennis-recorder-0.2.1-debug.apk)
- Package: `com.tabletennis.recorder`, version `0.2.1` (version code 3), debug-signed
- Size: 21,542,878 bytes
- SHA-256: `689BC01FC27805300F90315BAECA00F6DDB26FFF76E68326EEF2084F4CDBEA2E`

The server file name is intentionally unchanged from the previous release so the address stored
on the phone does not change. The old GitHub v0.2.0 download URL also serves the fixed build.
If the phone presents the old download from its browser cache, reload the page or clear the
cached download once.

## What v0.2.1 fixes

- **Auto-rotate off:** the app now follows the phone's physical sensor even when Android's
  auto-rotate screen setting is off. It is not fixed to landscape; a physically landscape
  phone gets a landscape UI, and a physically portrait phone gets a portrait UI.
- **Both camera feeds match:** in portrait, CameraX 1.7.0 composition on the OnePlus rotated the
  front tile 180° relative to the rear. v0.2.1 rotates only the front composition tile by 180°
  for portrait targets. Front and rear should now be identically oriented and not mirrored.
- **No 30-second limit, microphone sound, built-in player, highest shared quality, and
  `Movies/TableTennis` saving** from v0.2.0 are kept.
- **No `INTERNET` permission**, no uploads and no analysis. Pose analysis is still future work.

## Install and test

Installation, the orientation checks (with auto-rotate off) and the full field checklist are in
[FIELD_TEST.md](FIELD_TEST.md). The target position is the **center of the net**, with the front
camera facing one player and the rear camera facing the other. v0.2.1 has not yet been tested on
the OnePlus; the v0.1.0 diagnostic confirmed that both cameras can record.
