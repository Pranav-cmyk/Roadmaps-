# YOLO Real-Time Detection & Tracking

*1-Week Module · Module B3 (Perception — Laptop Cam) · Goal: Run real-time object/pose detection, export to ONNX, and publish ROS 2 detections*

## 1. Introduction

Robots need semantic perception — knowing *what* is in front of them (*"cup", "hand", "person"*) and *where* it is — at **30+ FPS** with very low delay (**latency**).

**How this builds toward Sim → Humanoid:** Real-time detection feeds target labels and positions directly to robot planners and safety monitors, while exporting to `ONNX` prepares the exact same pipeline for onboard edge computers like a **Raspberry Pi 5**. Know the three modes:

- **Detection:** Single-frame boxes (no cross-frame ID).
- **Tracking:** Persistent IDs + velocity via Kalman/BoT-SORT (filters that link detections over time).
- **Pose:** 17 skeleton keypoints (joint dots) for handover & human-video imitation.

**Read / clone:** [Ultralytics YOLO (`ultralytics/ultralytics`)](https://github.com/ultralytics/ultralytics) · [Ultralytics Quickstart Docs](https://docs.ultralytics.com/quickstart)

---

## 2. Quickstart — Jump Straight to What We're Building

Install Ultralytics and run a 3-line detection smoke test on your webcam:

```bash
pip install ultralytics opencv-python
python3 -c "from ultralytics import YOLO; r=YOLO('yolo11n.pt').predict(source=0, imgsz=640, stream=True, verbose=False); print('First frame dets:', len(next(r).boxes))"
```

**Expected output:** `First frame dets: 1` (live detection count from `/dev/video0`!).

---

## 3. Daily Milestones (1-Week Module)

### Day 1 (~40 min) — Detection, Pose & Tracking

- [ ] Skim [YOLOv10 Custom](https://www.youtube.com/watch?v=PD3r4EyE8Pk) & [YOLOv9 PPE](https://www.youtube.com/watch?v=p6I-0EXU0ec) *(<= 15 min each)*; watch [YOLO Counting + Supervision](https://www.youtube.com/watch?v=-K_e8XtZ3GU) *(<= 25 min)*.
- [ ] Focus on `det` vs `track` vs `pose`, plus `conf` (confidence) and `IoU` (box overlap) thresholds used by `NMS` (duplicate-box cleanup) and measured by `mAP` (accuracy score).
- [ ] Done when **Ex 1** logs steady `FPS` and `ms` latency on your RTX 4060.

> **Why it matters:** Choosing the right output mode — single boxes, persistent IDs, or body keypoints — determines whether your robot can just spot a mug or safely hand something to a moving human.

**Try it:**

- [ ] **Ex 1 (Live Webcam Inference):** Run a lightweight `YOLO` nano model (`det` + `pose` — boxes plus skeleton keypoints) on your LOQ RTX 4060 via webcam and log `FPS` (frames/sec) and inference `ms` (delay).

> **Solution (Solution — Ex 1):** [[YOLO Real-Time Detection — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

---

### Day 2 (~40 min) — ONNX & Edge Bench

- [ ] Watch [Export YOLO to ONNX & TensorRT](https://www.youtube.com/watch?v=KGHYU-MKYeE) *(<= 40 min)*.
- [ ] Focus on `onnxruntime`/`TensorRT`/`NCNN` speedups and how `imgsz` (`640` vs `320`) scales `FLOPs` (total math work).
- [ ] Done when **Ex 2** records PyTorch vs `ONNX` CPU latency.

> **Why it matters:** Real robots rarely carry a gaming GPU. Exporting to `ONNX` and tuning `imgsz` lets the exact same trained model run fast on a tiny Raspberry Pi 5.

**Try it:**

- [ ] **Ex 2 (Export to ONNX):** Export the model to `ONNX` (`format="onnx"`, portable format) and compare PyTorch vs `ONNX Runtime` speed on **CPU** (prepares directly for your **RPi 5 Edge Track**!).

> **Solution (Solution — Ex 2):** [[YOLO Real-Time Detection — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

---

### Day 3 (~35 min) — ROS 2 Perception Node

- [ ] Wrap your detector in a `ROS 2` node (**Ex 3**).
- [ ] Focus on sending compact detection JSON messages instead of heavy raw video over Wi-Fi / Pi.
- [ ] Done when `/perception/detections` appears live in Foxglove or Rerun.

> **Why it matters:** Splitting perception into a `ROS 2` topic decouples your camera from your controller — any planner or visualizer can subscribe without touching your YOLO code.

**Try it:**

- [ ] **Ex 3 (Publish to ROS 2):** Wrap detections inside a `ROS 2` node publishing bounding-box centers + class labels and view them in Rerun/Foxglove.

> **Solution (Solution — Ex 3):** [[YOLO Real-Time Detection — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

---

## 4. Key Terms Used

| Term / Symbol | Plain-English meaning |
|---|---|
| `YOLO` | "You Only Look Once" — fast neural-network family that finds objects in one single pass |
| `FPS` | Frames Per Second — how many camera images are processed each second (`30+` feels real-time) |
| `Latency` | Delay (in milliseconds, `ms`) from taking a photo to getting the model's answer |
| `Detection (det)` | Finding bounding boxes and labels on a single frame with no memory of previous frames |
| `Tracking (track)` | Linking boxes across frames to keep persistent IDs and velocity (using `Kalman` / `BoT-SORT`) |
| `Kalman` / `BoT-SORT` | Algorithms that smooth noisy boxes and predict where an object will be next frame |
| `Pose` | Detecting skeleton **keypoints** (like shoulders, elbows, wrists) — usually 17 body points |
| `conf` | **Confidence threshold** (`0–1`) — minimum score required to keep a detection |
| `IoU` | **Intersection over Union** — overlap fraction (`0–1`) between two boxes (`1.0` = exact match) |
| `NMS` | **Non-Max Suppression** *(common YOLO step)* — removes duplicate overlapping boxes around the same object |
| `mAP` | **Mean Average Precision** *(common YOLO metric)* — overall accuracy score combining precision and recall |
| `ONNX` | **Open Neural Network Exchange** — portable model format for running outside PyTorch |
| `onnxruntime` / `TensorRT` / `NCNN` | Fast inference engines for CPU (`onnxruntime`), NVIDIA GPUs (`TensorRT`), and edge ARM chips (`NCNN`) |
| `imgsz` | Input image size fed into YOLO (e.g., `640` vs `320` pixels wide) |
| `FLOPs` | Floating-Point Operations — rough count of math work; halving `imgsz` cuts FLOPs by ~4× |
| `CUDA` | NVIDIA's GPU compute platform (`cuda:0` = first GPU) |
| `p95` | 95th-percentile latency — 95% of frames finish faster than this number (catches lag spikes) |
| `ROS 2` | Robot Operating System 2 — messaging middleware linking camera, perception, and control programs (**nodes**) |
| `Topic` | Named live data stream in ROS 2 (e.g., `/perception/detections`) |
| `Foxglove` / `Rerun` | Visual dashboards for inspecting live robot topics, boxes, and images |
| `RPi 5` | Raspberry Pi 5 — tiny low-power computer often mounted directly on a robot |
| `PPE` | Personal Protective Equipment (hard hats, vests — classic custom YOLO dataset example) |
| `BGR` / `RGB` | Blue-Green-Red (OpenCV default) vs Red-Green-Blue (expected by ROS 2 `rgb8` images) |

---

## 5. Next Module

← [[OpenCV & Camera Calibration]]  |  **Next:** [[TAPNet Point Tracking]] — Go finer than bounding boxes by tracking exact surface points through occlusions.
