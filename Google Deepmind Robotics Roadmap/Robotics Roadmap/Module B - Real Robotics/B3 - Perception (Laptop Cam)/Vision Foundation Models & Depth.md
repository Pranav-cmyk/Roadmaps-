# Vision Foundation Models & Depth

Modern robot policies (RT-2, OpenVLA, Figure Helix, Gemini Robotics) don't learn vision from scratch on 50 robot demos — they freeze/adapt **pretrained VLMs, DINOv2/SigLIP visual encoders, and monocular depth estimators**!

### Lifting 2D Pixel → 3D Target

Once you know pixel $(u, v)$ of the mug handle AND its estimated depth $Z$ (from a monocular depth model or stereo camera) AND your camera intrinsics $(f_x, f_y, c_x, c_y)$ from [[OpenCV & Camera Calibration]]:
$$X = \frac{(u - c_x) Z}{f_x}, \quad Y = \frac{(v - c_y) Z}{f_y}, \quad Z = Z$$
Boom — your robot now has a **3D grasp coordinate** in meters!

**Read / clone:** [OpenVLA Project Page](https://openvla.github.io/) · [Gemini Robotics Models Overview](https://deepmind.google/models/gemini-robotics/)

### Watch & learn

1. **SAM 2 Hands-On:** Follow [Roboflow — Segment Anything 2 Overview & Notebook](https://www.youtube.com/watch?v=Dv003fTyO-Y), [Segment Videos Using SAM 2 + Python](https://www.youtube.com/watch?v=E0dErcGdyhU), and [Meta SAM 2 with Ultralytics in Colab](https://www.youtube.com/watch?v=WWOsZVOZHP4) — the exact same skill powers **Gaurav's Track C3.2**.
2. **Depth & Calibration Course:** Finish the depth/calibration modules in Kevin Wood's [OpenCV Python Course (3h 26m)](https://www.youtube.com/watch?v=TMqH2fYhxh0) for metric depth fundamentals.

### Try it

- [ ] **Ex 1 (2D → 3D Deprojection):** Combine your calibrated camera matrix `K` with a quick monocular depth map (on a webcam snapshot of your desk) to plot a rough **3D point cloud** in Rerun/Open3D!
- [ ] **Ex 2 (Zero-Shot vs Fine-Tuned):** Compare what a general VLM/vision encoder understands out-of-the-box (*"point to the cup handle"*) vs what breaks (mirror reflections, clear glass, tiny depth errors).

---

← [[TAPNet Point Tracking]]  |  **Next:** [[MuJoCo Core & MJCF]] — Step into physics simulation where your robot can safely learn and fall.
