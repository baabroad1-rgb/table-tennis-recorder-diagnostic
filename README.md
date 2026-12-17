# Table Tennis Recorder — diagnostic APK

Distribution point for the **diagnostic** build of Table Tennis Recorder. This is not the
finished app, and this repository does not contain the application source.

**Download:** [table-tennis-diagnostic-0.1.0-debug.apk](https://github.com/baabroad1-rgb/table-tennis-recorder-diagnostic/releases/download/diagnostic-0.1.0/table-tennis-diagnostic-0.1.0-debug.apk)

**Play of Time mirror:**
[playoftime.online/tabletennis/table-tennis-diagnostic-0.1.0-debug.apk](https://playoftime.online/tabletennis/table-tennis-diagnostic-0.1.0-debug.apk)

- Package: `com.tabletennis.recorder`
- Version: `0.1.0` (debug-signed)
- Target device: OnePlus 10 Pro 5G, Android 12 or newer
- Size: `22,469,226` bytes
- SHA-256: `98E68FB3BAA701635D4777D50E5420D81B015A29B8560C8C00119697DDDA0E8D`

## What this build tests

Whether the phone exposes a front + rear concurrent camera pair to third-party apps and
whether CameraX can bind both cameras into one composited stream and record one 30-second
split-screen MP4. Front is the left half, rear is the right half. The test clip is saved in
`Movies/TableTennis`.

The app never fakes a result by opening one camera at a time. If public APIs expose no usable
composed pair, it stops and shows a readable diagnostic.

## Install and test

Exact steps: [FIELD_TEST.md](FIELD_TEST.md).

If the app shows a blocking card, open **Details → Copy**, save that report, and send it
back. The report contains the phone/build, CameraX and Camera2 concurrent-camera
advertising, bind attempts and recording events.

The stock OnePlus Dual-View Video feature is useful for placement, but it does not prove
that a third-party app can use the same pair.
