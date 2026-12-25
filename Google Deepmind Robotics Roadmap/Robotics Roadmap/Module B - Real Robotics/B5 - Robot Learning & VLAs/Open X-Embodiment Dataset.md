# Open X-Embodiment (`open_x_embodiment`)

Straight from your X post (#17)! **1M+ real robot trajectories across 22 different robots** (Franka, UR5, WidowX, Google Everyday Robot, etc.) in a unified **RLDS format** — the "ImageNet moment" of robotics!

### Why Cross-Embodiment Pretraining Works

Teaching one robot arm to *"pick up the apple"* from scratch needs thousands of demos. Pretraining on **22 different robots** teaches shared physical common sense (*what an apple looks like, what approaching/grasping means*), so a brand-new robot only needs a handful of demos to adapt!

**Read / clone:** [Open X-Embodiment (`google-deepmind/open_x_embodiment`)](https://github.com/google-deepmind/open_x_embodiment) · [Official Open X Dataset Colab Notebook](https://github.com/google-deepmind/open_x_embodiment/blob/main/colabs/Open_X_Embodiment_Datasets.ipynb) · [Open X Project Page](https://robotics-transformer-x.github.io/)

### Watch & learn

1. **Why Cross-Embodiment Data Exists:** Watch [What Are Vision-Language-Action Models? (VLA Series Ep. 1)](https://www.youtube.com/watch?v=8dZUOo5xWFw) and [Pi0 — Generalist VLA Policy for Robots (Ep. 2)](https://www.youtube.com/watch?v=ejk6-ffDXFw).
2. **Dataset Inspection Tool:** Watch [A Gentle Introduction to Rerun](https://www.youtube.com/watch?v=kzafl642qqs) to visualize trajectories, images, and gripper states cleanly.

### Try it

- [ ] **Ex 1 (Stream in Colab — Don't Fill Your SSD!):** Open the official Colab notebook and stream a small subset of episodes (e.g. BridgeData V2 or Fractal) without downloading terabytes locally!
- [ ] **Ex 2 (Visualize Actions):** Plot an episode's RGB frames alongside its 7-D end-effector action `(dx, dy, dz, droll, dpitch, dyaw, gripper)` and task string.
- [ ] **Ex 3 (Action Space Audit):** Compare 2 different datasets inside Open X — how do their camera angles, control frequencies, and gripper conventions differ? *(This exact mismatch is why standardization matters!)*

---

← [[ACT & Diffusion Policy]]  |  **Next:** [[LeRobot End-to-End Pipeline]] — Unify datasets, training, evaluation, and future hardware deployment in one library.
