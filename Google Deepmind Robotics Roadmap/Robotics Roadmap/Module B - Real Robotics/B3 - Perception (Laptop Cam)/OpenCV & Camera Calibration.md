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

> [!check]- Solution — Ex 1
> ```bash
> pip install opencv-python numpy
> ```
> `hsv_tracker.py` (green `[35,90,90]..[85,255,255]`; blue `[100,120,70]..[130,255,255]`):
> ```python
> import time
> import cv2
> import numpy as np
>
> LOWER = np.array([35, 90, 90], dtype=np.uint8)
> UPPER = np.array([85, 255, 255], dtype=np.uint8)
> kernel = np.ones((5, 5), np.uint8)
> cap = cv2.VideoCapture(0)
> prev_pt = prev_t = None
>
> while cap.isOpened():
>     ok, frame = cap.read()
>     if not ok:
>         break
>     now = time.perf_counter()
>     mask = cv2.inRange(cv2.cvtColor(frame, cv2.COLOR_BGR2HSV), LOWER, UPPER)
>     mask = cv2.morphologyEx(mask, cv2.MORPH_OPEN, kernel)
>     mask = cv2.morphologyEx(mask, cv2.MORPH_CLOSE, kernel)
>     contours, _ = cv2.findContours(mask, cv2.RETR_EXTERNAL, cv2.CHAIN_APPROX_SIMPLE)
>     if contours:
>         largest = max(contours, key=cv2.contourArea)
>         if cv2.contourArea(largest) > 400:
>             M = cv2.moments(largest)
>             if M["m00"] > 0:
>                 u, v = int(M["m10"] / M["m00"]), int(M["m01"] / M["m00"])
>                 cv2.circle(frame, (u, v), 8, (0, 255, 0), -1)
>                 if prev_pt is not None and (now - prev_t) > 1e-3:
>                     dt = now - prev_t
>                     vx, vy = (u - prev_pt[0]) / dt, (v - prev_pt[1]) / dt
>                     cv2.arrowedLine(frame, (u, v), (int(u + 0.1 * vx), int(v + 0.1 * vy)), (0, 165, 255), 3)
>                     cv2.putText(frame, f"({u},{v}) v=({vx:+.0f},{vy:+.0f}) px/s",
>                                 (u + 12, v - 10), cv2.FONT_HERSHEY_SIMPLEX, 0.55, (255, 255, 255), 2)
>                 prev_pt, prev_t = (u, v), now
>     else:
>         prev_pt = None
>     cv2.imshow("HSV Tracker (q to quit)", frame)
>     cv2.imshow("Mask", mask)
>     if cv2.waitKey(1) & 0xFF == ord("q"):
>         break
> cap.release()
> cv2.destroyAllWindows()
> ```
> Run `python3 hsv_tracker.py`. **Expected:** White mask blob + live centroid `(u, v)` and orange velocity arrow.

---

### Day 2 (~45 min) — Pinhole & Calibration

- [ ] Watch [Camera Calibration Theory](https://www.youtube.com/watch?v=H5qbRTikxI4) + [Python Script](https://www.youtube.com/watch?v=3h7wgR5fYik) *(both <= 55 min combined)*.
- [ ] Focus on `(fx, fy, cx, cy)` inside the camera intrinsics matrix `K`, lens distortion `D`, and keeping `RMS` (average pixel error) `< 0.5 px`.
- [ ] Done when **Ex 2** saves `camera_calib.npz`.

> **Why it matters:** Every lens bends straight lines slightly and zooms differently. Saving `K` and `D` once lets every later robotics script convert image pixels into trustworthy real-world directions.

**Try it:**

- [ ] **Ex 2 (Calibrate Your LOQ Webcam):** Display a checkerboard on your phone, take 15–20 angled webcam photos, and run `cv2.calibrateCamera()` to print your camera matrix `K` (focal lengths & image center) and distortion coeffs `D` (lens-curve fix numbers)!

> [!check]- Solution — Ex 2
> `calibrate_webcam.py` (`9×6` inner corners, measure `SQUARE_M` with a ruler):
> ```python
> import glob
> import os
> import cv2
> import numpy as np
>
> PATTERN, SQUARE_M, SAVE_DIR = (9, 6), 0.020, "calib_imgs"
> os.makedirs(SAVE_DIR, exist_ok=True)
> cap, saved = cv2.VideoCapture(0), 0
> print("SPACE=capture, q=calibrate (need >=10 angled views).")
> while cap.isOpened() and saved < 20:
>     ok, frame = cap.read()
>     if not ok:
>         break
>     gray = cv2.cvtColor(frame, cv2.COLOR_BGR2GRAY)
>     found, corners = cv2.findChessboardCorners(gray, PATTERN, None)
>     vis = frame.copy()
>     if found:
>         cv2.drawChessboardCorners(vis, PATTERN, corners, found)
>     cv2.putText(vis, f"Saved: {saved}/20  detected={found}",
>                 (15, 30), cv2.FONT_HERSHEY_SIMPLEX, 0.8, (0, 255, 0) if found else (0, 0, 255), 2)
>     cv2.imshow("Calibration Capture", vis)
>     key = cv2.waitKey(1) & 0xFF
>     if key == ord(" ") and found:
>         cv2.imwrite(os.path.join(SAVE_DIR, f"img_{saved:02d}.png"), frame)
>         saved += 1
>     elif key == ord("q"):
>         break
> cap.release()
> cv2.destroyAllWindows()
>
> objp = np.zeros((PATTERN[0] * PATTERN[1], 3), np.float32)
> objp[:, :2] = np.mgrid[0:PATTERN[0], 0:PATTERN[1]].T.reshape(-1, 2) * SQUARE_M
> obj_pts, img_pts, img_shape = [], [], None
> criteria = (cv2.TERM_CRITERIA_EPS + cv2.TERM_CRITERIA_MAX_ITER, 30, 0.001)
> for path in sorted(glob.glob(os.path.join(SAVE_DIR, "*.png"))):
>     gray = cv2.cvtColor(cv2.imread(path), cv2.COLOR_BGR2GRAY)
>     img_shape = gray.shape[::-1]
>     found, corners = cv2.findChessboardCorners(gray, PATTERN, None)
>     if found:
>         obj_pts.append(objp)
>         img_pts.append(cv2.cornerSubPix(gray, corners, (11, 11), (-1, -1), criteria))
>
> assert len(obj_pts) >= 10, f"Need >=10 valid views, got {len(obj_pts)}"
> rms, K, D, _, _ = cv2.calibrateCamera(obj_pts, img_pts, img_shape, None, None)
> print(f"RMS={rms:.3f} px\nK=\n{np.round(K, 2)}\nD={np.round(D, 5)}")
> np.savez("camera_calib.npz", K=K, D=D, img_shape=img_shape, rms=rms)
> ```
> **Expected:** `RMS ~0.15–0.45 px`, `(cx, cy)` near image center, `fx ≈ fy` (`700–1100 px`).

---

### Day 3 (~35 min) — 6DoF ArUco `solvePnP`

- [ ] Run **Ex 3** using your saved `camera_calib.npz`.
- [ ] Focus on how 4 known 3D marker corners + 2D detected pixel corners + `(K, D)` produce `(rvec, tvec)` (rotation + position).
- [ ] Done when RGB coordinate axes lock onto the tag and `z` (distance) updates smoothly in meters.

> **Why it matters:** `solvePnP` turns a single flat webcam into a real-world 3D pose sensor — essential for robot arm calibration, object picking, and checking if your depth estimates tell the truth.

**Try it:**

- [ ] **Ex 3 (6DoF ArUco Pose):** Display an `ArUco` tag (square black-and-white fiducial marker) on your phone screen, detect it with `cv2.aruco`, estimate 3D pose (`solvePnP`), and draw RGB X/Y/Z coordinate axes locked onto the tag live!

> [!check]- Solution — Ex 3
> `aruco_pose.py` (OpenCV 4.7+ `ArucoDetector` + `SOLVEPNP_IPPE_SQUARE`):
> ```python
> import cv2
> import numpy as np
>
> aruco_dict = cv2.aruco.getPredefinedDictionary(cv2.aruco.DICT_4X4_50)
> cv2.imwrite("aruco_id0.png", cv2.aruco.generateImageMarker(aruco_dict, 0, 600))
> MARKER_SIZE_M = 0.050  # measure displayed black square width in meters
> calib = np.load("camera_calib.npz")
> K, D = calib["K"], calib["D"]
> h = MARKER_SIZE_M / 2.0
> obj_corners = np.array([[-h, h, 0], [h, h, 0], [h, -h, 0], [-h, -h, 0]], dtype=np.float32)
> detector = cv2.aruco.ArucoDetector(aruco_dict, cv2.aruco.DetectorParameters())
> cap = cv2.VideoCapture(0)
>
> while cap.isOpened():
>     ok, frame = cap.read()
>     if not ok:
>         break
>     corners, ids, _ = detector.detectMarkers(frame)
>     if ids is not None:
>         cv2.aruco.drawDetectedMarkers(frame, corners, ids)
>         for mc, mid in zip(corners, ids.flatten()):
>             ok_pnp, rvec, tvec = cv2.solvePnP(obj_corners, mc.reshape(4, 2), K, D, flags=cv2.SOLVEPNP_IPPE_SQUARE)
>             if ok_pnp:
>                 cv2.drawFrameAxes(frame, K, D, rvec, tvec, MARKER_SIZE_M * 0.7)
>                 x, y, z = tvec.flatten()
>                 c0 = tuple(mc[0, 0].astype(int))
>                 cv2.putText(frame, f"id={mid} xyz=({x:+.2f},{y:+.2f},{z:.2f}) m",
>                             (c0[0], c0[1] - 12), cv2.FONT_HERSHEY_SIMPLEX, 0.55, (0, 255, 255), 2)
>     cv2.imshow("6DoF ArUco Pose (q to quit)", frame)
>     if cv2.waitKey(1) & 0xFF == ord("q"):
>         break
> cap.release()
> cv2.destroyAllWindows()
> ```
> **Expected:** RGB axes lock onto tag; at `0.50 m` by ruler, `z` reads `~0.48–0.52 m`.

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
