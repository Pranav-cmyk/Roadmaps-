# ARM64 Edge Vision Benchmarking (RPi 5)

Big GPUs don't fit on every battery-powered robot. Knowing how to **quantize (FP32 → FP16/INT8), export to ONNX, and profile ARM64 CPU inference** makes you stand out for deployment/systems roles at Figure & DeepMind.

### Latency Budget Math

If your vision detector takes **200 ms** on RPi 5 CPU, your robot can only react at **5 Hz** (blind for 0.2 s!). Shrink input resolution (`640 → 320`) and quantize (`FP32 → INT8`), and latency drops to ~35–50 ms (**20–28 Hz**) — suddenly reactive!

**Read / clone:** [OpenCV (`opencv/opencv`)](https://github.com/opencv/opencv) · [Ultralytics YOLO Docs](https://docs.ultralytics.com/quickstart)

### Daily milestones

- [ ] **Day 1 (~35 min) — Export Formats & Quantization Choices:** Watch [Export Ultralytics YOLO to ONNX, TensorRT & CoreML](https://www.youtube.com/watch?v=KGHYU-MKYeE) and [Choose the Best YOLO Deployment Format](https://www.youtube.com/watch?v=QkCsj2SvZc4), skimming [Ultralytics YOLO Docs](https://docs.ultralytics.com/quickstart) and [OpenCV (`opencv/opencv`)](https://github.com/opencv/opencv).
	- **Learn specifically:** Why `FP32 → INT8` and `imgsz=640 → 320` shrink memory bandwidth and unlock 3–5× ARM64 CPU speedups (and what accuracy trade-off to watch).
	- **Done when:** You finish **Ex 1** (OpenCV FPS baseline on the Pi).
- [ ] **Day 2 (~40 min) — Profiling & Portfolio Write-Up:** Watch [An Introduction to TensorRT Optimization](https://www.youtube.com/watch?v=RlOhKCEyLOw) (note which optimization concepts carry over to ONNX Runtime CPU vs Jetson/GPU TensorRT in Track C2.1).
	- **Learn specifically:** Measuring *warmup-excluded* latency (`mean`, `p95`), steady-state FPS, model size on disk, and thermal throttling via `vcgencmd measure_temp`.
	- **Done when:** You finish **Ex 2** (measured ONNX benchmark table) and **Ex 3** (README write-up).

### Try it

- [ ] **Ex 1 (Transfer & Run):** Copy a short webcam video from your LOQ to the RPi 5 via `scp`. Run OpenCV optical flow or ArUco detection on the Pi and measure FPS.

> [!check]- Solution — Ex 1
> Copy your clip from LOQ to RPi 5:
> ```bash
> scp test_clip.mp4 pi@raspberrypi.local:~/vision_bench/
> ```
> Run on RPi 5 (`aruco_fps.py`, using `pip install opencv-python-headless`):
> ```python
> import time
> import cv2
>
> cap = cv2.VideoCapture("test_clip.mp4")
> dictionary = cv2.aruco.getPredefinedDictionary(cv2.aruco.DICT_4X4_50)
> params = cv2.aruco.DetectorParameters()
> detector = cv2.aruco.ArucoDetector(dictionary, params)
>
> n_frames, total_markers = 0, 0
> t0 = time.perf_counter()
> while True:
>     ok, frame = cap.read()
>     if not ok:
>         break
>     gray = cv2.cvtColor(frame, cv2.COLOR_BGR2GRAY)
>     corners, ids, _ = detector.detectMarkers(gray)
>     total_markers += 0 if ids is None else len(ids)
>     n_frames += 1
> elapsed = time.perf_counter() - t0
> cap.release()
>
> print(f"Frames={n_frames} | Elapsed={elapsed:.2f}s | FPS={n_frames/elapsed:.1f} | Avg latency={1000*elapsed/n_frames:.1f} ms | Markers={total_markers}")
> ```
> **Expected output:** At `640×480`, RPi 5 ARM64 CPU easily sustains **25–50+ FPS** for ArUco `DICT_4X4_50` detection (`< 30 ms/frame`).

- [ ] **Ex 2 (Model Benchmark Table):** Benchmark your ONNX nano YOLO model at `imgsz=640`, `imgsz=320`, and `INT8` (if supported) on the RPi 5 CPU. Record: *Model Size (MB)*, *Latency (ms)*, *FPS*, and *CPU Temp (°C)*.

> [!check]- Solution — Ex 2
> Export ONNX variants on your LOQ, then `scp *.onnx` to RPi 5:
> ```bash
> # On LOQ (export FP32 ONNX at 640 and 320, plus dynamic INT8 quantization)
> pip install ultralytics onnxruntime
> yolo export model=yolo11n.pt format=onnx imgsz=640 simplify=True
> mv yolo11n.onnx yolo11n_640_fp32.onnx
> yolo export model=yolo11n.pt format=onnx imgsz=320 simplify=True
> mv yolo11n.onnx yolo11n_320_fp32.onnx
> python -c "
> from onnxruntime.quantization import quantize_dynamic, QuantType
> quantize_dynamic('yolo11n_320_fp32.onnx', 'yolo11n_320_int8.onnx', weight_type=QuantType.QUInt8)
> "
> scp yolo11n_*.onnx pi@raspberrypi.local:~/vision_bench/
> ```
> Benchmark script on RPi 5 (`bench_onnx.py`):
> ```python
> import os, subprocess, time
> import numpy as np
> import onnxruntime as ort
>
> def read_temp_c():
>     try:
>         out = subprocess.check_output(["vcgencmd", "measure_temp"], text=True).strip()
>         return out.replace("temp=", "")
>     except Exception:
>         with open("/sys/class/thermal/thermal_zone0/temp") as f:
>             return f"{int(f.read().strip())/1000:.1f}'C"
>
> models = [
>     ("yolo11n_640_fp32.onnx", 640),
>     ("yolo11n_320_fp32.onnx", 320),
>     ("yolo11n_320_int8.onnx", 320),
> ]
>
> print(f"{'Model':24s} | {'Size(MB)':>8s} | {'Lat(ms)':>8s} | {'p95(ms)':>8s} | {'FPS':>6s} | {'Temp':>7s}")
> for path, imgsz in models:
>     opts = ort.SessionOptions()
>     opts.intra_op_num_threads = 4  # RPi 5 has 4 Cortex-A76 cores
>     sess = ort.InferenceSession(path, opts, providers=["CPUExecutionProvider"])
>     inp_name = sess.get_inputs()[0].name
>     x = np.random.rand(1, 3, imgsz, imgsz).astype(np.float32)
>     for _ in range(5):
>         sess.run(None, {inp_name: x})  # warmup
>     times = []
>     for _ in range(30):
>         t0 = time.perf_counter()
>         sess.run(None, {inp_name: x})
>         times.append((time.perf_counter() - t0) * 1000.0)
>     size_mb = os.path.getsize(path) / (1024 * 1024)
>     mean_ms = float(np.mean(times))
>     p95_ms = float(np.percentile(times, 95))
>     print(f"{path:24s} | {size_mb:8.2f} | {mean_ms:8.1f} | {p95_ms:8.1f} | {1000/mean_ms:6.1f} | {read_temp_c():>7s}")
> ```
> **Expected trend:** Shrinking `640 → 320` cuts latency roughly **3–4×** (pixel count drops 4×!); INT8 shrinks disk size ~`3–4×` and lowers memory bandwidth (compare actual `p95` since ARM64 dynamic vs static QDQ INT8 speed varies by `onnxruntime` build).

- [ ] **Ex 3 (Write It Up):** Add that clean benchmark table to your `robotics-portfolio` GitHub README — hiring managers love real measured numbers!

> [!check]- Solution — Ex 3
> Paste this template into `robotics-portfolio/benchmarks/rpi5_vision.md` (replace `_` with your exact measured output from Ex 2):
> ```markdown
> ## ARM64 Edge Vision Benchmark — Raspberry Pi 5 (CPU)
>
> - **Hardware:** Raspberry Pi 5 (4× Cortex-A76, active cooler / passive heatsink)
> - **Software:** Ubuntu 24.04 ARM64, Python 3.12, `onnxruntime` CPUExecutionProvider (`intra_op_num_threads=4`)
> - **Methodology:** 5 warmup runs + 30 timed inferences on synthetic `(1, 3, H, W)` FP32 input
>
> | Model | Input | Precision | Size (MB) | Mean Latency (ms) | p95 (ms) | FPS | CPU Temp (°C) |
> |---|---|---|---:|---:|---:|---:|---:|
> | `yolo11n` | `640×640` | FP32 | `_` | `_` | `_` | `_` | `_` |
> | `yolo11n` | `320×320` | FP32 | `_` | `_` | `_` | `_` | `_` |
> | `yolo11n` | `320×320` | INT8 | `_` | `_` | `_` | `_` | `_` |
>
> **Takeaway:** Dropping input resolution from `640` to `320` brings the detector inside a `< 50 ms` reactive robotics budget on pure ARM64 CPU with no external NPU/GPU.
> ```

---

← [[Distributed LOQ-to-RPi5 Bridge]]  |  **Next:** [[Real-Time Telemetry & Logging]] — Stream live system health, video, and black-box bags back to your desk.
