# Field test — camera diagnostic v0.1.0

This test answers one question first: **can the owner's OnePlus 10 Pro 5G produce one
simultaneous, composited front + rear video through public APIs?** A working preview alone is
not enough; the saved MP4 must be checked too.

The build is a debug APK. It is not a release/Play build and the app is not intended to be
published from this milestone.

Download: [Play of Time server](https://playoftime.online/tabletennis/table-tennis-diagnostic-0.1.0-debug.apk)
· [GitHub mirror](https://github.com/baabroad1-rgb/table-tennis-recorder-diagnostic/releases/tag/diagnostic-0.1.0).

## 1. Install the APK

1. Copy the APK from the [diagnostic 0.1.0 release](https://github.com/baabroad1-rgb/table-tennis-recorder-diagnostic/releases/tag/diagnostic-0.1.0) to the phone by any normal file-transfer
   method you use (USB file transfer, Drive, messaging, etc.).
2. Open the APK on the phone with the file manager.
3. If Android asks, allow the file manager to install unknown apps for this one install.
4. Launch **Table Tennis Recorder**. The phone will switch to landscape.

If USB debugging is enabled, the equivalent command is:

```text
adb install -r table-tennis-diagnostic-0.1.0-debug.apk
```

## 2. First launch

1. Grant **Camera** when Android asks. No other runtime permission is requested.
2. Wait for the card to disappear. The expected top line is
   `Ready · HD 720p composite preview is live` (or an SD fallback).
3. You should see two equal-height panels, labelled **FRONT** on the left and **REAR** on the
   right. Each feed is complete 16:9 with black bands above and below it; this is intentional
   no-crop framing.

If instead you see a card titled **No concurrent camera pair**, **Composite recording
unavailable**, or **Camera is busy**, skip to “If the app stops at a card” below.

## 3. Prove independent feeds

1. Cover only the **front** lens (the one facing the screen side). Only the **left** panel
   should change; the right panel must keep moving.
2. Cover only the **rear** lens. Only the **right** panel should change.
3. Uncover both. Record what actually happened, including the reverse/incorrect case if either
   feed is swapped or both stop.

## 4. Record the 30-second test

1. Keep the phone in landscape. Tap **Record 30 s**.
2. The top line changes to a timer and the button becomes **Stop early**. Leave the app in the
   foreground; the screen stays awake.
3. Let it auto-stop at 30 s, or tap **Stop early** earlier. In either case wait for the button to
   become enabled again and for the bottom line to read `Saved …`.
4. Tap **Play last**. The phone's gallery/player should open the content URI returned by
   CameraX. The file should also appear in Gallery under `Movies/TableTennis/` with a name like
   `tabletennis_diag_20261217_162030_123.mp4`.
5. In playback, check all of the following:
   - both views move for the whole clip;
   - left is still front, right is still rear;
   - both players/views are upright, not rotated or upside down;
   - the image is not stretched, squeezed, or mirrored (hold printed text near each lens to
     check handedness);
   - head/hands/feet are not cropped (the black bands are expected);
   - the duration is about 30 s and the file has no audio track — audio is intentionally absent.

The app is silent by design. “Both cameras move” is the important part, not the absence of a
soundtrack.

## 5. Repeat and interruption checks (short)

1. Tap **Record again**, let it run for a few seconds, tap **Stop early**, and confirm a second
   separate file is saved.
2. Start another recording, press Home while it is recording, then return to the app. The app
   should request a stop, finalize what is playable (or show a clear error), release the cameras,
   and re-probe when you return. Confirm that a third file either plays or that the app reports a
   clear failure.
3. Rotate the phone while idle. The app is locked to landscape; report if the layout tries to
   rotate or the session breaks.

Full five-minute and flash-timing acceptance belongs to the complete recorder build; do not
spend time on those yet unless the 30-second test already works and you want to gather the data.

## 6. Send the result

Whichever outcome you get:

1. Tap **Details** in the top-right corner.
2. Tap **Copy**.
3. Paste the copied report into the chat.

The report includes the phone/build, CameraX and Camera2 concurrent-camera advertising, every
bind attempt, and all recording events. A screenshot of the app or of the saved video is useful
but the copied report is the important part.

Also write, in a sentence or two:

- Did the preview load? If yes, which panel showed which lens?
- Did covering one lens affect only its own panel?
- Did the 30-second MP4 save and play? What filename/duration?
- Order, uprightness, mirroring, stretching, crop observations.
- Did record/repeat/interruption behave?
- If it failed at a card, what title/message did you see?

## If the app stops at a card

| Card | What to do |
|---|---|
| **Camera permission needed** | Tap Grant again, or open app settings and allow Camera. |
| **No concurrent camera pair** | Nothing else to try in this build. The OnePlus stock camera’s Dual-View Video is only placement evidence; it does not prove third-party access. Send Details. |
| **Composite recording unavailable** | Send Details. This means the pair was advertised but CameraX could not bind it as one composed stream at 720p or SD. |
| **Camera is busy** | Close other camera apps and tap Retry. If it persists, send Details. |
| **Camera service did not start** | Restart the app, tap Retry, and send Details if it persists. |

If the app crashes before any Details screen is available, send the Android version and build
number from Settings → About phone, plus what was on screen when it closed.
