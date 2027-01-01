# Vision Foundation Models & Depth

> [!note] Status: **Optional Side Quest** ([[2027-2028 Master Plan]])
> Not required for Phases 0–4 pass/fail gates — explore after shipping Phase 0.


*1-Week Module · Module B3 (Perception — Laptop Cam) · Goal: Segment objects with SAM 2 and lift 2D webcam pixels into 3D point clouds*

## 1. Introduction

Modern robot policies (like RT-2, OpenVLA, Figure Helix, and Gemini Robotics) don't learn to see from scratch. They start with **pretrained Vision Foundation Models (VFMs)**, **Vision-Language Models (VLMs)**, and **monocular depth estimators** that already understand objects, text prompts, and 3D shape.

**How this builds toward Sim → Humanoid:** Given pixel $(u, v)$, depth $Z$ (distance from camera), and camera intrinsics $(f_x, f_y, c_x, c_y)$ (focal lengths & image center) from [[OpenCV & Camera Calibration]]:

$$X = \frac{(u - c_x) Z}{f_x}, \quad Y = \frac{(v - c_y) Z}{f_y}, \quad Z = Z$$

That single formula bridges flat camera pixels directly into 3D coordinates a humanoid arm or gripper can reach in MuJoCo, Isaac Sim, or the real world.

**Read / clone:** [OpenVLA Project Page](https://openvla.github.io/) · [Gemini Robotics Models Overview](https://deepmind.google/models/gemini-robotics/)

---

## 2. Quickstart — Jump Straight to What We're Building

Lift a single 2D webcam pixel `(u=420, v=240)` at depth `Z=0.80 m` into camera-frame 3D `(X, Y, Z)` meters:

```python
fx, fy, cx, cy = 800.0, 800.0, 320.0, 240.0
u, v, Z = 420, 240, 0.80
print(f"3D target = ({(u - cx) * Z / fx:.2f}, {(v - cy) * Z / fy:.2f}, {Z:.2f}) m")
```

**Expected output:** `3D target = (0.10, 0.00, 0.80) m` (10 cm to the right of lens center, 80 cm forward!).

---

## 3. Daily Milestones (1-Week Module)

### Day 1 (~45 min) — SAM 2 Segmentation

- [ ] Watch [Roboflow SAM 2](https://www.youtube.com/watch?v=Dv003fTyO-Y) + [SAM 2 Video](https://www.youtube.com/watch?v=E0dErcGdyhU); skim [Ultralytics SAM 2 Colab](https://www.youtube.com/watch?v=WWOsZVOZHP4) *(keep total video time <= 45 min)*.
- [ ] Focus on promptable point/box/text masks (exact pixel outlines) vs coarse boxes in cluttered scenes.
- [ ] Done when you cleanly isolate one mug/bottle mask and log **Ex 2**'s 3 failure modes.

> **Why it matters:** Cluttered tabletops make rectangular bounding boxes overlap neighboring objects. Pixel-exact masks tell a robot gripper exactly where the object ends and empty air begins.

**Try it:**

- [ ] **Ex 2 (Zero-Shot vs Fine-Tuned):** Compare what a general `VLM`/vision encoder (pretrained model used **zero-shot** with no extra training) understands out-of-the-box (*"point to the cup handle"*) vs what breaks (mirror reflections, clear glass, tiny depth errors).

> **Solution (Solution — Ex 2):** [[Vision Foundation Models & Depth — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

---

### Day 2 (~45 min) — Monocular Depth & 3D Lifting

- [ ] Review depth/calibration modules *(<= 45 min part)* in [Kevin Wood OpenCV Course](https://www.youtube.com/watch?v=TMqH2fYhxh0).
- [ ] Focus on **relative vs metric depth** (closer/farther vs real meters) and pinhole deprojection `(u, v, Z) → (X, Y, Z)`.
- [ ] Done when **Ex 1** builds a 3D desk point cloud in Rerun.

> **Why it matters:** A robot arm moves in 3D meters, not 2D pixels. Knowing how to lift pixels into 3D — *and* when single-camera depth gets tricked by glass or mirrors — bridges vision directly to grasping.

**Try it:**

- [ ] **Ex 1 (2D → 3D Deprojection):** Combine your calibrated camera matrix `K` (focal lengths & optical center) with a quick **monocular depth map** (distance estimated from one webcam snapshot of your desk) to plot a rough **3D point cloud** in Rerun/Open3D!

> **Solution (Solution — Ex 1):** [[Vision Foundation Models & Depth — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

---

## 4. Key Terms Used

| Term / Symbol | Plain-English meaning |
|---|---|
| `VFM` | **Vision Foundation Model** — a large vision model trained on huge image datasets and reused across many tasks |
| `VLM` | **Vision-Language Model** — understands images *and* plain-English text together (e.g., *"find the mug handle"*) |
| `RT-2`, `OpenVLA`, `Figure Helix`, `Gemini Robotics` | Famous Vision-Language-Action robot models that turn camera images + text commands into robot motion |
| `DINOv2` / `SigLIP` | Pretrained **ViT** (Vision Transformer) image encoders that turn images into rich visual feature vectors |
| `ViT` | **Vision Transformer** — neural network that chops an image into small patches and processes them like words |
| `SAM 2` | **Segment Anything Model 2** — draws crisp pixel-level masks around any object you click, box, or name |
| `Monocular depth` | Estimating distance (`Z`) from a *single* ordinary webcam instead of a stereo or laser camera |
| `Relative` vs `metric depth` | `Relative` tells you *"closer vs farther"* (no guaranteed scale); `metric` gives real distance in **meters** |
| `Deprojection (lifting)` | Using camera geometry to turn a 2D pixel `(u, v)` + depth `Z` back into a 3D point `(X, Y, Z)` |
| `(u, v)` | Flat image pixel coordinates (`u` = column left-to-right, `v` = row top-to-bottom) |
| `(X, Y, Z)` | Real-world 3D coordinates relative to the camera lens |
| `K`, `fx, fy, cx, cy` | Camera **intrinsics matrix** (`K`): focal lengths (`fx, fy`) and optical center (`cx, cy`) from calibration |
| `Point cloud` | A collection of colored 3D dots `(X, Y, Z)` representing the shape of a scene |
| `Rerun` / `Open3D` | Interactive 3D visualization tools for viewing images, depth maps, and point clouds |
| `RDF` | Right-Down-Forward camera coordinate convention (`+X` right, `+Y` down, `+Z` forward out of the lens) |
| `Zero-shot` | Using a pretrained model out-of-the-box on a new object/task with *zero* extra training |
| `Fine-tuning` | Taking a pretrained model and training it a little more on your robot's specific camera views and objects |
| `Stereo` / `IR` | Two side-by-side cameras (`stereo`) or infrared depth sensors (`IR`) that measure real physical depth |
| `HF` (`-hf`) | Hugging Face model format / hub where pretrained open weights live |

---

## 5. Next Module

← [[TAPNet Point Tracking]]  |  **Next:** [[MuJoCo Core & MJCF]] — Step into physics simulation where your robot can safely learn and fall.
