# YOLO Real-Time Detection — Solutions
*Back to note: [[YOLO Real-Time Detection]] · Rule: spend 30 min first, then close this file and rewrite from memory.*

## Solution — Ex 1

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


## Solution — Ex 2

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


## Solution — Ex 3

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

