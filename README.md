# Table Tennis Recorder — Android v0.3.0

Distribution point for the debug APK of the Table Tennis Recorder dual-camera app for the
OnePlus 10 Pro 5G. This repository does not contain the application source.

## Download

- **Play of Time server — the same address as before, now serving v0.3.0:**
  [table-tennis-recorder-0.2.0-debug.apk](https://playoftime.online/tabletennis/table-tennis-recorder-0.2.0-debug.apk)
- **GitHub release v0.3.0:**
  [table-tennis-recorder-0.3.0-debug.apk](https://github.com/baabroad1-rgb/table-tennis-recorder-diagnostic/releases/download/v0.3.0/table-tennis-recorder-0.3.0-debug.apk)
- Package: `com.tabletennis.recorder`, version `0.3.0` (version code 6), debug-signed
- Size: 76,676,484 bytes
- SHA-256: `0BF1B6B9387C1351345353F5880DF6D8DE76B1EE0182A4CA7E743FB959DDF95D`

The server file name is intentionally unchanged from the previous release so the address stored
on the phone does not change. The current GitHub release is v0.3.0. If the phone presents an old
download from its browser cache, reload the page or clear the cached download once.

The APK is larger than the recorder-only builds because MediaPipe Tasks Vision and the pose model
are bundled for offline analysis.

## What v0.3.0 adds

- **Sets of recordings:** a local library under **Наборы** with an automatic session per
  calendar day and manually named player collections. A recording can belong to both. Video
  files remain in `Movies/TableTennis`; removing a recording from a set does not delete it.
- **On-device amateur coach:** choose **Игрок слева (передняя камера)** or **Игрок справа
  (задняя камера)** in a set and tap **Анализировать**. Only the selected player is analysed.
- **Short report:** up to three findings of **Что не так** and **Как исправить**, based on
  simple checks of knee bend, recovery after a swing, torso rotation, lateral footwork and
  visibility. The report states when several recordings show the same issue.
- **Evidence fragments:** the finding's source interval is played inside the app with the
  selected player's skeleton drawn over the video. The other half is dimmed. These are in-app
  playback ranges, not separately exported annotated videos.
- **Preliminary forehand/backhand counts:** an approximate attempt based only on wrist motion.
  There is no ball or racket tracking, so the counts can be wrong.
- **Offline:** the model is in the APK. The app has no `INTERNET` permission and performs no
  uploads. Camera and microphone permissions are still required for the recorder.

The recorder features from v0.2.0-v0.2.3 remain: two-camera split-screen MP4 with sound,
fullSensor physical-orientation following, the v0.2.3 front-tile orientation, the built-in
player and saving under `Movies/TableTennis`.

The full feature description, thresholds, storage locations and limitations are in
[AMATEUR_COACH.md](AMATEUR_COACH.md).

## Limits and pending checks

This is for amateur players, not champion-level biomechanics. There is no 3D reconstruction, no
calibrated stereo, and no ball or racket tracking. The two cameras face opposite players. The
thresholds and the forehand/backhand heuristic have not been tuned on the owner's actual footage.

v0.3.0 has not yet been tested on the OnePlus. Recognition rate, processing time, heat, table
and net occlusion, skeleton alignment, portrait/landscape behavior and the plausibility of the
stroke counts all need a real field check. The original recorder checklist (sound, player,
quality, net-center framing, timing and five-minute run) also remains partly pending.

## Install and test

Installation, the old recorder checks and the new coach checks are in [FIELD_TEST.md](FIELD_TEST.md).
The target position is the **center of the net**, with the front camera facing one player and the
rear camera facing the other.
