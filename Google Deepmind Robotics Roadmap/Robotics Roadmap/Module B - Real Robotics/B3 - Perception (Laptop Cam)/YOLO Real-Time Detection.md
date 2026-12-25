# YOLO Real-Time Detection & Tracking

Robots need real-time semantic perception (*"where is the cup, where is the human hand?"*) at **30+ FPS** with tight latency budgets.

### Detection vs Tracking vs Pose

- **Detection:** *"There's a person at box B in frame 10."* (No memory across frames.)
- **Tracking:** *"That's Person #3 moving left at 0.4 m/s."* (Links boxes across frames with Kalman/BoT-SORT.)
- **Pose Estimation:** *"Here are Person #3's 17 skeleton keypoints."* (Huge for human-robot handover & imitation from human video!)

**Read / clone:** [Ultralytics YOLO (`ultralytics/ultralytics`)](https://github.com/ultralytics/ultralytics) · [Ultralytics Quickstart Docs](https://docs.ultralytics.com/quickstart)

### Watch & learn

1. **Custom Training & PPE (Dual-Use for Gaurav's Startup!):** Follow [Train YOLOv10 on Custom Dataset](https://www.youtube.com/watch?v=PD3r4EyE8Pk) and [PPE Detection using YOLOv9](https://www.youtube.com/watch?v=p6I-0EXU0ec).
2. **Tracking & Zone Counting:** Watch [Real-Time Object Counting with YOLO & Supervision](https://www.youtube.com/watch?v=-K_e8XtZ3GU) to add polygon zones and object IDs.
3. **Fast Inference Export:** Watch [Export Ultralytics YOLO to ONNX & TensorRT](https://www.youtube.com/watch?v=KGHYU-MKYeE) before benchmarking on your LOQ and RPi 5.

### Try it — Laptop Webcam + RPi 5 Ready

- [ ] **Ex 1 (Live Webcam Inference):** Run a lightweight YOLO nano model (`det` + `pose`) on your LOQ RTX 4060 via webcam and log FPS and inference ms.
- [ ] **Ex 2 (Export to ONNX):** Export the model to ONNX (`format="onnx"`) and compare PyTorch vs ONNX Runtime speed on **CPU** (prepares directly for your **RPi 5 Edge Track**!).
- [ ] **Ex 3 (Publish to ROS 2):** Wrap detections inside a ROS 2 node publishing bounding-box centers + class labels and view them in Rerun/Foxglove.

---

← [[OpenCV & Camera Calibration]]  |  **Next:** [[TAPNet Point Tracking]] — Go finer than bounding boxes by tracking exact surface points through occlusions.
