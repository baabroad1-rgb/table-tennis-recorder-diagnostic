# Field test — Table Tennis Recorder v0.3.0

v0.3.0 adds the first amateur-coach phase to the recorder. The recording and playback behavior
from v0.2.3 is kept. The owner accepted the front orientation after installing v0.2.3
(“так, норм”); the full recorder checklist is still not complete. The coach screens and analysis
have not yet been tested on the phone.

The app is for the target **OnePlus 10 Pro 5G**, mounted at the **center of the net** with the
front camera facing one player and the rear camera facing the other.

## Download

- [Play of Time server — the same address as before, now v0.3.0](https://playoftime.online/tabletennis/table-tennis-recorder-0.2.0-debug.apk)
- [GitHub release v0.3.0](https://github.com/baabroad1-rgb/table-tennis-recorder-diagnostic/releases/tag/v0.3.0)
- [Distribution repository](https://github.com/baabroad1-rgb/table-tennis-recorder-diagnostic)

The old diagnostic v0.1.0 remains available from its
[release page](https://github.com/baabroad1-rgb/table-tennis-recorder-diagnostic/releases/tag/diagnostic-0.1.0).

## 1. Install and permissions

1. Install the APK over v0.2.3 (same package and debug key; the new version code is 6).
2. Launch **Table Tennis Recorder**. Camera and microphone permissions are still required.
3. Wait for the top line to show the selected shared quality and that both cameras are live
   (for example, `Ready · 1080p · both cameras live`).
4. The app follows the physical sensor even when Android's auto-rotate setting is off.

## 2. Recorder regression checks

These should behave as in v0.2.3; report any regression.

1. **Independent feeds:** cover only the front lens; only the left panel changes. Cover only the
   rear lens; only the right panel changes.
2. **Orientation:** with Android auto-rotate **off**, rotate the phone while idle between
   landscape and portrait. Both players must stay upright and identically oriented; the front
   must not be upside down, rotated relative to the rear, or mirrored.
3. **Record with sound:** record 15–30 seconds, tap **Stop**, wait for **Saved**, then tap
   **Play last**. Check both panels, sound, the correct left/front-right/rear order, no stretched
   image, and that hands/feet/head are not cropped.
4. **Quality:** note the quality label shown by the app and, if possible, the actual resolution
   of the saved file.
5. **Repeat and interrupt:** a second recording saves separately. Starting a recording, pressing
   Home and returning should not crash; a playable file or a clear failure message should appear.
6. Revoke the microphone permission and return. The app must explain the missing permission and
   must not record silently.

## 3. New v0.3.0 coach checks

Record a short clip (30–60 seconds is enough for the first analysis check) in the normal
net-center setup with both players visible. Then:

1. In the main screen tap **Наборы**.
2. Find the automatic session set for today's date. It should contain the new recording.
   Several recordings from the same day should share that session.
3. Tap **Создать набор**, enter a player name (for example, `Иван`), and create it. In the new
   set tap **Добавить записи**, select the recording and add it. Open the date session again and
   check that the same recording is still there too.
4. In a set, choose **Игрок слева (передняя камера)** and tap **Анализировать**.
5. Watch progress. On completion, read the report:
   - it should be short (up to three findings);
   - each finding has **Что не так** and **Как исправить**;
   - the **Типы ударов (предварительно)** block may show forehand/backhand counts;
   - note the processing time.
6. Tap **Смотреть фрагмент** on a finding that has it. Check:
   - the video starts around the finding time;
   - only the selected half's skeleton is drawn; the other half is dimmed;
   - the skeleton moves with the player and lines up with the body;
   - the chosen half contains the player you intended;
   - it stops at the end and **Повторить** works.
7. Return to the set, choose **Игрок справа (задняя камера)**, and repeat the analysis.
8. Leave the report and use **Открыть последний разбор** for the selected side. It should open
   after the app is restarted too.
9. Try a longer recording and, if possible, a portrait-oriented recording. Note whether the
   saved file still shows the players left/right and whether the selected-player crop matches.

### Coach checks to record

| Check | Pass / note |
|---|---|
| Session set appears automatically and contains new recording | |
| Manual collection can contain the same recording as its session | |
| Left/right player selection analyzes only the chosen side | |
| Progress is visible; analysis completes without crashing | |
| Processing time for a 30–60 s clip | |
| Report is short and readable | |
| Skeleton alignment on the selected player | |
| Fragment start/stop/replay behavior | |
| Player visibility / table or net occlusion | |
| Forehand/backhand counts look plausible against the actual play | |
| Portrait vs landscape saved layout and side crop | |

## 4. Full recorder acceptance

Record the results or mark clearly when a test was not done.

| Test | What to do / pass condition |
|---|---|
| Setup at the net | Mount at the **net center**; both players stay visible through typical lateral movement. Note blind spots and whether the net or mount hides body landmarks. |
| Independent feeds | Covering one lens affects only its panel in preview and playback. |
| Orientation | With Android auto-rotate off, rotate while idle; both players stay upright, both feeds are identically oriented, and the front is not upside down, rotated relative to the rear, or mistakenly mirrored. |
| Timing | Film a common flash reflected onto both sides at the beginning and end. Compare first illuminated frames. Proposed tolerance is 100 ms at each end; record the measurement or mark unverified. |
| Five minutes of play | One playable MP4 with both views moving throughout, correct orientation, and no obvious freezes. |
| Repeat and interrupt | A second session saves separately. Permission denial, interruption and failed saves produce clear status without crashing. |

## 5. Report back

1. Tap **Details** in the main screen, then **Copy**, and send the text. It includes the
   phone/build, camera pairs, quality lists, bind attempts, recording events and permissions.
2. Add in your own words:
   - the quality label and, if known, the saved file's actual resolution;
   - whether sound was recorded and played in the built-in player;
   - the orientation result in portrait and landscape;
   - how the new sets and analysis behaved, including processing time;
   - whether the skeleton was on the correct player and aligned;
   - whether the forehand/backhand counts matched the play;
   - whether the table or net hides legs, hands or the player's body;
   - what happened during repeat/interrupt/permission-denial tests.

For the coach feature, if something is wrong, also note whether the app showed a report at all.
The fragment player uses the original video and draws the skeleton in the app; it does not export
separate annotated video files. If the app crashes before **Details** is available, send the
Android version and build number from Settings → About phone and what was on screen.
