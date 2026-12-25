# TAPNet Point Tracking (`google-deepmind/tapnet`)

Instead of tracking coarse bounding boxes, **TAPNet** (Google DeepMind) lets you click *any single pixel* on a mug handle, cloth corner, or fingertip and track that exact 3D/2D surface point across an entire video — **even behind obstacles and occlusions!** That's gold for dexterous manipulation & learning from video.

### Why Boxes Fail on Deformable Objects

Put a cloth or rope in front of a robot. Its bounding box barely changes while its corners twist completely! **Point tracking** tells the robot *literally where each corner went* — enabling cloth folding, cable routing, and dense visual feedback.

**Read / clone:** [TAPNet (`google-deepmind/tapnet`)](https://github.com/google-deepmind/tapnet)

### Watch & learn

1. **Optical Flow & Vision Foundations:** Review [Stanford CS231N (Spring 2025)](https://www.youtube.com/watch?v=Edr4uZFh4EE) on vision architectures and [Advanced Computer Vision with Python — 5 Projects](https://www.youtube.com/watch?v=01sAkU_NvOY) to build intuition for dense frame-to-frame correspondence.
2. **Segmentation Companion:** Pair tracking points with [Segment Videos Using SAM 2 + Python](https://www.youtube.com/watch?v=E0dErcGdyhU) to see how modern foundation trackers lock onto moving objects.

### Try it

- [ ] **Ex 1 (Record a Test Clip):** Use your laptop webcam to record a 5-second video waving your hand or moving a mug **briefly behind a book** (occlusion test!).
- [ ] **Ex 2 (Run TAPNet / TAPIR Demo):** Run the official `tapnet` Colab notebook (or local RTX 4060 GPU if VRAM fits) on your clip, tracking 10 query points (mug handle, rim, fingertips).
- [ ] **Ex 3 (Analyze Occlusion):** Check what happens during the frames the book hides the mug — did TAPNet predict `occluded=True` cleanly and re-lock when the mug reappeared?

---

← [[YOLO Real-Time Detection]]  |  **Next:** [[Vision Foundation Models & Depth]] — Lift 2D pixels into metric 3D targets with vision foundation models and depth.
