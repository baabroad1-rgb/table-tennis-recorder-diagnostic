# Table Tennis Recorder — Android MVP (v0.2.3)

Distribution point for the debug APK of the Table Tennis Recorder dual-camera app for the
OnePlus 10 Pro 5G. This repository does not contain the application source.

## Download

- **Play of Time server — the same address as before, now serving v0.2.3:**
  [table-tennis-recorder-0.2.0-debug.apk](https://playoftime.online/tabletennis/table-tennis-recorder-0.2.0-debug.apk)
- **GitHub release v0.2.3:**
  [table-tennis-recorder-0.2.3-debug.apk](https://github.com/baabroad1-rgb/table-tennis-recorder-diagnostic/releases/download/v0.2.3/table-tennis-recorder-0.2.3-debug.apk)
- Package: `com.tabletennis.recorder`, version `0.2.3` (version code 5), debug-signed
- Size: 21,446,666 bytes
- SHA-256: `2A0835223940BFDECACEE1F3F3E72F6BCD6F7D9651EE6039B4D922F06C408FDC`

The server file name is intentionally unchanged from the previous release so the address stored
on the phone does not change. The old GitHub v0.2.0, v0.2.1 and v0.2.2 download URLs also serve
this build. If the phone presents the old download from its browser cache, reload the page or
clear the cached download once.

## What v0.2.3 fixes

- **Auto-rotate off:** the app now follows the phone's physical sensor even when Android's
  auto-rotate screen setting is off. It is not fixed to landscape; a physically landscape
  phone gets a landscape UI, and a physically portrait phone gets a portrait UI.
- **Front orientation relative to v0.2.2:** v0.2.2 applied an extra 180° rotation to the front
  composition tile at every target. The owner reported the front was still upside down and
  asked for it to be inverted relative to v0.2.2. v0.2.3 removes that extra 180° rotation; the
  front tile now uses the same normal scale as the rear, so its orientation is inverted relative
  to v0.2.2.
- **No 30-second limit, microphone sound, built-in player, highest shared quality, and
  `Movies/TableTennis` saving** from v0.2.0 are kept.
- **No `INTERNET` permission**, no uploads and no analysis. Pose analysis is still future work.

## Install and test

Installation, the orientation checks (with auto-rotate off) and the full field checklist are in
[FIELD_TEST.md](FIELD_TEST.md). The target position is the **center of the net**, with the front
camera facing one player and the rear camera facing the other. v0.2.3 has not yet been tested on
the OnePlus; the v0.1.0 diagnostic confirmed that both cameras can record.
