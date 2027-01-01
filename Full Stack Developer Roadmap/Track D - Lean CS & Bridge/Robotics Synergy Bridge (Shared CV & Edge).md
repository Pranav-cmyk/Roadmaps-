# Robotics Synergy Bridge (Shared CV & Edge)
*1-Week Module · Track D · Goal: Write one framework-agnostic detector class and reuse it across FastAPI & ROS 2*

---

## 1. Introduction

This bridge lets you double-count **Gaurav's Startup vision & edge** engineering directly into **Google DeepMind Robotics** so you build one clean detector class and reuse it across both web APIs and ROS 2 robots.

| What You Build for Gaurav's Startup | Exact Double-Count in `Roboticist.canvas` |
|---|---|
| `C1.2` OpenCV webcam / RTSP + YOLO + Tracking | **B3 · Perception** (`OpenCV & Camera Calibration`, `YOLO Real-Time Detection`) |
| `C2.1` ONNX export + latency profiling on RPi 5 | **B6 · RPi 5 Edge Track** (`ARM64 Edge Vision Benchmarking`) |
| `C1.6` / `C2.4` Docker + network isolation + telemetry | **B6 · RPi 5 Edge Track** (`Headless RPi 5 ROS 2 Setup`, `Real-Time Telemetry & Logging`) |
| `C3.2` Camera calibration + SAM 2 geometry | **B3 · Perception** (`Vision Foundation Models & Depth`) |
| FastAPI + Typed Schemas + C++ loop habits | **B1 · ROS 2 & Systems** (`Modern C++ & CMake for Robotics`) |

**Read / clone:** Open [`Roboticist.canvas`](../../Google%20Deepmind%20Robotics%20Roadmap/Roboticist.canvas) · [[02. Capstone Progression (Sim to Humanoid)]]

---

## 2. Quickstart — Jump Straight to What We're Building

See the tiny shared `Detection` contract that plugs cleanly into both FastAPI JSON responses and ROS 2 topics:

```python
from dataclasses import asdict, dataclass

@dataclass(frozen=True)
class Detection:
    label: str; confidence: float; bbox_xyxy: tuple[int, int, int, int]

print(asdict(Detection("no_helmet", 0.91, (120, 48, 210, 165))))
```

**Expected output:** `{'label': 'no_helmet', 'confidence': 0.91, 'bbox_xyxy': (120, 48, 210, 165)}`

---

## 3. Daily Milestones (1-Week Module)

> [!tip] Pacing Rule
> Every video session stays **≤ 55 min**. Multi-hour courses below are sliced into short `15 min` parts — stop at the slice marker and resume another week if needed.

### Day 1 (~45 min) — One Vision Pipeline

- [ ] Watch [OpenCV Python Course (3h 26m)](https://www.youtube.com/watch?v=TMqH2fYhxh0) — *Part 1: `0:00–0:15` core frame pipeline* (~15 min).
- [ ] Watch [Train YOLOv10 on Custom Dataset](https://www.youtube.com/watch?v=PD3r4EyE8Pk) (~15 min).
- [ ] Watch [Export YOLO to ONNX & TensorRT](https://www.youtube.com/watch?v=KGHYU-MKYeE) (~15 min; ref: [Segment Videos Using SAM 2 + Python](https://www.youtube.com/watch?v=E0dErcGdyhU)).
- [ ] Keep `detect(frame_bgr) -> list[Detection]` framework-agnostic (zero FastAPI or ROS imports inside the detector).
- [ ] Create `vision-benchmarks.md` (**Ex 1**).

> **Why it matters:** Decoupling the detector from FastAPI and ROS 2 lets you swap hardware (RTX 4060 ↔ RPi 5) or callers without rewriting AI code.

**Try it:**

- [ ] Keep **one shared `vision-benchmarks.md`** recording every FPS / latency (`p50`, `p95`) run on your Lenovo LOQ RTX 4060 and Raspberry Pi 5 — reuse those numbers in *both* Gaurav's hardware spec AND your `robotics-portfolio` README!

> [!check]- Solution — Ex 1 (`vision-benchmarks.md` + `bench_detector.py`)
> ```markdown
> # Shared Vision Benchmarks (Con-Fin-Ops Edge + Robotics B3/B6)
> | Date | Device | Model & Format | Input Size | Preprocess (ms) | Inference (ms) | Total (ms) | FPS | Peak RAM / VRAM | Notes |
> |---|---|---|---|---|---|---|---|---|---|
> | 2026-12-26 | Lenovo LOQ RTX 4060 | YOLOv10n (FP16 TensorRT) | 640×640 | _fill_ | _fill_ | _fill_ | _fill_ | _fill_ | Baseline GPU |
> | 2026-12-26 | RPi 5 (8GB, ARM64) | YOLOv10n (ONNX INT8/FP32) | 640×640 | _fill_ | _fill_ | _fill_ | _fill_ | _fill_ | Target ≤300 ms |
> ```
> ```python
> import time, numpy as np
>
> def benchmark_detector(detector, frames: int = 100, warmup: int = 10, size: tuple[int, int] = (640, 640)):
>     dummy = np.zeros((size[1], size[0], 3), dtype=np.uint8)
>     for _ in range(warmup):
>         detector.detect(dummy)
>     latencies_ms = []
>     for _ in range(frames):
>         t0 = time.perf_counter()
>         detector.detect(dummy)
>         latencies_ms.append((time.perf_counter() - t0) * 1000.0)
>     arr = np.array(latencies_ms)
>     p50, p95 = float(np.percentile(arr, 50)), float(np.percentile(arr, 95))
>     print(f"p50={p50:.1f} ms | p95={p95:.1f} ms | mean_FPS={1000.0 / arr.mean():.1f}")
> ```
> Track `p95` tail latency against Gaurav's ~300 ms alert SLA.

### Day 2 (~40 min) — One Edge Box (RPi 5)

- [ ] Watch [Install ROS 2 Jazzy on Raspberry Pi 5](https://www.youtube.com/watch?v=Vl9tkUv7Y7o) (~15 min).
- [ ] Watch [Learn ROS 2: Beginner to Advanced (2h 37m)](https://www.youtube.com/watch?v=HJAE5Pk8Nyw) — *Part 1: `0:00–0:15` pub/sub (publish/subscribe)* (~15 min).
- [ ] Watch [Docker — Full DevOps Course (freeCodeCamp)](https://www.youtube.com/watch?v=rjjES5IsPdg) — *Part 1: ARM64 (Pi CPU architecture)* (~10 min).
- [ ] Publish `Detection` dataclasses to ROS 2 without duplicating inference code (**Ex 2**).

> **Why it matters:** Tracking `p95` tail latency on ARM64 early tells you immediately whether `YOLOv10n` meets Gaurav's ≤300 ms SLA before buying field boxes.

**Try it:**

- [ ] When you wrap YOLO in a ROS 2 node for Robotics B3, reuse the exact detector class you wrote for Gaurav's `C1.2` PPE (Personal Protective Equipment) pipeline.

> [!check]- Solution — Ex 2 (`shared_vision/detector.py` + ROS 2 Wrapper)
> ```python
> from dataclasses import dataclass
> import numpy as np
>
> @dataclass(frozen=True)
> class Detection:
>     label: str
>     confidence: float
>     bbox_xyxy: tuple[int, int, int, int]
>
> class PPEDetector:
>     def __init__(self, weights_path: str, conf_thresh: float = 0.45):
>         from ultralytics import YOLO
>         self.model = YOLO(weights_path)
>         self.conf_thresh = conf_thresh
>
>     def detect(self, frame_bgr: np.ndarray) -> list[Detection]:
>         results = self.model.predict(frame_bgr, conf=self.conf_thresh, verbose=False)
>         out: list[Detection] = []
>         for r in results:
>             for box in r.boxes:
>                 x1, y1, x2, y2 = (int(v) for v in box.xyxy[0].tolist())
>                 out.append(Detection(
>                     label=r.names[int(box.cls[0])],
>                     confidence=float(box.conf[0]),
>                     bbox_xyxy=(x1, y1, x2, y2),
>                 ))
>         return out
> ```
> ```python
> import json
> from dataclasses import asdict
> import rclpy
> from rclpy.node import Node
> from sensor_msgs.msg import Image
> from std_msgs.msg import String
> from cv_bridge import CvBridge
> from shared_vision.detector import PPEDetector
>
> class PPEDetectorNode(Node):
>     def __init__(self):
>         super().__init__("ppe_detector_node")
>         self.detector = PPEDetector(self.declare_parameter("weights_path", "yolov10n.onnx").value)
>         self.bridge = CvBridge()
>         self.pub = self.create_publisher(String, "/perception/detections", 10)
>         self.create_subscription(Image, "/camera/image_raw", self._on_image, 10)
>
>     def _on_image(self, msg: Image) -> None:
>         frame_bgr = self.bridge.imgmsg_to_cv2(msg, desired_encoding="bgr8")
>         dets = [asdict(d) for d in self.detector.detect(frame_bgr)]
>         out = String()
>         out.data = json.dumps({"stamp_sec": msg.header.stamp.sec, "detections": dets})
>         self.pub.publish(out)
>
> def main(args=None):
>     rclpy.init(args=args)
>     node = PPEDetectorNode()
>     try:
>         rclpy.spin(node)
>     finally:
>         node.destroy_node()
>         rclpy.shutdown()
> ```

---

## 4. Key Terms Used

| Term / Symbol | Plain-English meaning |
|---|---|
| `CV` | Computer Vision — teaching software to interpret camera images |
| `RTSP` | Real-Time Streaming Protocol used by live IP security cameras |
| `OpenCV` (`bgr8`) | Image library storing color frames in Blue-Green-Red 8-bit format |
| `YOLO` / `YOLOv10n` | Fast real-time object detector (`n` = nano, smallest/fastest variant) |
| `PPE` | Personal Protective Equipment (helmets, reflective vests) |
| `ONNX` | Portable model format running fast across CPUs, GPUs, and Raspberry Pi |
| `TensorRT` | NVIDIA optimizer accelerating models on your RTX 4060 GPU |
| `FP16` / `INT8` / `FP32` | Number precision levels (`INT8` smallest/fastest, `FP32` full precision) |
| `SAM 2` | Segment Anything Model 2 — pixel-accurate video/image masking model |
| `ARM64` | CPU architecture used by Raspberry Pi 5 (different from x86 laptops) |
| `RPi 5` / `VRAM` / `RAM` | Raspberry Pi 5 / GPU video memory / system memory |
| `FPS` / `ms` | Frames Per Second / milliseconds per frame |
| `p50` / `p95` | Median latency / worst 5% tail latency (catches slow spikes) |
| `SLA` | Service Level Agreement — target speed limit (here ≤300 ms alerts) |
| `ROS 2` (`Jazzy`) | Robot Operating System 2 (Jazzy release) — pub/sub robot messaging |
| `pub/sub` | Publish/Subscribe — sender posts messages to a topic without knowing listeners |
| `CvBridge` | ROS 2 helper converting `sensor_msgs/Image` into OpenCV numpy arrays |
| `bbox_xyxy` | Bounding box rectangle `(left, top, right, bottom)` pixel coordinates |
| `dataclass` | Lightweight typed Python container holding structured detection records |
| `CMake` | Build tool compiling C++ robotics packages |

---

## 5. Next Module

← [[DSA Interview Track (Lean)]]  |  **Loop back:** [[00. Parallel Execution Hub (SCARF + Gaurav + Robotics)]] — Keep all three tracks moving together every week.
