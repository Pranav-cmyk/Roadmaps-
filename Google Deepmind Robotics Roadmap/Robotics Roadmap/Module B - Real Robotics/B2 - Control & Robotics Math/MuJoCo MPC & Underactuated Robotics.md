# MuJoCo MPC & Underactuated Robotics

**Humanoids are underactuated** (you can't directly apply torque to your pelvis floating in mid-air — you only move via ground contacts!). **MuJoCo MPC (MJPC)** synthesizes real-time humanoid walking, cart-pole swing-up, and hand manipulation by dreaming ahead dozens of steps every frame!

### Driving a Car = Model Predictive Control (MPC)

When you drive, you **mentally simulate** steering choices over the next 2 seconds, pick the best path, turn the wheel for **0.05 seconds**, look at the road *again*, and **re-plan from scratch**. That receding-horizon loop is **MPC**!

**Read / clone:** [MuJoCo MPC / MJPC (`google-deepmind/mujoco_mpc`)](https://github.com/google-deepmind/mujoco_mpc) · [MIT 6.832 Underactuated Robotics (Russ Tedrake — Free Book + Code)](https://underactuated.csail.mit.edu/) · [MIT 6.4210 Robotic Manipulation (Russ Tedrake — Free Book)](https://manipulation.csail.mit.edu/)

### Watch & learn

1. **MIT 6.832 Video Lectures (Russ Tedrake):** Start with [Lecture 1 (Spring 2019)](https://www.youtube.com/watch?v=VeEqtTgDXFc) (or [Spring 2009](https://www.youtube.com/watch?v=Z8oMbOj9IWM)), then [Lecture 2: The Simple Pendulum](https://www.youtube.com/watch?v=-RRYZ-b9NpI) and [Lecture 7: Trajectory Optimization / Underactuated Systems](https://www.youtube.com/watch?v=O_z6su44sIQ) — full free textbook at [underactuated.csail.mit.edu](https://underactuated.csail.mit.edu/).
2. **Hands-On MuJoCo Context:** Watch [Trossen AI — MuJoCo Tutorial](https://www.youtube.com/watch?v=CfE8tC7p3vs) and Kevin Wood's [RL for Robotics (MuJoCo + Gymnasium)](https://www.youtube.com/watch?v=bPtiN8MS-LE) before experimenting with `mujoco_mpc`.

### Try it

- [ ] **Ex 1 (Build & Run MJPC):** Build `mujoco_mpc` on your dual-boot Linux LOQ (follow its CMake/Ninja README) and launch the interactive GUI.
- [ ] **Ex 2 (Play With Cost Weights):** Open the **Humanoid** or **Quadruped** task in MJPC — drag the goal target live and tweak cost weights (e.g., upright torso vs energy) to feel reward shaping *instantly* with zero RL training time!
- [ ] **Ex 3 (MIT Ch. 1–3):** Read MIT *Underactuated Robotics* Ch. 1–3 (Pendulum & Acrobot) to understand why *swinging up* uses energy shaping instead of fighting gravity directly.

---

← [[PythonRobotics Algorithms]]  |  **Next:** [[OpenCV & Camera Calibration]] — Give your robot eyes using your laptop webcam and camera geometry.
