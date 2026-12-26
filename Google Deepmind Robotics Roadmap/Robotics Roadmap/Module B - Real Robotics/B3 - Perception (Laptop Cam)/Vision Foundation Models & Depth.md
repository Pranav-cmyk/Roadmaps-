# Vision Foundation Models & Depth

Modern robot policies (RT-2, OpenVLA, Figure Helix, Gemini Robotics) build on **pretrained VLMs, DINOv2/SigLIP encoders, and monocular depth** instead of training vision from scratch.

### Lifting 2D Pixel → 3D Target

Given pixel $(u, v)$, depth $Z$, and intrinsics $(f_x, f_y, c_x, c_y)$ from [[OpenCV & Camera Calibration]]:
$$X = \frac{(u - c_x) Z}{f_x}, \quad Y = \frac{(v - c_y) Z}{f_y}, \quad Z = Z$$

**Read / clone:** [OpenVLA Project Page](https://openvla.github.io/) · [Gemini Robotics Models Overview](https://deepmind.google/models/gemini-robotics/)

### Daily milestones

- [ ] **Day 1 (~45 min) — SAM 2 Segmentation:** [Roboflow SAM 2](https://www.youtube.com/watch?v=Dv003fTyO-Y) + [SAM 2 Video](https://www.youtube.com/watch?v=E0dErcGdyhU); skim [Ultralytics SAM 2 Colab](https://www.youtube.com/watch?v=WWOsZVOZHP4). *Focus:* promptable point/box/text masks vs coarse boxes in clutter. *Done:* cleanly isolate one mug/bottle mask.
- [ ] **Day 2 (~45 min) — Monocular Depth & 3D Lifting:** Depth/calibration modules in [Kevin Wood OpenCV Course](https://www.youtube.com/watch?v=TMqH2fYhxh0). *Focus:* relative vs metric depth & pinhole deprojection `(u, v, Z) → (X, Y, Z)`. *Done:* **Ex 1** (3D desk cloud) & **Ex 2** (3 failure modes logged).

### Try it

- [ ] **Ex 1 (2D → 3D Deprojection):** Combine your calibrated camera matrix `K` with a quick monocular depth map (on a webcam snapshot of your desk) to plot a rough **3D point cloud** in Rerun/Open3D!

> [!check]- Solution — Ex 1
> ```bash
> pip install transformers torch pillow opencv-python numpy rerun-sdk
> ```
> `depth_to_3d.py` (uses `camera_calib.npz` if present):
> ```python
> import os
> import cv2
> import numpy as np
> import rerun as rr
> import torch
> from PIL import Image
> from transformers import pipeline
>
> cap = cv2.VideoCapture(0)
> ok, bgr = cap.read()
> cap.release()
> assert ok, "Failed to read webcam frame"
> rgb = cv2.cvtColor(bgr, cv2.COLOR_BGR2RGB)
> H, W = rgb.shape[:2]
>
> if os.path.exists("camera_calib.npz"):
>     K = np.load("camera_calib.npz")["K"]
> else:
>     f = 0.9 * W
>     K = np.array([[f, 0.0, W / 2.0], [0.0, f, H / 2.0], [0.0, 0.0, 1.0]])
> fx, fy, cx, cy = K[0, 0], K[1, 1], K[0, 2], K[1, 2]
>
> depth_pipe = pipeline(
>     task="depth-estimation",
>     model="depth-anything/Depth-Anything-V2-Small-hf",
>     device=0 if torch.cuda.is_available() else -1,
> )
> rel_depth = cv2.resize(np.array(depth_pipe(Image.fromarray(rgb))["depth"], dtype=np.float32), (W, H))
> d_norm = (rel_depth - rel_depth.min()) / (rel_depth.max() - rel_depth.min() + 1e-6)
> Z = 0.35 + (1.0 - d_norm) * 2.0  # relative preview (0.35..2.35 m)
>
> step = 2
> u, v = np.meshgrid(np.arange(0, W, step), np.arange(0, H, step))
> z_s = Z[::step, ::step]
> pts = np.stack([(u - cx) * z_s / fx, (v - cy) * z_s / fy, z_s], axis=-1).reshape(-1, 3)
> colors = rgb[::step, ::step].reshape(-1, 3)
>
> rr.init("desk_depth_3d", spawn=True)
> rr.log("camera", rr.ViewCoordinates.RDF, static=True)
> rr.log("camera/rgb", rr.Image(rgb))
> rr.log("camera/depth", rr.DepthImage(z_s, meter=1.0))
> rr.log("camera/points", rr.Points3D(pts, colors=colors, radii=0.004))
> print(f"Logged {len(pts):,} points (relative scale).")
> ```
> **Expected:** Rerun opens with interactive 3D relief cloud; foreground objects sit closer along `+Z` than wall.

- [ ] **Ex 2 (Zero-Shot vs Fine-Tuned):** Compare what a general VLM/vision encoder understands out-of-the-box (*"point to the cup handle"*) vs what breaks (mirror reflections, clear glass, tiny depth errors).

> [!check]- Solution — Ex 2
> `sam2_stress_test.py`:
> ```python
> import cv2
> import numpy as np
> from ultralytics import SAM
>
> model = SAM("sam2.1_t.pt")
>
> def test_image(path: str, prompt_xy: list[int], label: str):
>     img = cv2.imread(path)
>     assert img is not None, f"Missing {path}"
>     res = model(img, points=[prompt_xy], labels=[1], verbose=False)[0]
>     mask = res.masks.data[0].cpu().numpy() > 0.5
>     vis = img.copy()
>     vis[mask] = (0.5 * vis[mask] + 0.5 * np.array([0, 255, 0])).astype(np.uint8)
>     cv2.circle(vis, tuple(prompt_xy), 6, (0, 0, 255), -1)
>     out_path = f"sam2_{label}.png"
>     cv2.imwrite(out_path, vis)
>     print(f"[{label:12s}] area={100.0 * mask.mean():5.1f}%  saved {out_path}")
>
> test_image("mug.jpg", [320, 240], "opaque_mug")
> test_image("glass.jpg", [320, 240], "clear_glass")
> test_image("mirror.jpg", [320, 240], "reflection")
> ```
> | Condition | Zero-Shot Model | Why Robotics Still Fine-Tunes / Fuses |
> |---|---|---|
> | **Opaque mug** | Crisp mask & semantic localization | Monocular scale error (2–3 cm misses handles) |
> | **Clear glass / shiny metal** | Edges bleed; depth sees background wall | Needs stereo/IR, fine-tuned grasp net, or tactile |
> | **Mirrors / reflections** | Segments reflection as real obstacle/object | Needs robot-view fine-tuning + multi-view consistency |

---

← [[TAPNet Point Tracking]]  |  **Next:** [[MuJoCo Core & MJCF]] — Step into physics simulation where your robot can safely learn and fall.
