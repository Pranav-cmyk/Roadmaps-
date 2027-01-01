# Robotics Synergy Bridge (Shared CV & Edge) — Solutions
*Back to note: [[Robotics Synergy Bridge (Shared CV & Edge)]] · Rule: spend 30 min first, then close this file and rewrite from memory.*

## Solution — Ex 1 (`vision-benchmarks.md` + `bench_detector.py`)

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


## Solution — Ex 2 (`shared_vision/detector.py` + ROS 2 Wrapper)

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

