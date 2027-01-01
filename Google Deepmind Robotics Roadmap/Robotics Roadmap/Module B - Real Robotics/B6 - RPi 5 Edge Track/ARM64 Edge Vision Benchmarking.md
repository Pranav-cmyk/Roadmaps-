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

> **Solution (Solution — Ex 1):** [[ARM64 Edge Vision Benchmarking — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

#### Day 2 (~40 min) — ONNX Profiling on ARM64 CPU

- [ ] Watch [TensorRT Optimization Intro](https://www.youtube.com/watch?v=RlOhKCEyLOw) (compare ONNX CPU vs GPU TRT)
- [ ] Complete **Ex 2** (ONNX benchmark table with warmup-excluded `mean`/`p95`, FPS, MB, `vcgencmd measure_temp`)

> **Why it matters:** Recording warmup-excluded `mean`/`p95` latency, model size, and CPU temperature proves your vision pipeline fits a `< 50 ms` robotics budget instead of guessing.

**Try it:**

- [ ] **Ex 2 (Model Benchmark Table):** Benchmark your ONNX nano YOLO model at `imgsz=640`, `imgsz=320`, and `INT8` (8-bit quantized, if supported) on the RPi 5 CPU. Record: *Model Size (MB)*, *Latency (ms)*, *FPS*, and *CPU Temp (°C)*.

> **Solution (Solution — Ex 2):** [[ARM64 Edge Vision Benchmarking — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

#### Day 3 (~25 min) — Portfolio Write-Up

- [ ] Complete **Ex 3** (add benchmark write-up to your portfolio README)

> **Why it matters:** Clean measured numbers on real ARM64 hardware immediately stand out in robotics portfolios compared to unbenchmarked tutorials.

**Try it:**

- [ ] **Ex 3 (Write It Up):** Add that clean benchmark table to your `robotics-portfolio` GitHub README — hiring managers love real measured numbers!

> **Solution (Solution — Ex 3):** [[ARM64 Edge Vision Benchmarking — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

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
