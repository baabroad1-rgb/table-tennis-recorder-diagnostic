# Analysis — library options (research note)

Status: **first prototype implemented in v0.3.0.** The recorder MVP originally deferred analysis
while this note was written. The owner later authorized a shallow amateur-coach phase; v0.3.0
now uses MediaPipe Tasks Vision Pose Landmarker Lite offline for selected-player pose
estimation, simple movement checks and an evidence skeleton. The stroke classifier is only a
preliminary wrist-motion heuristic; there is still no trained table-tennis stroke model. See
`docs/AMATEUR_COACH.md` for the implemented scope; this note remains the background comparison
of alternatives.

## Constraints

- Target: OnePlus 10 Pro 5G (Snapdragon 8 Gen 1, Adreno 730), Android, Kotlin.
- Offline, on-device; no `INTERNET`, no cloud inference, no uploads.
- Input is the finalized split-screen MP4 from the recorder, not raw per-camera streams.
- Two cameras face opposite players, so the two views are not a calibrated stereo pair. True
  3D reconstruction from these two views is not a realistic first goal.
- At a 1080p composite, each half is approximately 960×540 in landscape (before any
  rotation/letterboxing), so the players can be small. Landmark quality on that resolution must
  be measured before choosing an advanced model.

## Recommended starting point

**MediaPipe Tasks Vision — Pose Landmarker for Android.** It is the most direct fit for this
project: official Android support, bundled/offline model, 33 pose landmarks, world landmarks,
tracking and GPU support. The specification already names it as the first candidate. It returns
keypoints, not strokes or coaching conclusions; a temporal classifier is still needed for
stroke/event analysis.

- [Pose Landmarker — official Android guide](https://developers.google.com/edge/mediapipe/solutions/vision/pose_landmarker)
- License: open-source Apache-2.0 project; verify the redistribution terms of the specific
  `.task` model bundle before shipping.

## Main alternatives

| Tool | What it gives | Android/offline | Notes |
|---|---|---|---|
| **MediaPipe Pose Landmarker** | 33 landmarks (2D + world landmarks), visibility/presence, optional tracking | Official Android Tasks Vision, bundled model, GPU/CPU | Best default; lite/full/heavy variants; good benchmark candidate on this phone |
| **ML Kit Pose Detection** | 33 landmarks; base and accurate SDKs; stream/single-image modes | Bundled, fully offline; Android/iOS | Beta, with no SLA or deprecation policy; app-size impact reported as about 10–13 MB; simpler but less future-proof |
| **RTMPose (MMPose)** | 17 COCO keypoints, high real-time accuracy; top-down pipeline | Model is convertible to LiteRT/ONNX; a community LiteRT model exists | Apache-2.0 MMPose; needs person detection/crop and Android integration; benchmark if MediaPipe misses keypoints |
| **YOLOv8/YOLO11-pose (Ultralytics)** | Single-stage pose, multi-person, easy custom training | Export to ONNX/LiteRT/NCNN | Default AGPL-3.0 license; commercial license required for closed-source/commercial use; not the first choice |
| **MoveNet (LiteRT/TFLite)** | Lightweight 17-keypoint models | On-device TFLite/LiteRT | Older baseline; useful only if MediaPipe is insufficient or a very small TFLite pipeline is required |
| **PaddleDetection / PP-Human** | Detection + pose + tracking pipeline | Paddle Lite on-device | Apache-2.0, but more integration work than MediaPipe; an optional pipeline alternative |
| **OpenPose** | Full research pose system | Not practical for a phone | Heavy, research/academic licensing concerns; not recommended for Android |

Useful links: [ML Kit Pose Detection](https://developers.google.com/ml-kit/vision/pose-detection/android),
[MMPose/RTMPose](https://github.com/open-mmlab/mmpose/tree/main/projects/rtmpose),
[RTMPose-s LiteRT model](https://huggingface.co/litert-community/RTMPose-s-LiteRT),
[Ultralytics pose docs](https://docs.ultralytics.com/tasks/pose/),
[Ultralytics licensing](https://www.ultralytics.com/license).

## Stroke and movement classification

There is no ready-made library that classifies table-tennis strokes from this camera setup.
The practical route is:

1. Extract pose keypoints per player half and per frame.
2. Build features: normalised joint coordinates, body/hip translation, shoulder/hip rotation,
   elbow/knee angles, wrist speed and acceleration, stance width and footwork features.
3. Segment a stroke around ball contact. Ball tracking (TrackNet-style research models) or
   audio onset analysis could supply the contact time; audio is already recorded.
4. Label a small set of real clips (forehand, backhand, serve, footwork patterns, etc.).
5. Train a small temporal classifier on keypoint windows: 1D-CNN/TCN/GRU/LSTM, or a skeleton
   model such as ST-GCN/PoseC3D using [MMAction2](https://github.com/open-mmlab/mmaction2).
6. Export the classifier to LiteRT or ONNX Runtime Mobile/NCNN and run it offline on the phone.

Datasets and background:

- [Extended OpenTT Games dataset — table-tennis shot types and point outcomes](https://arxiv.org/abs/2512.19327)
  (annotations under CC BY-NC-SA 4.0; useful for research, not a turnkey commercial model).
- [Video-based human pose estimation for table tennis — review](https://link.springer.com/article/10.1007/s00371-026-04731-4)
  covers datasets, methods, failure modes and evaluation for this sport.

## What not to promise yet

- **3D biomechanics:** MediaPipe world landmarks are useful but approximate; a calibrated
  multi-view setup would be required for serious 3D kinematics.
- **Stroke accuracy without labels:** a pretrained pose model does not know what a forehand or a
  serve is. Accuracy depends on the labelled footage from this mount.
- **Real-time performance:** offline analysis of a five-minute recording can be slower than
  real time; benchmark on the OnePlus before setting expectations. The target is a saved-file
  analysis, not necessarily live feedback.

## Suggested proof of concept (first steps implemented in v0.3.0)

1. Take one saved clip.
2. Split it into the front and rear halves, preserving the saved orientation metadata.
3. Run MediaPipe Pose Landmarker over each half offline with GPU and CPU.
4. Measure valid-landmark coverage, failures at the net/table occlusion, throughput and
   thermal/battery behaviour.
5. Only if MediaPipe accuracy is inadequate, compare RTMPose-S LiteRT and a custom
   YOLO-pose model. Do not add cloud services.
