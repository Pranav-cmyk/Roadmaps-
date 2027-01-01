# ARM64 Edge Vision Benchmarking — Solutions
*Back to note: [[ARM64 Edge Vision Benchmarking]] · Rule: spend 30 min first, then close this file and rewrite from memory.*

## Solution — Ex 1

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


## Solution — Ex 2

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


## Solution — Ex 3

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

