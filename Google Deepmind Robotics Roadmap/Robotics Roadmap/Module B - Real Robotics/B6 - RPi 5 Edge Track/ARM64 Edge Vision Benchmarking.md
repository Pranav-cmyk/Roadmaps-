# ARM64 Edge Vision Benchmarking (RPi 5)

Big GPUs don't fit on every battery-powered robot. Knowing how to **quantize (FP32 → FP16/INT8), export to ONNX, and profile ARM64 CPU inference** makes you stand out for deployment/systems roles at Figure & DeepMind.

### Latency Budget Math

If your vision detector takes **200 ms** on RPi 5 CPU, your robot can only react at **5 Hz** (blind for 0.2 s!). Shrink input resolution (`640 → 320`) and quantize (`FP32 → INT8`), and latency drops to ~35–50 ms (**20–28 Hz**) — suddenly reactive!

**Read / clone:** [OpenCV (`opencv/opencv`)](https://github.com/opencv/opencv) · [Ultralytics YOLO Docs](https://docs.ultralytics.com/quickstart)

### Watch & learn

1. **ONNX & TensorRT Optimization:** Follow [Export Ultralytics YOLO to ONNX, TensorRT & CoreML](https://www.youtube.com/watch?v=KGHYU-MKYeE) and [Choose the Best YOLO Deployment Format](https://www.youtube.com/watch?v=QkCsj2SvZc4).
2. **GPU/Edge Speedup Deep Dive:** Watch [An Introduction to TensorRT Optimization](https://www.youtube.com/watch?v=RlOhKCEyLOw) — these exact benchmarks directly size the hardware in **Gaurav's Track C2.1**!

### Try it

- [ ] **Ex 1 (Transfer & Run):** Copy a short webcam video from your LOQ to the RPi 5 via `scp`. Run OpenCV optical flow or ArUco detection on the Pi and measure FPS.
- [ ] **Ex 2 (Model Benchmark Table):** Benchmark your ONNX nano YOLO model at `imgsz=640`, `imgsz=320`, and `INT8` (if supported) on the RPi 5 CPU. Record: *Model Size (MB)*, *Latency (ms)*, *FPS*, and *CPU Temp (°C)*.
- [ ] **Ex 3 (Write It Up):** Add that clean benchmark table to your `robotics-portfolio` GitHub README — hiring managers love real measured numbers!

---

← [[Distributed LOQ-to-RPi5 Bridge]]  |  **Next:** [[Real-Time Telemetry & Logging]] — Stream live system health, video, and black-box bags back to your desk.
