# OpenCV & Camera Calibration (`opencv/opencv`)

A raw camera image is just a flat 2D grid of RGB pixels — **calibration** recovers focal length, optical center, and lens distortion so you can convert pixels back into **metric 3D rays and 6DoF poses**!

### Why Pinhole Geometry Makes Depth Scale

An object of known width $W$ at distance $Z$ spans pixel width $w = f_x \cdot W / Z$.
Hold a printed **ArUco marker** (known size, say `0.05 m`) in front of your webcam → OpenCV measures its 4 pixel corners → `solvePnP` gives you its exact **`(x, y, z, roll, pitch, yaw)`** in meters!

**Read / clone:** [OpenCV (`opencv/opencv`)](https://github.com/opencv/opencv) · [Your Laptop Webcam Works Out-of-the-Box on Linux (`/dev/video0`)]

### Daily milestones

- [ ] **Day 1 (~45 min) — OpenCV Core & Color Tracking:** Watch the first ~40 min (image capture, HSV color space, masking, contours) of Kevin Wood's [OpenCV Python Course — Learn Computer Vision (Beginner to Advanced)](https://www.youtube.com/watch?v=TMqH2fYhxh0) (3h 26m; optional project backups: [OpenCV Course — freeCodeCamp](https://www.youtube.com/watch?v=oXlwWbU8l2o) or [Murtaza's Workshop — Learn OpenCV in 3 Hours](https://www.youtube.com/watch?v=WQeoO7MI0Bs)).
	- **Learn specifically:** Why BGR vs **HSV** separates hue (color) from lighting brightness, and how morphological open/close removes noise blobs before computing contour centroids.
	- **Done when:** You finish **Ex 1** and watch a live velocity arrow follow a colored bottle cap across your webcam.
- [ ] **Day 2 (~45 min) — Pinhole Model & Webcam Calibration:** Watch Kevin Wood's [OpenCV Python Camera Calibration (Intrinsic, Extrinsic, Distortion)](https://www.youtube.com/watch?v=H5qbRTikxI4) and [Learn Camera Calibration with Python Script](https://www.youtube.com/watch?v=3h7wgR5fYik).
	- **Learn specifically:** Physical meaning of `(fx, fy, cx, cy)` inside `K`, radial/tangential distortion coefficients `D`, and what a good RMS reprojection error looks like (`< 0.5 px`).
	- **Done when:** You finish **Ex 2** and save `camera_calib.npz` for your LOQ webcam.
- [ ] **Day 3 (~35 min) — 6DoF ArUco Pose with `solvePnP`:** Run **Ex 3** using your freshly saved `camera_calib.npz`.
	- **Learn specifically:** How 4 known 3D marker corners + 4 detected 2D pixel corners + `(K, D)` let `cv2.solvePnP` recover full 3D position and rotation `(rvec, tvec)` in meters.
	- **Done when:** Moving an ArUco tag closer/farther updates `z` smoothly in meters with RGB axes locked tightly to the tag corners.

### Try it (Laptop Webcam, ₹0)

- [ ] **Ex 1 (Live Color Tracker):** Track a brightly colored object (bottle cap / sticky note) in HSV color space via webcam and overlay its centroid `(u, v)` + velocity vector.

> [!check]- Solution — Ex 1
> ```bash
> pip install opencv-python numpy
> ```
> Save as `hsv_tracker.py` (default mask targets bright **green/yellow** sticky note or cap — adjust `LOWER`/`UPPER` as needed):
> ```python
> import time
> import cv2
> import numpy as np
>
> # HSV range: OpenCV Hue is [0, 179], Sat/Val are [0, 255]
> # Bright green/lime: (35, 90, 90) .. (85, 255, 255)
> # Bright blue cap:   (100, 120, 70) .. (130, 255, 255)
> LOWER = np.array([35, 90, 90], dtype=np.uint8)
> UPPER = np.array([85, 255, 255], dtype=np.uint8)
> kernel = np.ones((5, 5), np.uint8)
>
> cap = cv2.VideoCapture(0)
> prev_pt, prev_t = None, None
>
> while cap.isOpened():
>     ok, frame = cap.read()
>     if not ok:
>         break
>     now = time.perf_counter()
>     hsv = cv2.cvtColor(frame, cv2.COLOR_BGR2HSV)
>     mask = cv2.inRange(hsv, LOWER, UPPER)
>     mask = cv2.morphologyEx(mask, cv2.MORPH_OPEN, kernel)
>     mask = cv2.morphologyEx(mask, cv2.MORPH_CLOSE, kernel)
>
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
>                     vx = (u - prev_pt[0]) / dt
>                     vy = (v - prev_pt[1]) / dt
>                     tip = (int(u + 0.1 * vx), int(v + 0.1 * vy))
>                     cv2.arrowedLine(frame, (u, v), tip, (0, 165, 255), 3)
>                     cv2.putText(frame, f"({u},{v}) v=({vx:+.0f},{vy:+.0f}) px/s",
>                                 (u + 12, v - 10), cv2.FONT_HERSHEY_SIMPLEX, 0.55, (255, 255, 255), 2)
>                 prev_pt, prev_t = (u, v), now
>     else:
>         prev_pt = None
>
>     cv2.imshow("HSV Tracker (q to quit)", frame)
>     cv2.imshow("Mask", mask)
>     if cv2.waitKey(1) & 0xFF == ord("q"):
>         break
>
> cap.release()
> cv2.destroyAllWindows()
> ```
> Run with `python3 hsv_tracker.py`.
> **Expected result:** A clean white blob tracks your object in the `Mask` window while the main window overlays the centroid dot, pixel coordinates `(u, v)`, and an orange velocity arrow pointing in the direction of motion.

- [ ] **Ex 2 (Calibrate Your LOQ Webcam):** Display a checkerboard on your phone, take 15–20 angled webcam photos, and run `cv2.calibrateCamera()` to print your camera matrix `K` and distortion coeffs `D`!

> [!check]- Solution — Ex 2
> Save as `calibrate_webcam.py` (uses standard `9×6` **inner corners** = `10×7` squares checkerboard, `20 mm` square size — adjust `SQUARE_M` to match the physical ruler measurement on your phone!):
> ```python
> import glob
> import os
> import cv2
> import numpy as np
>
> PATTERN = (9, 6)   # inner corners (cols, rows)
> SQUARE_M = 0.020   # measure 1 square width with a ruler!
> SAVE_DIR = "calib_imgs"
> os.makedirs(SAVE_DIR, exist_ok=True)
>
> # Phase 1: capture 18 diverse angled frames (press SPACE to save, q to calibrate)
> cap = cv2.VideoCapture(0)
> saved = 0
> print("Show 9x6 inner-corner checkerboard. SPACE=capture, q=calibrate.")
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
>         path = os.path.join(SAVE_DIR, f"img_{saved:02d}.png")
>         cv2.imwrite(path, frame)
>         print(f"Saved {path}")
>         saved += 1
>     elif key == ord("q"):
>         break
> cap.release()
> cv2.destroyAllWindows()
>
> # Phase 2: solve intrinsics K and distortion D
> objp = np.zeros((PATTERN[0] * PATTERN[1], 3), np.float32)
> objp[:, :2] = np.mgrid[0:PATTERN[0], 0:PATTERN[1]].T.reshape(-1, 2) * SQUARE_M
> obj_pts, img_pts = [], []
> criteria = (cv2.TERM_CRITERIA_EPS + cv2.TERM_CRITERIA_MAX_ITER, 30, 0.001)
>
> img_shape = None
> for path in sorted(glob.glob(os.path.join(SAVE_DIR, "*.png"))):
>     img = cv2.imread(path)
>     gray = cv2.cvtColor(img, cv2.COLOR_BGR2GRAY)
>     img_shape = gray.shape[::-1]
>     found, corners = cv2.findChessboardCorners(gray, PATTERN, None)
>     if found:
>         corners2 = cv2.cornerSubPix(gray, corners, (11, 11), (-1, -1), criteria)
>         obj_pts.append(objp)
>         img_pts.append(corners2)
>
> assert len(obj_pts) >= 10, f"Need >=10 valid views, got {len(obj_pts)}"
> rms, K, D, rvecs, tvecs = cv2.calibrateCamera(obj_pts, img_pts, img_shape, None, None)
> print(f"\nRMS reprojection error: {rms:.3f} px  (good: < 0.5 px)")
> print("Camera matrix K:\n", np.round(K, 2))
> print("Distortion coeffs D:\n", np.round(D, 5))
> np.savez("camera_calib.npz", K=K, D=D, img_shape=img_shape, rms=rms)
> print("Saved camera_calib.npz")
> ```
> **Expected output:** `RMS reprojection error: ~0.15–0.45 px`, `cx, cy` near half your frame resolution (e.g., `~640, ~360` for 1280×720), and `fx ≈ fy` (typically `700–1100 px` on laptop webcams).

- [ ] **Ex 3 (6DoF ArUco Pose):** Display an ArUco tag on your phone screen, detect it with `cv2.aruco`, estimate 3D pose, and draw RGB X/Y/Z coordinate axes locked onto the tag live!

> [!check]- Solution — Ex 3
> Save as `aruco_pose.py` (uses OpenCV 4.7+ `ArucoDetector` + `cv2.solvePnP` — **no deprecated calls!**):
> ```python
> import cv2
> import numpy as np
>
> # Generate a sample tag once to display on your phone:
> aruco_dict = cv2.aruco.getPredefinedDictionary(cv2.aruco.DICT_4X4_50)
> tag_img = cv2.aruco.generateImageMarker(aruco_dict, 0, 600)
> cv2.imwrite("aruco_id0.png", tag_img)
> print("Saved aruco_id0.png — display on phone and measure black square width!")
>
> MARKER_SIZE_M = 0.050  # measure the displayed black square side in meters!
> calib = np.load("camera_calib.npz")
> K, D = calib["K"], calib["D"]
>
> half = MARKER_SIZE_M / 2.0
> obj_corners = np.array([
>     [-half,  half, 0.0],
>     [ half,  half, 0.0],
>     [ half, -half, 0.0],
>     [-half, -half, 0.0],
> ], dtype=np.float32)
>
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
>         for marker_corners, marker_id in zip(corners, ids.flatten()):
>             ok_pnp, rvec, tvec = cv2.solvePnP(
>                 obj_corners, marker_corners.reshape(4, 2), K, D,
>                 flags=cv2.SOLVEPNP_IPPE_SQUARE,
>             )
>             if ok_pnp:
>                 cv2.drawFrameAxes(frame, K, D, rvec, tvec, MARKER_SIZE_M * 0.7)
>                 x, y, z = tvec.flatten()
>                 c0 = tuple(marker_corners[0, 0].astype(int))
>                 cv2.putText(frame, f"id={marker_id}  xyz=({x:+.2f}, {y:+.2f}, {z:.2f}) m",
>                             (c0[0], c0[1] - 12), cv2.FONT_HERSHEY_SIMPLEX, 0.55, (0, 255, 255), 2)
>
>     cv2.imshow("6DoF ArUco Pose (q to quit)", frame)
>     if cv2.waitKey(1) & 0xFF == ord("q"):
>         break
>
> cap.release()
> cv2.destroyAllWindows()
> ```
> **Expected output:** Red (X), green (Y), and blue (Z out of screen) axes lock rigidly onto the phone tag! Sanity-check depth: hold the phone ~`0.50 m` from your lens with a ruler and confirm `z` reads `~0.48–0.52 m`.

---

← [[MuJoCo MPC & Underactuated Robotics]]  |  **Next:** [[YOLO Real-Time Detection]] — Layer fast semantic object, hand, and pose detection onto calibrated video.
