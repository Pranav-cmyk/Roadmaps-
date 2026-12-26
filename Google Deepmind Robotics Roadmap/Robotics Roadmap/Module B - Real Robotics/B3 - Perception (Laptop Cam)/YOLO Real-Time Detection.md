# YOLO Real-Time Detection & Tracking

Robots need real-time semantic perception (*"where is the cup, where is the human hand?"*) at **30+ FPS** with tight latency budgets.

### Detection vs Tracking vs Pose

- **Detection:** *"There's a person at box B in frame 10."* (No memory across frames.)
- **Tracking:** *"That's Person #3 moving left at 0.4 m/s."* (Links boxes across frames with Kalman/BoT-SORT.)
- **Pose Estimation:** *"Here are Person #3's 17 skeleton keypoints."* (Huge for human-robot handover & imitation from human video!)

**Read / clone:** [Ultralytics YOLO (`ultralytics/ultralytics`)](https://github.com/ultralytics/ultralytics) · [Ultralytics Quickstart Docs](https://docs.ultralytics.com/quickstart)

### Daily milestones

- [ ] **Day 1 (~40 min) — Live Detection, Pose & Tracking:** Skim [Train YOLOv10 on Custom Dataset](https://www.youtube.com/watch?v=PD3r4EyE8Pk) and [PPE Detection using YOLOv9](https://www.youtube.com/watch?v=p6I-0EXU0ec) for dataset/training workflow, then watch [Real-Time Object Counting with YOLO & Supervision](https://www.youtube.com/watch?v=-K_e8XtZ3GU) (focus on persistent tracker IDs and polygon zones).
	- **Learn specifically:** Difference between single-frame bounding boxes (`det`), ID-linked trajectories (`track`), and 17-keypoint skeletons (`pose`), plus how confidence/IoU thresholds trade precision vs recall.
	- **Done when:** You run **Ex 1** and log steady FPS + inference latency in ms on your RTX 4060.
- [ ] **Day 2 (~40 min) — ONNX Export & Edge Benchmarking:** Watch [Export Ultralytics YOLO to ONNX & TensorRT](https://www.youtube.com/watch?v=KGHYU-MKYeE).
	- **Learn specifically:** Why removing PyTorch dispatch overhead via `onnxruntime` (or TensorRT on LOQ / NCNN on RPi 5) cuts CPU latency sharply, and how `imgsz=640` vs `320` scales FLOPs quadratically.
	- **Done when:** You complete **Ex 2** and record PyTorch vs ONNX CPU latency side-by-side.
- [ ] **Day 3 (~35 min) — ROS 2 Perception Node:** Wrap your live detector inside a ROS 2 Jazzy node publishing compact structured detections (**Ex 3**).
	- **Learn specifically:** Why publishing `(class, score, u_center, v_center)` strings/arrays or `vision_msgs/Detection2DArray` saves huge bandwidth compared to raw images across Wi-Fi/Pi links.
	- **Done when:** You run **Ex 3** and see live detections streaming on `/perception/detections` and visible in Foxglove/Rerun.

### Try it — Laptop Webcam + RPi 5 Ready

- [ ] **Ex 1 (Live Webcam Inference):** Run a lightweight YOLO nano model (`det` + `pose`) on your LOQ RTX 4060 via webcam and log FPS and inference ms.

> [!check]- Solution — Ex 1
> ```bash
> pip install ultralytics opencv-python
> ```
> Save as `yolo_live.py`:
> ```python
> import time
> import cv2
> import torch
> from ultralytics import YOLO
>
> device = "cuda:0" if torch.cuda.is_available() else "cpu"
> det_model = YOLO("yolo11n.pt")
> pose_model = YOLO("yolo11n-pose.pt")
>
> cap = cv2.VideoCapture(0)
> t_prev = time.perf_counter()
> frame_i = 0
>
> while cap.isOpened():
>     ok, frame = cap.read()
>     if not ok:
>         break
>     t0 = time.perf_counter()
>     det_res = det_model.predict(frame, device=device, imgsz=640, verbose=False)[0]
>     pose_res = pose_model.predict(frame, device=device, imgsz=640, verbose=False)[0]
>     infer_ms = (time.perf_counter() - t0) * 1e3
>
>     vis = det_res.plot()
>     if pose_res.keypoints is not None:
>         for person_kpts in pose_res.keypoints.xy.cpu().numpy():
>             for x, y in person_kpts:
>                 if x > 0 and y > 0:
>                     cv2.circle(vis, (int(x), int(y)), 3, (0, 255, 255), -1)
>
>     now = time.perf_counter()
>     fps = 1.0 / max(now - t_prev, 1e-6)
>     t_prev = now
>     cv2.putText(vis, f"{device} | {fps:.1f} FPS | infer={infer_ms:.1f} ms",
>                 (12, 30), cv2.FONT_HERSHEY_SIMPLEX, 0.75, (0, 255, 0), 2)
>     if frame_i % 30 == 0:
>         print(f"frame={frame_i:4d}  device={device}  fps={fps:5.1f}  infer={infer_ms:5.1f} ms  dets={len(det_res.boxes)}")
>     frame_i += 1
>
>     cv2.imshow("YOLO11n Det + Pose (q to quit)", vis)
>     if cv2.waitKey(1) & 0xFF == ord("q"):
>         break
>
> cap.release()
> cv2.destroyAllWindows()
> ```
> **Expected output:** On an RTX 4060 Laptop GPU, combined `det + pose` typically runs around `~10–25 ms` total inference (capped by webcam's 30 FPS); first frame is slower due to CUDA warmup.

- [ ] **Ex 2 (Export to ONNX):** Export the model to ONNX (`format="onnx"`) and compare PyTorch vs ONNX Runtime speed on **CPU** (prepares directly for your **RPi 5 Edge Track**!).

> [!check]- Solution — Ex 2
> ```bash
> pip install onnx onnxruntime
> ```
> Save as `bench_onnx_cpu.py`:
> ```python
> import time
> import numpy as np
> from ultralytics import YOLO
>
> # 1) Export once to static-shape ONNX (opset=12+ works cleanly on ORT & RPi 5)
> pt_model = YOLO("yolo11n.pt")
> onnx_path = pt_model.export(format="onnx", imgsz=640, simplify=True)
> print("Exported:", onnx_path)
>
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
> t_pt = bench(pt_model, "PyTorch")
> t_ox = bench(onnx_model, "ONNX-CPU")
> print(f"Speedup: {t_pt / t_ox:.2f}x faster with ONNX Runtime on CPU")
> ```
> **Expected output:** ONNX Runtime typically delivers a **1.5×–3× speedup** over eager PyTorch on CPU (even larger on ARM64 Raspberry Pi 5!). Re-run with `imgsz=320` to see latency drop ~3× more for real-time edge tracking.

- [ ] **Ex 3 (Publish to ROS 2):** Wrap detections inside a ROS 2 node publishing bounding-box centers + class labels and view them in Rerun/Foxglove.

> [!check]- Solution — Ex 3
> Save as `yolo_ros2_pub.py` (works standalone once `/opt/ros/jazzy/setup.bash` is sourced):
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
>         self.timer = self.create_timer(1.0 / 15.0, self.tick)  # 15 Hz
>         self.get_logger().info("YOLO ROS 2 node running on /perception/detections")
>
>     def tick(self):
>         ok, frame = self.cap.read()
>         if not ok:
>             return
>         res = self.model.predict(frame, imgsz=640, conf=0.4, verbose=False)[0]
>         dets = []
>         for box in res.boxes:
>             x1, y1, x2, y2 = box.xyxy[0].tolist()
>             cls_id = int(box.cls[0].item())
>             dets.append({
>                 "label": res.names[cls_id],
>                 "conf": round(float(box.conf[0].item()), 3),
>                 "cx": round(0.5 * (x1 + x2), 1),
>                 "cy": round(0.5 * (y1 + y2), 1),
>             })
>         msg = String()
>         msg.data = json.dumps(dets)
>         self.det_pub.publish(msg)
>
>         # Lightweight RGB debug frame without needing cv_bridge
>         vis_rgb = cv2.cvtColor(res.plot(), cv2.COLOR_BGR2RGB)
>         img_msg = Image()
>         img_msg.header.stamp = self.get_clock().now().to_msg()
>         img_msg.header.frame_id = "camera_optical_frame"
>         img_msg.height, img_msg.width = vis_rgb.shape[:2]
>         img_msg.encoding = "rgb8"
>         img_msg.step = vis_rgb.shape[1] * 3
>         img_msg.data = vis_rgb.tobytes()
>         self.img_pub.publish(img_msg)
>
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
> Run and inspect in Foxglove:
> ```bash
> source /opt/ros/jazzy/setup.bash
> # Terminal A:
> python3 yolo_ros2_pub.py
> # Terminal B:
> ros2 topic echo /perception/detections
> # Terminal C (view /perception/debug_image in Foxglove Image panel!):
> ros2 launch foxglove_bridge foxglove_bridge_launch.xml port:=8765
> ```
> **Expected output:** Terminal B prints live JSON arrays like `[{"label": "cup", "conf": 0.872, "cx": 312.5, "cy": 241.0}]`, and Foxglove displays the annotated live feed!

---

← [[OpenCV & Camera Calibration]]  |  **Next:** [[TAPNet Point Tracking]] — Go finer than bounding boxes by tracking exact surface points through occlusions.
