# Table Tennis Recorder — Android MVP

Distribution point for the debug APK of the Table Tennis Recorder dual-camera app for the
OnePlus 10 Pro 5G. This repository does not contain the application source.

## Download

- **Play of Time server:**
  [table-tennis-recorder-0.2.0-debug.apk](https://playoftime.online/tabletennis/table-tennis-recorder-0.2.0-debug.apk)
- **GitHub release v0.2.0:**
  [table-tennis-recorder-0.2.0-debug.apk](https://github.com/baabroad1-rgb/table-tennis-recorder-diagnostic/releases/download/v0.2.0/table-tennis-recorder-0.2.0-debug.apk)
- Package: `com.tabletennis.recorder`, version `0.2.0` (version code 2), debug-signed
- Size: 22,488,362 bytes
- SHA-256: `D2EFE6ADAAEFEA18B9633243171DD143B06EA9694E8D64290D52A0F1407DFD34`

## What v0.2.0 does

- Records the front and rear cameras into **one synchronized split-screen MP4**: front on the
  left, rear on the right, equal full frames without cropping.
- **Records microphone sound** and can play the result in the **built-in player** with audio.
- **Follows the phone's rotation**; landscape is not forced. Rotation while recording is
  treated as an interruption: the current file is saved and the camera session is recreated.
- Selects the **highest video quality supported equally by both cameras** and falls back to the
  next shared quality if the pair cannot bind it. The selected quality is shown in the app.
- Saves under `Movies/TableTennis` with a timestamped name. The app waits for the recording to
  finalize before reporting success and keeps playable partial files.
- Has **no `INTERNET` permission** and performs no uploads. Recording, playback and storage are
  local to the phone.
- Does **not** implement pose analysis, rally detection, editing or commentary; that is a future
  phase of the specification.

The front-in-portrait orientation fix and the new sound, player and quality features are in this
build but still need verification on the target phone.

## Install and test

Installation, the full field checklist and the report template are in
[FIELD_TEST.md](FIELD_TEST.md). The previous v0.1.0 diagnostic remains available from its
[release page](https://github.com/baabroad1-rgb/table-tennis-recorder-diagnostic/releases/tag/diagnostic-0.1.0).

The target position is the **center of the net**, with the front camera facing one player and
the rear camera facing the other, both looking along the length of the table. The v0.1.0 phone
test confirmed that both cameras can record; v0.2.0 is the next field build.
