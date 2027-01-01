# OpenCV & Camera Calibration — Solutions
*Back to note: [[OpenCV & Camera Calibration]] · Rule: spend 30 min first, then close this file and rewrite from memory.*

## Solution — Ex 1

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


## Solution — Ex 2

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


## Solution — Ex 3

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

