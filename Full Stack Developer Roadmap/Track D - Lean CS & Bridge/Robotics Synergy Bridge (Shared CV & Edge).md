# Robotics Synergy Bridge (Shared CV & Edge)

Every hour you spend on **Gaurav's Startup vision & edge stack** directly accelerates your **Google DeepMind Robotics** portfolio — link straight across both canvases instead of doing duplicate work!

| What You Build for Gaurav's Startup | Exact Double-Count in `Roboticist.canvas` |
|---|---|
| `C1.2` OpenCV webcam / RTSP + YOLO + Tracking | **B3 · Perception** (`OpenCV & Camera Calibration`, `YOLO Real-Time Detection`) |
| `C2.1` ONNX export + latency profiling on RPi 5 | **B6 · RPi 5 Edge Track** (`ARM64 Edge Vision Benchmarking`) |
| `C1.6` / `C2.4` Docker + network isolation + telemetry | **B6 · RPi 5 Edge Track** (`Headless RPi 5 ROS 2 Setup`, `Real-Time Telemetry & Logging`) |
| `C3.2` Camera calibration + SAM 2 geometry | **B3 · Perception** (`Vision Foundation Models & Depth`) |
| FastAPI + Typed Schemas + C++ loop habits | **B1 · ROS 2 & Systems** (`Modern C++ & CMake for Robotics`) |

**Read / clone:** Open [`Roboticist.canvas`](../../Google%20Deepmind%20Robotics%20Roadmap/Roboticist.canvas) · [[02. Capstone Progression (Sim to Humanoid)]]

### Daily milestones

- [ ] **Day 1 (~45 min) — One Vision Pipeline, Two Careers:** Watch frame-capture/drawing basics in Kevin Wood's [OpenCV Python Course (3h 26m)](https://www.youtube.com/watch?v=TMqH2fYhxh0) (~15 min) + dataset/training workflow in [Train YOLOv10 on Custom Dataset](https://www.youtube.com/watch?v=PD3r4EyE8Pk) (~15 min) + ONNX export/inference in [Export YOLO to ONNX & TensorRT](https://www.youtube.com/watch?v=KGHYU-MKYeE) (~15 min). Bookmark [Segment Videos Using SAM 2 + Python](https://www.youtube.com/watch?v=E0dErcGdyhU) for C3.2 / B3.
	- **Learn specifically:** Keeping the detector class **framework-agnostic** (`detect(frame_bgr) -> list[Detection]`) so the exact same Python module runs inside FastAPI/RTSP workers AND a ROS 2 node.
	- **Done when:** You create your shared `vision-benchmarks.md` table (**Ex 1**).
- [ ] **Day 2 (~40 min) — One Edge Box (RPi 5), Two Careers:** Watch [Install ROS 2 Jazzy on Raspberry Pi 5](https://www.youtube.com/watch?v=Vl9tkUv7Y7o) (~15 min) + topic pub/sub basics in Kevin Wood's [Learn ROS 2: Beginner to Advanced (2h 37m)](https://www.youtube.com/watch?v=HJAE5Pk8Nyw) (~15 min) + ARM64 container note in [Docker — Full DevOps Course (freeCodeCamp)](https://www.youtube.com/watch?v=rjjES5IsPdg) (~10 min).
	- **Learn specifically:** Publishing pure `Detection` dataclasses into ROS 2 topics (`sensor_msgs/Image` → `vision_msgs/Detection2DArray` or JSON string) without duplicating model loading or post-processing code.
	- **Done when:** You wrap your shared `PPEDetector` class inside a minimal ROS 2 node (**Ex 2**).

### Try it

- [ ] Keep **one shared `vision-benchmarks.md`** recording every FPS/latency run on your Lenovo LOQ RTX 4060 and Raspberry Pi 5 — reuse those numbers in *both* Gaurav's hardware spec AND your `robotics-portfolio` README!

> [!check]- Solution — Ex 1 (Shared `vision-benchmarks.md` Template + Timing Helper)
> **File: `~/dev/shared-benchmarks/vision-benchmarks.md`**
> ```markdown
> # Shared Vision Benchmarks (Con-Fin-Ops Edge + Robotics B3/B6)
>
> | Date | Device | Model & Format | Input Size | Preprocess (ms) | Inference (ms) | Total (ms) | FPS | Peak RAM / VRAM | Notes |
> |---|---|---|---|---|---|---|---|---|---|
> | 2026-12-26 | Lenovo LOQ RTX 4060 | YOLOv10n (FP16 TensorRT) | 640×640 | _fill_ | _fill_ | _fill_ | _fill_ | _fill_ | Baseline GPU |
> | 2026-12-26 | RPi 5 (8GB, ARM64) | YOLOv10n (ONNX INT8/FP32) | 640×640 | _fill_ | _fill_ | _fill_ | _fill_ | _fill_ | Target ≤300 ms |
> ```
> **Drop-in Python timer (`bench_detector.py`) — run on both RTX 4060 and RPi 5:**
> ```python
> import time
> import numpy as np
>
> def benchmark_detector(detector, frames: int = 100, warmup: int = 10, size: tuple[int, int] = (640, 640)):
>     dummy = np.zeros((size[1], size[0], 3), dtype=np.uint8)
>     for _ in range(warmup):
>         detector.detect(dummy)
>
>     latencies_ms = []
>     for _ in range(frames):
>         t0 = time.perf_counter()
>         detector.detect(dummy)
>         latencies_ms.append((time.perf_counter() - t0) * 1000.0)
>
>     arr = np.array(latencies_ms)
>     p50, p95 = float(np.percentile(arr, 50)), float(np.percentile(arr, 95))
>     print(f"p50={p50:.1f} ms | p95={p95:.1f} ms | mean_FPS={1000.0 / arr.mean():.1f}")
> ```
> **Why `p95` beats average FPS:** Gaurav's ~300 ms alert SLA depends on tail latency, not lucky best-case frames!

- [ ] When you wrap YOLO in a ROS 2 node for Robotics B3, reuse the exact detector class you wrote for Gaurav's `C1.2` PPE pipeline.

> [!check]- Solution — Ex 2 (Framework-Agnostic `PPEDetector` + Thin ROS 2 Wrapper)
> **1. Shared core (`shared_vision/detector.py`) — zero FastAPI, zero ROS 2 imports!**
> ```python
> from dataclasses import dataclass
> import numpy as np
>
> @dataclass(frozen=True)
> class Detection:
>     label: str          # e.g. "no_helmet" | "no_vest" | "person"
>     confidence: float
>     bbox_xyxy: tuple[int, int, int, int]
>
> class PPEDetector:
>     def __init__(self, weights_path: str, conf_thresh: float = 0.45):
>         from ultralytics import YOLO  # Swap with onnxruntime.InferenceSession for pure ARM64 edge
>         self.model = YOLO(weights_path)
>         self.conf_thresh = conf_thresh
>
>     def detect(self, frame_bgr: np.ndarray) -> list[Detection]:
>         results = self.model.predict(frame_bgr, conf=self.conf_thresh, verbose=False)
>         out: list[Detection] = []
>         for r in results:
>             names = r.names
>             for box in r.boxes:
>                 x1, y1, x2, y2 = (int(v) for v in box.xyxy[0].tolist())
>                 out.append(
>                     Detection(
>                         label=names[int(box.cls[0])],
>                         confidence=float(box.conf[0]),
>                         bbox_xyxy=(x1, y1, x2, y2),
>                     )
>                 )
>         return out
> ```
> **2. Thin ROS 2 Jazzy node (`robotics_b3/ppe_node.py`) — reuses `PPEDetector` directly:**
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
>         weights = self.declare_parameter("weights_path", "yolov10n.onnx").value
>         self.detector = PPEDetector(weights)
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
> **Same core, two apps:** Gaurav's `C1.2` FastAPI/RTSP worker calls `PPEDetector.detect(frame)` directly, while Robotics B3 wraps it in 25 lines of ROS 2!

---

← [[DSA Interview Track (Lean)]]  |  **Loop back:** [[00. Parallel Execution Hub (SCARF + Gaurav + Robotics)]] — Keep all three tracks moving together every week.
