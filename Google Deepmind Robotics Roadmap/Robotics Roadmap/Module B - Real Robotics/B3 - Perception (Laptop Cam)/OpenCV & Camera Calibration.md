# OpenCV & Camera Calibration (`opencv/opencv`)

A raw camera image is just a flat 2D grid of RGB pixels — **calibration** recovers focal length, optical center, and lens distortion so you can convert pixels back into **metric 3D rays and 6DoF poses**!

### Why Pinhole Geometry Makes Depth Scale

An object of known width $W$ at distance $Z$ spans pixel width $w = f_x \cdot W / Z$.
Hold a printed **ArUco marker** (known size, say `0.05 m`) in front of your webcam → OpenCV measures its 4 pixel corners → `solvePnP` gives you its exact **`(x, y, z, roll, pitch, yaw)`** in meters!

**Read / clone:** [OpenCV (`opencv/opencv`)](https://github.com/opencv/opencv) · [Your Laptop Webcam Works Out-of-the-Box on Linux (`/dev/video0`)]

### Try it (Laptop Webcam, ₹0)

- [ ] **Ex 1 (Live Color Tracker):** Track a brightly colored object (bottle cap / sticky note) in HSV color space via webcam and overlay its centroid `(u, v)` + velocity vector.
- [ ] **Ex 2 (Calibrate Your LOQ Webcam):** Display a checkerboard on your phone, take 15–20 angled webcam photos, and run `cv2.calibrateCamera()` to print your camera matrix `K` and distortion coeffs `D`!
- [ ] **Ex 3 (6DoF ArUco Pose):** Display an ArUco tag on your phone screen, detect it with `cv2.aruco`, estimate 3D pose, and draw RGB X/Y/Z coordinate axes locked onto the tag live!

---

← [[MuJoCo MPC & Underactuated Robotics]]  |  **Next:** [[YOLO Real-Time Detection]] — Layer fast semantic object, hand, and pose detection onto calibrated video.
