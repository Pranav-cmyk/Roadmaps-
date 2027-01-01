# ARM64 Edge Vision Benchmarking (RPi 5)

*1-Week Module · Module B6 — RPi 5 Edge Track · Goal: Export, quantize (FP32 → INT8), and benchmark vision models on your Raspberry Pi 5 ARM64 CPU inside a `< 50 ms` reactive budget.*

---

## 1. Introduction

Shrinking neural network numbers (**`FP32` → `FP16`/`INT8` quantization**), exporting models to **`ONNX`**, and timing them on an **`ARM64` CPU** like the Raspberry Pi 5 is core robotics deployment engineering. It tells you how fast your robot can actually react before you put it in the real world.

**How this builds toward Sim → Humanoid:** A policy that runs effortlessly on your laptop GPU can stall an onboard ARM64 computer at 5 Hz—leaving your humanoid blind for 200 ms between frames. Learning how to quantize, profile warmup-excluded `mean`/`p95` latency, and log real numbers builds the edge-deployment habit every physical robot requires.

---

## 2. Quickstart — Jump Straight to What We're Building

At **200 ms**, RPi 5 CPU reacts at **5 Hz** (blind for 0.2 s between frames). Dropping input `640 → 320` + **`INT8`** (8-bit quantized weights) cuts latency to ~35–50 ms (**20–28 Hz**). Here is the 1-line FPS math behind your entire benchmark table:

```python
latencies_ms = [41.2, 39.8, 43.0, 40.5]
print(f"Mean={sum(latencies_ms)/len(latencies_ms):.1f} ms | FPS={1000 / (sum(latencies_ms)/len(latencies_ms)):.1f} Hz")
```

*Expected output:* `Mean=41.1 ms | FPS=24.3 Hz` (inside a `< 50 ms` reactive robotics budget).

---

## 3. Daily Milestones (1-Week Module)

**Read / clone:** [OpenCV (`opencv/opencv`)](https://github.com/opencv/opencv) · [Ultralytics YOLO Docs](https://docs.ultralytics.com/quickstart)

#### Day 1 (~35 min) — Export, Quantization & OpenCV Baseline

- [ ] Watch [YOLO to ONNX/TRT/CoreML](https://www.youtube.com/watch?v=KGHYU-MKYeE)
- [ ] Watch [Best YOLO Format](https://www.youtube.com/watch?v=QkCsj2SvZc4)
- [ ] Browse [Ultralytics Docs](https://docs.ultralytics.com/quickstart) and [OpenCV](https://github.com/opencv/opencv)
- [ ] Complete **Ex 1** (OpenCV FPS baseline on Pi)

> **Why it matters:** `FP32 → INT8` and `640 → 320` trade a small accuracy drop for a huge memory-bandwidth and latency speedup—measuring an OpenCV baseline first gives you a real-world ceiling on the Pi.

**Try it:**

- [ ] **Ex 1 (Transfer & Run):** Copy a short webcam video from your LOQ to the RPi 5 via `scp` (SSH file copy). Run OpenCV optical flow or ArUco (square tracking marker) detection on the Pi and measure FPS.

> [!check]- Solution — Ex 1
> ```bash
> scp test_clip.mp4 pi@raspberrypi.local:~/vision_bench/
> ```
> Run on RPi 5 (`pip install opencv-python-headless`):
> ```python
> import time, cv2
>
> cap = cv2.VideoCapture("test_clip.mp4")
> detector = cv2.aruco.ArucoDetector(
>     cv2.aruco.getPredefinedDictionary(cv2.aruco.DICT_4X4_50),
>     cv2.aruco.DetectorParameters(),
> )
> n_frames, total_markers, t0 = 0, 0, time.perf_counter()
> while True:
>     ok, frame = cap.read()
>     if not ok:
>         break
>     _, ids, _ = detector.detectMarkers(cv2.cvtColor(frame, cv2.COLOR_BGR2GRAY))
>     total_markers += 0 if ids is None else len(ids)
>     n_frames += 1
> elapsed = time.perf_counter() - t0
> cap.release()
> print(f"Frames={n_frames} | {elapsed:.2f}s | FPS={n_frames/elapsed:.1f} | Lat={1000*elapsed/n_frames:.1f} ms | Markers={total_markers}")
> ```
> *Expected:* **25–50+ FPS** (`< 30 ms/frame`) at `640×480` on RPi 5 CPU.

#### Day 2 (~40 min) — ONNX Profiling on ARM64 CPU

- [ ] Watch [TensorRT Optimization Intro](https://www.youtube.com/watch?v=RlOhKCEyLOw) (compare ONNX CPU vs GPU TRT)
- [ ] Complete **Ex 2** (ONNX benchmark table with warmup-excluded `mean`/`p95`, FPS, MB, `vcgencmd measure_temp`)

> **Why it matters:** Recording warmup-excluded `mean`/`p95` latency, model size, and CPU temperature proves your vision pipeline fits a `< 50 ms` robotics budget instead of guessing.

**Try it:**

- [ ] **Ex 2 (Model Benchmark Table):** Benchmark your ONNX nano YOLO model at `imgsz=640`, `imgsz=320`, and `INT8` (8-bit quantized, if supported) on the RPi 5 CPU. Record: *Model Size (MB)*, *Latency (ms)*, *FPS*, and *CPU Temp (°C)*.

> [!check]- Solution — Ex 2
> Export on LOQ and copy to Pi:
> ```bash
> pip install ultralytics onnxruntime
> yolo export model=yolo11n.pt format=onnx imgsz=640 simplify=True && mv yolo11n.onnx yolo11n_640_fp32.onnx
> yolo export model=yolo11n.pt format=onnx imgsz=320 simplify=True && mv yolo11n.onnx yolo11n_320_fp32.onnx
> python -c "from onnxruntime.quantization import quantize_dynamic, QuantType; quantize_dynamic('yolo11n_320_fp32.onnx', 'yolo11n_320_int8.onnx', weight_type=QuantType.QUInt8)"
> scp yolo11n_*.onnx pi@raspberrypi.local:~/vision_bench/
> ```
> Run on RPi 5:
> ```python
> import os, subprocess, time
> import numpy as np, onnxruntime as ort
>
> def read_temp_c():
>     try:
>         return subprocess.check_output(["vcgencmd", "measure_temp"], text=True).strip().replace("temp=", "")
>     except Exception:
>         with open("/sys/class/thermal/thermal_zone0/temp") as f:
>             return f"{int(f.read().strip())/1000:.1f}'C"
>
> print(f"{'Model':24s} | {'Size(MB)':>8s} | {'Lat(ms)':>8s} | {'p95(ms)':>8s} | {'FPS':>6s} | {'Temp':>7s}")
> for path, imgsz in [("yolo11n_640_fp32.onnx", 640), ("yolo11n_320_fp32.onnx", 320), ("yolo11n_320_int8.onnx", 320)]:
>     opts = ort.SessionOptions()
>     opts.intra_op_num_threads = 4
>     sess = ort.InferenceSession(path, opts, providers=["CPUExecutionProvider"])
>     inp_name = sess.get_inputs()[0].name
>     x = np.random.rand(1, 3, imgsz, imgsz).astype(np.float32)
>     for _ in range(5):
>         sess.run(None, {inp_name: x})
>     times = []
>     for _ in range(30):
>         t0 = time.perf_counter()
>         sess.run(None, {inp_name: x})
>         times.append((time.perf_counter() - t0) * 1000.0)
>     mean_ms, p95_ms = float(np.mean(times)), float(np.percentile(times, 95))
>     print(f"{path:24s} | {os.path.getsize(path)/(1024*1024):8.2f} | {mean_ms:8.1f} | {p95_ms:8.1f} | {1000/mean_ms:6.1f} | {read_temp_c():>7s}")
> ```
> *Expected:* `640 → 320` cuts latency ~3–4×; INT8 shrinks disk size ~3–4× (compare `p95`).

#### Day 3 (~25 min) — Portfolio Write-Up

- [ ] Complete **Ex 3** (add benchmark write-up to your portfolio README)

> **Why it matters:** Clean measured numbers on real ARM64 hardware immediately stand out in robotics portfolios compared to unbenchmarked tutorials.

**Try it:**

- [ ] **Ex 3 (Write It Up):** Add that clean benchmark table to your `robotics-portfolio` GitHub README — hiring managers love real measured numbers!

> [!check]- Solution — Ex 3
> Paste into `robotics-portfolio/benchmarks/rpi5_vision.md` with measured values:
> ```markdown
> ## ARM64 Edge Vision Benchmark — Raspberry Pi 5 (CPU)
> - **Hardware:** RPi 5 (4× Cortex-A76) · **Software:** Ubuntu 24.04 ARM64, Python 3.12, `onnxruntime` CPU (`intra_op_num_threads=4`)
> - **Method:** 5 warmup + 30 timed runs, `(1, 3, H, W)` FP32 input
>
> | Model | Input | Precision | Size (MB) | Mean (ms) | p95 (ms) | FPS | Temp (°C) |
> |---|---|---|---:|---:|---:|---:|---:|
> | `yolo11n` | `640×640` | FP32 | `_` | `_` | `_` | `_` | `_` |
> | `yolo11n` | `320×320` | FP32 | `_` | `_` | `_` | `_` | `_` |
> | `yolo11n` | `320×320` | INT8 | `_` | `_` | `_` | `_` | `_` |
>
> **Takeaway:** `640 → 320` fits inside a `< 50 ms` reactive robotics budget on pure ARM64 CPU.
> ```

---

## 4. Key Terms Used

| Term / Symbol | Plain-English meaning |
|---|---|
| `ARM64` | 64-bit ARM CPU architecture used in Raspberry Pi 5 (`4× Cortex-A76`), phones, and Jetson boards (different from laptop x86_64) |
| `FP32` / `FP16` / `INT8` | Number precision per model weight: 32-bit float (full), 16-bit float (half), or 8-bit integer (tiny & fast, ~3–4× smaller) |
| `Quantization` | Converting weights/math from `FP32` down to `FP16`/`INT8` to cut memory and latency with minimal accuracy loss |
| `ONNX` / `onnxruntime` | Open cross-platform model format (`ONNX`) and its fast CPU inference engine (`onnxruntime`) |
| `TRT` / `TensorRT` / `CoreML` | Vendor-optimized inference engines for NVIDIA GPUs (`TensorRT`) and Apple chips (`CoreML`) |
| `YOLO` / `yolo11n` | **You Only Look Once** fast object detector; `n` ("nano") is the smallest model built for edge CPUs |
| `imgsz=640` vs `320` | Input image width/height in pixels (`320×320` has 4× fewer pixels than `640×640`, so inference is ~3–4× faster) |
| `FPS` / `Hz` | **Frames Per Second** (or loop cycles per second `Hz`); `FPS = 1000 / latency_ms` |
| `mean` / `p95` latency | Average run time vs **95th percentile** (95% of frames finish faster than `p95`; catches rare slow spikes) |
| `Warmup` | A few untimed throwaway runs before measuring so one-time setup overhead doesn't skew timing |
| `ArUco` / `Optical flow` | Printable square fiducial markers for fast pose tracking (`ArUco`) and pixel-motion tracking between frames (`optical flow`) |
| `OpenCV` (`cv2`) | Standard open-source computer vision library for video, markers, and image processing |
| `scp` | **Secure Copy**: command to copy files between your laptop and Pi over SSH |
| `vcgencmd measure_temp` | Raspberry Pi command printing live CPU temperature in °C (to check for thermal throttling) |
| `intra_op_num_threads=4` | Tells `onnxruntime` to use all 4 CPU cores of the Raspberry Pi 5 |
| `QUInt8` | Unsigned 8-bit integer quantization type used by `quantize_dynamic` |

---

## 5. Next Module

← [[Distributed LOQ-to-RPi5 Bridge]]  |  **Next:** [[Real-Time Telemetry & Logging]] — Stream live system health, video, and black-box bags back to your desk.
