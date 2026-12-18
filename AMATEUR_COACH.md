# Amateur coach — v0.3.0

This is the first analysis phase of the Table Tennis Recorder. It is deliberately small:
organize recorded files, run a simple pose check for one selected player, and show plain-language
finding cards with evidence fragments.

It is for amateur players, not for measured biomechanics. It uses no ball tracking, no racket
tracking, no calibrated stereo, no 3D reconstruction and no cloud service.

## User flow

1. Record normally in the main screen. Each saved file remains in `Movies/TableTennis`.
2. Tap **Наборы**.
   - A **session** set is created automatically for each calendar day that has recordings. New
     recordings are added automatically. Several recordings from the same day share one session.
   - Tap **Создать набор** to make a manual **collection** for one player (for example, `Иван`).
     Open it and tap **Добавить записи** to pick any recordings from the library.
   - A recording can be in its date session and in any number of manual collections. Removing it
     from a set does not delete the file.
3. Open a set. Choose **Игрок слева (передняя камера)** or **Игрок справа (задняя камера)**.
   Only the chosen side is analysed.
   Tapping a recording card opens that clip in the existing in-app player.
4. Tap **Анализировать**. The app reads the saved files locally and reports progress.
5. The report shows up to three findings. Each finding has **Что не так**, **Как исправить** and,
   where evidence exists, **Смотреть фрагмент**. The fragment player plays the source video from
   the finding's time range with a skeleton drawn over the selected player.

The player-side labels follow the composition layout: front camera on the left half, rear camera
on the right half. The first version assumes that the saved file still presents the two players
on those sides; if a particular orientation produces a different layout, that should be reported
before relying on the results.

## Analysis

- **Model:** MediaPipe Tasks Vision `com.google.mediapipe:tasks-vision:0.10.35`, Pose Landmarker
  Lite, bundled in the APK as `assets/pose_landmarker_lite.task`. GPU is tried first; CPU is the
  fallback. The model is Apache-2.0; see the references below.
- **Input:** the final split-screen MP4, not either raw camera stream. Frames are read at
  approximately 10 fps for the selected side. The selected camera image occupies the central
  half of its half of the frame in the current composition (at 720p: each image is 640×360 inside
  a 640×720 side panel), so the analysis crops to that active image. That same crop is used for
  the skeleton mapping.
- **Landmarks:** 33 MediaPipe body landmarks. Frames are considered usable when a body pose is
  detected with the main upper-body and hip points visible.
- **Basic checks:**
  - **Ready stance / knees.** Median knee angle on low-wrist-motion frames. Around 168° or
    straighter is reported as too straight.
  - **Recovery after a swing.** Hip position about 0.6 s after a wrist-speed peak compared with
    the position just before the swing. A large remaining lateral offset is reported.
  - **Torso rotation.** Change in shoulder-line width at swing peaks compared with ready frames.
    Very little change is reported as “the body almost does not turn”.
  - **Footwork movement.** Lateral hip travel across the recording. Very little travel is
    reported when enough swings were detected.
  - **Visibility.** If too few frames contain a usable pose, the report asks for better framing
    instead of inventing body advice.
- **Swing/try classification:** wrist-speed peaks with an adaptive threshold and a minimum
  separation. “Forehand/backhand” is only an attempt: the faster-moving wrist is taken as the
  racket hand, mirroring is inferred from the left/right wrist ordering, and the wrist position
  at the swing peak is compared with the body centre. Counts are shown as preliminary. There is
  no ball or racket detection, so this is not a reliable stroke classifier yet.
- **Findings:** at most three of the basic checks are shown per report. When several recordings
  trigger the same check, the text says in how many of the recordings it occurred and the
  strongest example supplies the clip. Findings are ordered visibility → knees → recovery →
  torso → footwork.
- **Video fragments:** each mechanical finding stores a roughly seven-second source interval
  around the worst-frame evidence. The fragment player uses the original MP4 and draws the
  MediaPipe skeleton on the selected half. It is not a newly encoded video file. The clips are
  explanatory playback ranges inside the app; this version does not export separate annotated
  MP4s.

## Storage and privacy

- Set membership is stored locally in `filesDir/coach_sets.json`.
- Reports, including the pose samples needed for the evidence clip, are stored locally in
  `filesDir/coach_reports/`.
- Video files stay in `Movies/TableTennis` and are read through MediaStore.
- Analysis runs entirely on the phone. The app does not upload anything.
- The app has no `INTERNET` permission. MediaPipe's merged manifest contributes `INTERNET`, so
  the app manifest explicitly removes it. Media3 still contributes `ACCESS_NETWORK_STATE`, but
  the app has no network code. `CAMERA` and `RECORD_AUDIO` remain for the recorder.

## Limits and what still needs a device check

- The thresholds are initial engineering values. They have not been tuned on the owner's net-
  center footage; the split-screen player may be small in the frame, and the table/net/mount may
  hide landmarks.
- 2D pose from a single frontal view cannot measure weight transfer, racket angle, spin, ball
  placement or true 3D joint motion. The two cameras are not a calibrated stereo pair, so the app
  does not combine them and does not report 3D biomechanics.
- `forehand/backhand` counts are preliminary and will be wrong for some serves and unusual arm
  motions. They should be checked against the actual play before being used for coaching.
- Analysis processes approximately ten frames per second and runs offline; a long set can take
  noticeable time and battery. Speed, heat, detection rate and memory on the OnePlus 10 Pro 5G
  have not yet been measured.
- The skeleton overlay depends on the composition crop and video display. Its alignment and the
  left/right player mapping must be checked on a real saved file, in portrait and landscape.
- This is not medical or professional coaching advice. It is a small set of simple, visible
  cues for recreational play.

## Field checks for this phase

1. Install v0.3.0 over v0.2.3. Confirm the recorder and **Play last** still work.
2. Record 30–60 seconds in the normal net-center setup with both players visible.
3. Open **Наборы**; confirm the recording is in the automatic date session. Create a manual set
   (for example `Иван`), add the same recording, and check that it can be in both sets.
4. Open the set, choose the player on the left, tap **Анализировать**.
5. Check that progress is shown, that the report stays short, and that the skeleton is on the
   selected player and moves with the video in **Смотреть фрагмент**.
6. Repeat for the right player.
7. Note the processing time, any failure to recognize the player, whether the table hides the
   legs, and whether the forehand/backhand counts look plausible against the actual recording.
8. If possible, report the app's Details text and one short test clip (not required for the
   normal installation).

## References

- [MediaPipe Pose Landmarker for Android](https://developers.google.com/mediapipe/solutions/vision/pose_landmarker/android)
- [MediaPipe pose models](https://developers.google.com/mediapipe/solutions/vision/pose_landmarker#models)
- [MediaPipe Tasks Vision](https://maven.google.com/web/index.html#com.google.mediapipe:tasks-vision)
- [Research note on analysis libraries](FUTURE_ANALYSIS_LIBRARIES.md)
