# Field test — Table Tennis Recorder v0.2.3

This is the orientation hotfix for the full recorder. It keeps the **same server download
address** as the previous build; the file at that address now contains v0.2.3 (version code 5).
The v0.1.0 diagnostic proved both cameras, v0.2.0 added sound, the in-app player and the highest
shared quality. v0.2.1 added physical-sensor following, v0.2.2 flipped the front tile 180° at
every orientation, and v0.2.3 removes that extra front-tile turn — the front is inverted
relative to v0.2.2 as requested.

The app must be tested on the target **OnePlus 10 Pro 5G**, mounted at the **center of the
net** with the front camera facing one player and the rear camera facing the other.

## Download

- [Play of Time server — the same address as before, now v0.2.3](https://playoftime.online/tabletennis/table-tennis-recorder-0.2.0-debug.apk)
- [GitHub release v0.2.3](https://github.com/baabroad1-rgb/table-tennis-recorder-diagnostic/releases/tag/v0.2.3)
- [Distribution repository](https://github.com/baabroad1-rgb/table-tennis-recorder-diagnostic)

The old diagnostic v0.1.0 remains available from its [release page](https://github.com/baabroad1-rgb/table-tennis-recorder-diagnostic/releases/tag/diagnostic-0.1.0).

## 1. Install and permissions

1. Install the APK over v0.1.0, v0.2.0, v0.2.1 or v0.2.2 (same package and debug key, so it
   should update in place; the new version code is 5).
2. Launch **Table Tennis Recorder**. The app now follows the **physical sensor** even when
   Android's auto-rotate screen setting is off. It is not locked to landscape.
3. Grant **Camera** and **Microphone**. Both are required. If microphone access is denied, the
   app shows a blocking card and does not start a silent recording.
4. Wait for the top line `Ready · <quality> · both cameras live`, for example
   `Ready · 1080p · both cameras live`. The label is the highest shared quality the pair could
   bind.

## 2. Quick checks for the changed features

### Orientation

1. Leave Android's auto-rotate setting **off** — that is the setting where the bug appeared.
2. While idle, rotate the phone between landscape and portrait. The app itself should rotate
   the UI; wait for `Starting cameras…` to finish and for `Ready` to return.
3. Both views must stay upright and must be **identically oriented**. The front and rear feeds
   must not be rotated 180° relative to each other; the front must not be upside down in
   portrait or landscape. v0.2.3 removes the extra front-tile 180° rotation that v0.2.2 used;
   both tiles now use the same normal composition scale. Check the preview and a saved file.
4. Rotating during an active recording is treated as an interruption: the current file is
   finalized and saved, then the camera session is re-created for the new orientation. Note if
   that is acceptable or if the session should continue across rotation.

### Independent feeds

- Cover only the front lens; only the **left** panel should change.
- Cover only the rear lens; only the **right** panel should change.

### Record with sound

1. Keep the phone in the chosen shooting orientation. Tap **Record** and play for at least
   15–30 seconds (later, for the full acceptance, film a complete five-minute session).
2. Tap **Stop**. Wait for **Saved**; the file is placed in `Movies/TableTennis` with a name like
   `tabletennis_20261217_172030_123.mp4`.
3. Tap **Play last**. It must open the **built-in player**, not the system gallery. Check:
   - the player shows both panels and the clip starts;
   - sound is audible in the player;
   - left is front, right is rear;
   - both players are upright in both orientations, not mirrored;
   - the image is not stretched and hands/feet/head are not cropped;
   - the duration matches the recording.
4. Report the quality label shown in the app (`2160p`, `1440p`, `1080p`, `720p`, `480p`). If
   possible, open the file's details and report its actual video resolution.

### Repeat and interrupt

1. Record a second session and confirm it is a separate file.
2. Start a recording, press Home, return to the app. A playable file should be saved, or a clear
   failure must be shown; the app must not crash.
3. Revoke the microphone permission in Android settings and return. The app must explain the
   missing permission and must not record silently.

## 3. Full field acceptance

Record the results or mark clearly when a test was not done.

| Test | What to do / pass condition |
|---|---|
| Setup at the net | Mount at the **net center**; cameras point along the table in opposite directions. Both players stay visible through typical lateral movement. Note any blind spots and whether the net or mount blocks important body landmarks (head, hands, feet). |
| Independent feeds | Covering one lens affects only its panel in preview and playback. |
| Orientation | With Android auto-rotate off, rotate between landscape and portrait while idle; both players stay upright, both feeds are identically oriented, and the front is not upside down, rotated relative to the rear, or mistakenly mirrored. |
| Timing | Film a common flash reflected onto both sides at the beginning and end. Compare the first illuminated frames. Proposed tolerance is 100 ms at each end with no growing offset. Record the measurement or mark unverified. |
| Five minutes of play | One playable MP4 with both views moving throughout, correct orientation and no obvious freezes. |
| Repeat and interrupt | A second session saves separately. Permission denial, interruption and failed saves produce clear status without crashing. |

## 4. Report back

Whichever outcome you get:

1. Tap **Details** in the main screen.
2. Tap **Copy** and send the text. It includes the phone/build, CameraX/Camera2 pairs, quality
   lists, bind attempts, recording events, sound state and permission states.
3. Add in your own words:
   - the quality label shown by the app and the file's actual resolution, if known;
   - whether sound was recorded and played in the built-in player;
   - whether the front view is correct in portrait;
   - whether rotating during idle worked; note what happens during an active recording;
   - what happened during repeat/interrupt/permission-denial tests;
   - whether the players are well framed at the net center and what the net/mount blocks.

If the app crashes before **Details** is available, send the Android version and build number
from Settings → About phone, plus what was on screen.
