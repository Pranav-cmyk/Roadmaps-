# MuJoCo MPC & Underactuated Robotics

**Humanoids are underactuated** (you can't directly apply torque to your pelvis floating in mid-air — you only move via ground contacts!). **MuJoCo MPC (MJPC)** synthesizes real-time humanoid walking, cart-pole swing-up, and hand manipulation by dreaming ahead dozens of steps every frame!

### Driving a Car = Model Predictive Control (MPC)

When you drive, you **mentally simulate** steering choices over the next 2 seconds, pick the best path, turn the wheel for **0.05 seconds**, look at the road *again*, and **re-plan from scratch**. That receding-horizon loop is **MPC**!

**Read / clone:** [MuJoCo MPC / MJPC (`google-deepmind/mujoco_mpc`)](https://github.com/google-deepmind/mujoco_mpc) · [MIT 6.832 Underactuated Robotics (Russ Tedrake — Free Book + Code)](https://underactuated.csail.mit.edu/) · [MIT 6.4210 Robotic Manipulation (Russ Tedrake — Free Book)](https://manipulation.csail.mit.edu/)

### Try it

- [ ] **Ex 1 (Build & Run MJPC):** Build `mujoco_mpc` on your dual-boot Linux LOQ (follow its CMake/Ninja README) and launch the interactive GUI.
- [ ] **Ex 2 (Play With Cost Weights):** Open the **Humanoid** or **Quadruped** task in MJPC — drag the goal target live and tweak cost weights (e.g., upright torso vs energy) to feel reward shaping *instantly* with zero RL training time!
- [ ] **Ex 3 (MIT Ch. 1–3):** Read MIT *Underactuated Robotics* Ch. 1–3 (Pendulum & Acrobot) to understand why *swinging up* uses energy shaping instead of fighting gravity directly.

---

← [[PythonRobotics Algorithms]]  |  **Next:** [[OpenCV & Camera Calibration]] — Give your robot eyes using your laptop webcam and camera geometry.
