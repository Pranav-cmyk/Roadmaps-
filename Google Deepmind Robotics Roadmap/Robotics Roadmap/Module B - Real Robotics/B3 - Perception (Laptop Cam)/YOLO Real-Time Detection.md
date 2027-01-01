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

> [!check]- Solution — Ex 1
> ```bash
> pip install ultralytics opencv-python
> ```
> `yolo_live.py`:
> ```python
> import time
> import cv2
> import torch
> from ultralytics import YOLO
>
> device = "cuda:0" if torch.cuda.is_available() else "cpu"
> det_model, pose_model = YOLO("yolo11n.pt"), YOLO("yolo11n-pose.pt")
> cap, t_prev, frame_i = cv2.VideoCapture(0), time.perf_counter(), 0
>
> while cap.isOpened():
>     ok, frame = cap.read()
>     if not ok:
>         break
>     t0 = time.perf_counter()
>     det_res = det_model.predict(frame, device=device, imgsz=640, verbose=False)[0]
>     pose_res = pose_model.predict(frame, device=device, imgsz=640, verbose=False)[0]
>     infer_ms = (time.perf_counter() - t0) * 1e3
>     vis = det_res.plot()
>     if pose_res.keypoints is not None:
>         for person_kpts in pose_res.keypoints.xy.cpu().numpy():
>             for x, y in person_kpts:
>                 if x > 0 and y > 0:
>                     cv2.circle(vis, (int(x), int(y)), 3, (0, 255, 255), -1)
>     now = time.perf_counter()
>     fps, t_prev = 1.0 / max(now - t_prev, 1e-6), now
>     cv2.putText(vis, f"{device} | {fps:.1f} FPS | {infer_ms:.1f} ms",
>                 (12, 30), cv2.FONT_HERSHEY_SIMPLEX, 0.75, (0, 255, 0), 2)
>     if frame_i % 30 == 0:
>         print(f"frame={frame_i:4d}  fps={fps:5.1f}  infer={infer_ms:5.1f} ms  dets={len(det_res.boxes)}")
>     frame_i += 1
>     cv2.imshow("YOLO11n Det + Pose (q to quit)", vis)
>     if cv2.waitKey(1) & 0xFF == ord("q"):
>         break
> cap.release()
> cv2.destroyAllWindows()
> ```
> **Expected:** RTX 4060 `det + pose` ~`10–25 ms` total (capped by 30 FPS webcam; first frame slower from CUDA warmup).

---

### Day 2 (~40 min) — ONNX & Edge Bench

- [ ] Watch [Export YOLO to ONNX & TensorRT](https://www.youtube.com/watch?v=KGHYU-MKYeE) *(<= 40 min)*.
- [ ] Focus on `onnxruntime`/`TensorRT`/`NCNN` speedups and how `imgsz` (`640` vs `320`) scales `FLOPs` (total math work).
- [ ] Done when **Ex 2** records PyTorch vs `ONNX` CPU latency.

> **Why it matters:** Real robots rarely carry a gaming GPU. Exporting to `ONNX` and tuning `imgsz` lets the exact same trained model run fast on a tiny Raspberry Pi 5.

**Try it:**

- [ ] **Ex 2 (Export to ONNX):** Export the model to `ONNX` (`format="onnx"`, portable format) and compare PyTorch vs `ONNX Runtime` speed on **CPU** (prepares directly for your **RPi 5 Edge Track**!).

> [!check]- Solution — Ex 2
> ```bash
> pip install onnx onnxruntime
> ```
> `bench_onnx_cpu.py`:
> ```python
> import time
> import numpy as np
> from ultralytics import YOLO
>
> pt_model = YOLO("yolo11n.pt")
> onnx_path = pt_model.export(format="onnx", imgsz=640, simplify=True)
> onnx_model = YOLO(onnx_path, task="detect")
> dummy = np.random.randint(0, 255, (480, 640, 3), dtype=np.uint8)
>
> def bench(model, name, n_warmup=5, n_runs=30):
>     for _ in range(n_warmup):
>         model.predict(dummy, device="cpu", imgsz=640, verbose=False)
>     times = []
>     for _ in range(n_runs):
>         t0 = time.perf_counter()
>         model.predict(dummy, device="cpu", imgsz=640, verbose=False)
>         times.append((time.perf_counter() - t0) * 1e3)
>     arr = np.array(times)
>     print(f"{name:10s} | mean={arr.mean():6.1f} ms  p95={np.percentile(arr, 95):6.1f} ms  FPS={1000/arr.mean():5.1f}")
>     return arr.mean()
>
> t_pt, t_ox = bench(pt_model, "PyTorch"), bench(onnx_model, "ONNX-CPU")
> print(f"Speedup: {t_pt / t_ox:.2f}x")
> ```
> **Expected:** ONNX ~1.5×–3× faster on CPU (bigger on RPi 5); `imgsz=320` cuts latency ~3× more.

---

### Day 3 (~35 min) — ROS 2 Perception Node

- [ ] Wrap your detector in a `ROS 2` node (**Ex 3**).
- [ ] Focus on sending compact detection JSON messages instead of heavy raw video over Wi-Fi / Pi.
- [ ] Done when `/perception/detections` appears live in Foxglove or Rerun.

> **Why it matters:** Splitting perception into a `ROS 2` topic decouples your camera from your controller — any planner or visualizer can subscribe without touching your YOLO code.

**Try it:**

- [ ] **Ex 3 (Publish to ROS 2):** Wrap detections inside a `ROS 2` node publishing bounding-box centers + class labels and view them in Rerun/Foxglove.

> [!check]- Solution — Ex 3
> `yolo_ros2_pub.py`:
> ```python
> import json
> import cv2
> import rclpy
> from rclpy.node import Node
> from std_msgs.msg import String
> from sensor_msgs.msg import Image
> from ultralytics import YOLO
>
> class YoloDetectorNode(Node):
>     def __init__(self):
>         super().__init__("yolo_detector_node")
>         self.det_pub = self.create_publisher(String, "/perception/detections", 10)
>         self.img_pub = self.create_publisher(Image, "/perception/debug_image", 10)
>         self.model = YOLO("yolo11n.pt")
>         self.cap = cv2.VideoCapture(0)
>         self.timer = self.create_timer(1.0 / 15.0, self.tick)
>     def tick(self):
>         ok, frame = self.cap.read()
>         if not ok:
>             return
>         res = self.model.predict(frame, imgsz=640, conf=0.4, verbose=False)[0]
>         dets = []
>         for box in res.boxes:
>             x1, y1, x2, y2 = box.xyxy[0].tolist()
>             dets.append({
>                 "label": res.names[int(box.cls[0].item())],
>                 "conf": round(float(box.conf[0].item()), 3),
>                 "cx": round(0.5 * (x1 + x2), 1),
>                 "cy": round(0.5 * (y1 + y2), 1),
>             })
>         msg = String()
>         msg.data = json.dumps(dets)
>         self.det_pub.publish(msg)
>         vis_rgb = cv2.cvtColor(res.plot(), cv2.COLOR_BGR2RGB)
>         img_msg = Image()
>         img_msg.header.stamp = self.get_clock().now().to_msg()
>         img_msg.header.frame_id = "camera_optical_frame"
>         img_msg.height, img_msg.width = vis_rgb.shape[:2]
>         img_msg.encoding = "rgb8"
>         img_msg.step = vis_rgb.shape[1] * 3
>         img_msg.data = vis_rgb.tobytes()
>         self.img_pub.publish(img_msg)
>     def destroy_node(self):
>         self.cap.release()
>         super().destroy_node()
>
> def main():
>     rclpy.init()
>     node = YoloDetectorNode()
>     try:
>         rclpy.spin(node)
>     except KeyboardInterrupt:
>         pass
>     finally:
>         node.destroy_node()
>         rclpy.shutdown()
>
> if __name__ == "__main__":
>     main()
> ```
> ```bash
> source /opt/ros/jazzy/setup.bash
> python3 yolo_ros2_pub.py                                          # Terminal A
> ros2 topic echo /perception/detections                            # Terminal B
> ros2 launch foxglove_bridge foxglove_bridge_launch.xml port:=8765 # Terminal C
> ```
> **Expected:** Live JSON arrays (`label`, `conf`, `cx`, `cy`) + annotated stream in Foxglove.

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
