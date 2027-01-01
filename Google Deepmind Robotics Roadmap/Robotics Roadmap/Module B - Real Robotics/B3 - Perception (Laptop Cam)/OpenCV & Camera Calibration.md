# OpenCV & Camera Calibration (`opencv/opencv`)

*1-Week Module · Module B3 (Perception — Laptop Cam) · Goal: Calibrate your webcam (`K`, `D`) and lock live 6DoF ArUco axes onto real-world meters*

## 1. Introduction

**Camera calibration** measures a camera's focal length, image center, and lens curve so flat 2D pixels map back to **real-world 3D directions and 6DoF poses** (position + rotation). Without it, a robot can see *where* something is on screen, but not *how far away* it is in meters.

**How this builds toward Sim → Humanoid:** An object of real width $W$ at depth (distance) $Z$ spans pixel width $w = f_x \cdot W / Z$, where $f_x$ is the camera's horizontal focal length. With a known **ArUco marker** (square black-and-white tag, e.g., `0.05 m`), `solvePnP` (Perspective-n-Point pose solver) recovers exact `(x, y, z, roll, pitch, yaw)` in meters — the exact intrinsics pipeline used for robot arm hand-eye calibration and sim-to-real camera matching.

**Read / clone:** [OpenCV (`opencv/opencv`)](https://github.com/opencv/opencv) · [Your Laptop Webcam Works Out-of-the-Box on Linux (`/dev/video0`)]

---

## 2. Quickstart — Jump Straight to What We're Building

Grab one frame from `/dev/video0` and preview the pinhole depth formula `Z = fx * W / w`:

```python
import cv2
cap = cv2.VideoCapture(0); ok, frame = cap.read(); cap.release()
fx, W_m, w_px = 900.0, 0.05, 90.0  # focal length (px), real width (m), pixel width (px)
print(f"ok={ok} shape={frame.shape if ok else None} | est depth Z = {fx * W_m / w_px:.2f} m")
```

**Expected output:** `ok=True shape=(480, 640, 3) | est depth Z = 0.50 m`

---

## 3. Daily Milestones (1-Week Module)

### Day 1 (~45 min) — OpenCV & Color Tracking

- [ ] Watch [Kevin Wood OpenCV Course](https://www.youtube.com/watch?v=TMqH2fYhxh0) (Part 1: 0:00–0:40, <= 55 min; backups: [freeCodeCamp](https://www.youtube.com/watch?v=oXlwWbU8l2o) *(<= 55 min parts)*, [Murtaza 3h](https://www.youtube.com/watch?v=WQeoO7MI0Bs) *(split into <= 55 min parts: 0:00–0:55, 0:55–1:50, 1:50–2:45, 2:45–end)*).
- [ ] Focus on `BGR` (OpenCV's default blue-first color order) vs `HSV` (lighting-resistant color space), morphological open/close cleanup, and contour centroids `(u, v)`.
- [ ] Done when **Ex 1** draws a live velocity arrow tracking a colored object.

> **Why it matters:** Raw pixel colors shift wildly when shadows or room lights change. Filtering in `HSV` space and cleaning masks gives your robot a simple, reliable target tracker before touching neural networks.

**Try it:**

- [ ] **Ex 1 (Live Color Tracker):** Track a brightly colored object (bottle cap / sticky note) in `HSV` color space (separates color from brightness) via webcam and overlay its centroid `(u, v)` (center pixel) + velocity vector.

> **Solution (Solution — Ex 1):** [[OpenCV & Camera Calibration — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

---

### Day 2 (~45 min) — Pinhole & Calibration

- [ ] Watch [Camera Calibration Theory](https://www.youtube.com/watch?v=H5qbRTikxI4) + [Python Script](https://www.youtube.com/watch?v=3h7wgR5fYik) *(both <= 55 min combined)*.
- [ ] Focus on `(fx, fy, cx, cy)` inside the camera intrinsics matrix `K`, lens distortion `D`, and keeping `RMS` (average pixel error) `< 0.5 px`.
- [ ] Done when **Ex 2** saves `camera_calib.npz`.

> **Why it matters:** Every lens bends straight lines slightly and zooms differently. Saving `K` and `D` once lets every later robotics script convert image pixels into trustworthy real-world directions.

**Try it:**

- [ ] **Ex 2 (Calibrate Your LOQ Webcam):** Display a checkerboard on your phone, take 15–20 angled webcam photos, and run `cv2.calibrateCamera()` to print your camera matrix `K` (focal lengths & image center) and distortion coeffs `D` (lens-curve fix numbers)!

> **Solution (Solution — Ex 2):** [[OpenCV & Camera Calibration — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

---

### Day 3 (~35 min) — 6DoF ArUco `solvePnP`

- [ ] Run **Ex 3** using your saved `camera_calib.npz`.
- [ ] Focus on how 4 known 3D marker corners + 2D detected pixel corners + `(K, D)` produce `(rvec, tvec)` (rotation + position).
- [ ] Done when RGB coordinate axes lock onto the tag and `z` (distance) updates smoothly in meters.

> **Why it matters:** `solvePnP` turns a single flat webcam into a real-world 3D pose sensor — essential for robot arm calibration, object picking, and checking if your depth estimates tell the truth.

**Try it:**

- [ ] **Ex 3 (6DoF ArUco Pose):** Display an `ArUco` tag (square black-and-white fiducial marker) on your phone screen, detect it with `cv2.aruco`, estimate 3D pose (`solvePnP`), and draw RGB X/Y/Z coordinate axes locked onto the tag live!

> **Solution (Solution — Ex 3):** [[OpenCV & Camera Calibration — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

---

## 4. Key Terms Used

| Term / Symbol | Plain-English meaning |
|---|---|
| `OpenCV` | Free, widely used computer-vision library for reading cameras, finding shapes, and measuring geometry |
| `2D` / `3D` | Flat image pixel coordinates vs real-world space in meters |
| `6DoF` | 6 Degrees of Freedom: full 3D pose = `(x, y, z)` position plus `(roll, pitch, yaw)` tilt/turn |
| `W` | Real-world width of an object (in meters) |
| `Z` | Depth — straight-line distance from the camera lens to the object (in meters) |
| `w` | Width of that same object measured in the image (in pixels) |
| `K` | Camera **intrinsics matrix** (a 3×3 grid holding `fx, fy, cx, cy` that describes the lens itself) |
| `fx`, `fy` | Horizontal and vertical focal lengths (in pixels) — controls how "zoomed in" the lens is |
| `cx`, `cy` | Optical center (principal point) in pixels — usually near the middle of the image |
| `D` | Lens **distortion coefficients** — numbers that undo fisheye or wide-angle bending |
| `BGR` vs `RGB` | Color channel order; OpenCV stores images as Blue-Green-Red, while most other tools use Red-Green-Blue |
| `HSV` | Hue-Saturation-Value color space — separates pure color (`H`) from brightness (`V`), making tracking steadier under changing light |
| `Morphological open/close` | Quick cleanup filters that erase tiny noisy speckles (`open`) and fill small holes (`close`) in a black-and-white mask |
| `Contour` | Outline of a connected white blob in a mask |
| `Centroid (u, v)` | Center pixel `(column u, row v)` of a detected blob |
| `ArUco` | Square black-and-white barcode-like marker with a known ID and physical size |
| `PnP` / `solvePnP` | **Perspective-n-Point** — math that finds a marker's 3D pose by matching known 3D corners to detected 2D pixel corners |
| `SOLVEPNP_IPPE_SQUARE` | Special `solvePnP` mode tuned for flat square tags like ArUco markers |
| `rvec`, `tvec` | Rotation vector (which way the tag faces) and translation vector `(x, y, z)` distance in meters |
| `RMS` | Root-mean-square reprojection error — average pixel mismatch after calibration (smaller is better; under `0.5 px` is great) |
| `.npz` (`camera_calib.npz`) | NumPy compressed file saving multiple arrays (like `K` and `D`) together |
| `/dev/video0` | Default Linux device path for your built-in laptop webcam |
| `₹0` | Zero extra hardware cost — uses only your laptop webcam and phone screen |

---

## 5. Next Module

← [[MuJoCo MPC & Underactuated Robotics]]  |  **Next:** [[YOLO Real-Time Detection]] — Layer fast semantic object, hand, and pose detection onto calibrated video.
