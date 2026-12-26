# Vision Foundation Models & Depth

Modern robot policies (RT-2, OpenVLA, Figure Helix, Gemini Robotics) don't learn vision from scratch on 50 robot demos — they freeze/adapt **pretrained VLMs, DINOv2/SigLIP visual encoders, and monocular depth estimators**!

### Lifting 2D Pixel → 3D Target

Once you know pixel $(u, v)$ of the mug handle AND its estimated depth $Z$ (from a monocular depth model or stereo camera) AND your camera intrinsics $(f_x, f_y, c_x, c_y)$ from [[OpenCV & Camera Calibration]]:
$$X = \frac{(u - c_x) Z}{f_x}, \quad Y = \frac{(v - c_y) Z}{f_y}, \quad Z = Z$$
Boom — your robot now has a **3D grasp coordinate** in meters!

**Read / clone:** [OpenVLA Project Page](https://openvla.github.io/) · [Gemini Robotics Models Overview](https://deepmind.google/models/gemini-robotics/)

### Daily milestones

- [ ] **Day 1 (~45 min) — SAM 2 Zero-Shot Segmentation:** Watch [Roboflow — Segment Anything 2 Overview & Notebook](https://www.youtube.com/watch?v=Dv003fTyO-Y) and [Segment Videos Using SAM 2 + Python](https://www.youtube.com/watch?v=E0dErcGdyhU), plus skim [Meta SAM 2 with Ultralytics in Colab](https://www.youtube.com/watch?v=WWOsZVOZHP4).
	- **Learn specifically:** How promptable segmentation (point/box/text prompt) extracts clean object masks with zero task-specific training — and why masks beat coarse bounding boxes for picking cluttered objects.
	- **Done when:** You can run SAM 2 on a desk photo and cleanly isolate one mug or bottle mask.
- [ ] **Day 2 (~45 min) — Monocular Depth & 2D → 3D Lifting:** Watch the depth/calibration modules in Kevin Wood's [OpenCV Python Course (3h 26m)](https://www.youtube.com/watch?v=TMqH2fYhxh0).
	- **Learn specifically:** Difference between *relative* monocular depth (Depth Anything / MiDaS — scale-ambiguous) vs *metric* depth (stereo/LiDAR/metric model); how pinhole intrinsics `(fx, fy, cx, cy)` deproject `(u, v, Z) → (X, Y, Z)`.
	- **Done when:** You complete **Ex 1** and **Ex 2** — view your desk as a colored 3D point cloud in Rerun/Open3D and log 3 real failure modes (glass, mirrors, scale drift).

### Try it

- [ ] **Ex 1 (2D → 3D Deprojection):** Combine your calibrated camera matrix `K` with a quick monocular depth map (on a webcam snapshot of your desk) to plot a rough **3D point cloud** in Rerun/Open3D!

> [!check]- Solution — Ex 1
> ```bash
> pip install transformers torch pillow opencv-python numpy rerun-sdk
> ```
> Save as `depth_to_3d.py` (loads `camera_calib.npz` from [[OpenCV & Camera Calibration]] if present, otherwise uses a sensible default `K`):
> ```python
> import os
> import cv2
> import numpy as np
> import rerun as rr
> import torch
> from PIL import Image
> from transformers import pipeline
>
> # 1) Capture one desk snapshot from webcam
> cap = cv2.VideoCapture(0)
> ok, bgr = cap.read()
> cap.release()
> assert ok, "Failed to read webcam frame"
> rgb = cv2.cvtColor(bgr, cv2.COLOR_BGR2RGB)
> H, W = rgb.shape[:2]
>
> # 2) Load calibrated intrinsics K (or approximate pinhole K)
> if os.path.exists("camera_calib.npz"):
>     K = np.load("camera_calib.npz")["K"]
> else:
>     f = 0.9 * W
>     K = np.array([[f, 0.0, W / 2.0], [0.0, f, H / 2.0], [0.0, 0.0, 1.0]])
> fx, fy, cx, cy = K[0, 0], K[1, 1], K[0, 2], K[1, 2]
>
> # 3) Monocular depth with Depth Anything V2 Small (fast on RTX 4060!)
> device = 0 if torch.cuda.is_available() else -1
> depth_pipe = pipeline(
>     task="depth-estimation",
>     model="depth-anything/Depth-Anything-V2-Small-hf",
>     device=device,
> )
> pred = depth_pipe(Image.fromarray(rgb))
> rel_depth = np.array(pred["depth"], dtype=np.float32)
> rel_depth = cv2.resize(rel_depth, (W, H))
>
> # Convert relative inverse-depth-like map into rough positive metric scale (0.3 m .. 2.5 m)
> d_norm = (rel_depth - rel_depth.min()) / (rel_depth.max() - rel_depth.min() + 1e-6)
> Z = 0.35 + (1.0 - d_norm) * 2.0  # near=0.35 m, far=2.35 m (relative preview!)
>
> # 4) Vectorized pinhole deprojection: (u, v, Z) -> (X, Y, Z)
> step = 2  # downsample 2x for snappy interactive viewing
> u, v = np.meshgrid(np.arange(0, W, step), np.arange(0, H, step))
> z_s = Z[::step, ::step]
> X = (u - cx) * z_s / fx
> Y = (v - cy) * z_s / fy
> pts = np.stack([X, Y, z_s], axis=-1).reshape(-1, 3)
> colors = rgb[::step, ::step].reshape(-1, 3)
>
> # 5) Visualize RGB + depth + 3D point cloud in Rerun
> rr.init("desk_depth_3d", spawn=True)
> rr.log("camera", rr.ViewCoordinates.RDF, static=True)  # optical frame: X-right, Y-down, Z-fwd
> rr.log("camera/rgb", rr.Image(rgb))
> rr.log("camera/depth", rr.DepthImage(z_s, meter=1.0))
> rr.log("camera/points", rr.Points3D(pts, colors=colors, radii=0.004))
> print(f"Logged {len(pts):,} 3D points! Note: replace Z with a metric model or stereo for true meters.")
> ```
> **Expected output:** Rerun opens showing your webcam photo alongside an interactive 3D relief cloud of your desk! Rotate around the desk in 3D and verify nearby objects (mug, laptop keyboard) sit closer along `+Z` than the back wall.

- [ ] **Ex 2 (Zero-Shot vs Fine-Tuned):** Compare what a general VLM/vision encoder understands out-of-the-box (*"point to the cup handle"*) vs what breaks (mirror reflections, clear glass, tiny depth errors).

> [!check]- Solution — Ex 2
> Run a fast **zero-shot SAM 2 prompt + robustness stress test** (`sam2_stress_test.py`) across 3 scenes — (a) opaque mug, (b) clear water glass/bottle, (c) phone screen reflection or mirror:
> ```python
> import cv2
> import numpy as np
> from ultralytics import SAM
>
> # Downloads small SAM 2.1 checkpoint automatically
> model = SAM("sam2.1_t.pt")
>
> def test_image(path: str, prompt_xy: list[int], label: str):
>     img = cv2.imread(path)
>     assert img is not None, f"Missing {path}"
>     res = model(img, points=[prompt_xy], labels=[1], verbose=False)[0]
>     mask = res.masks.data[0].cpu().numpy() > 0.5
>     coverage = 100.0 * mask.mean()
>     vis = img.copy()
>     vis[mask] = (0.5 * vis[mask] + 0.5 * np.array([0, 255, 0])).astype(np.uint8)
>     cv2.circle(vis, tuple(prompt_xy), 6, (0, 0, 255), -1)
>     out_path = f"sam2_{label}.png"
>     cv2.imwrite(out_path, vis)
>     print(f"[{label:12s}] mask area={coverage:5.1f}%  saved {out_path}")
>
> # Replace prompt_xy with [u, v] pixel inside each object!
> test_image("mug.jpg",   [320, 240], "opaque_mug")
> test_image("glass.jpg", [320, 240], "clear_glass")
> test_image("mirror.jpg",[320, 240], "reflection")
> ```
> **What to record (classic robotics benchmark sheet):**
>
> | Condition | Zero-Shot Foundation Model | Why Robotics Still Fine-Tunes / Fuses Sensors |
> |---|---|---|
> | **Opaque mug / cup handle** | Clean crisp mask & semantic localization out-of-the-box | **Scale ambiguity** in monocular depth (even 2–3 cm error misses a thin handle!). |
> | **Clear glass / shiny metal** | Edges bleed into background; depth predicts the *wall behind* the glass | Needs stereo/IR-dot/fine-tuned grasp networks or tactile feedback on contact. |
> | **Mirrors / glossy reflections** | Often segments the *reflected* object as real free-space obstacle or grasp target | Fine-tuning on robot-view camera data + consistency across viewpoints resolves hallucinations. |
>
> **Takeaway:** Use pretrained vision foundation models for **semantic generalization** (*what/where*), then ground them with calibrated geometry, fine-tuned action heads (VLAs), or closed-loop force/tactile sensing for sub-centimeter grasping!

---

← [[TAPNet Point Tracking]]  |  **Next:** [[MuJoCo Core & MJCF]] — Step into physics simulation where your robot can safely learn and fall.
