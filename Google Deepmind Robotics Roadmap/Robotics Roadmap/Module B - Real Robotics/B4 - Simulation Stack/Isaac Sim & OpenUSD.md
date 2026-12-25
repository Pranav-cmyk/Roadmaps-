# Isaac Sim & OpenUSD (Photoreal Sim + Synthetic Data)

**You already got Isaac Sim running on your Linux LOQ!** Isaac Sim excels at **photorealistic cameras, RTX ray-traced lighting, ROS 2 bridges, and synthetic perception data** — used directly by Figure-style & warehouse robotics teams.

### MuJoCo vs Isaac Sim (When to Use Each)

- **MuJoCo:** Blazingly fast, crisp contact math, lightweight — best for **control, MPC, RL locomotion, fast iteration**.
- **Isaac Sim (OpenUSD):** Heavy RTX graphics & realistic sensors (depth, LiDAR, cameras) — best for **vision policies, synthetic data generation, sim-to-real camera domain randomization, ROS 2 digital twins**.

**Read / clone:** [NVIDIA Robotics Learning Path (Isaac Sim / Lab)](https://www.nvidia.com/en-us/learn/learning-path/robotics/) · [NVIDIA Omniverse / OpenUSD Docs](https://developer.nvidia.com/omniverse) *(from your canvas!)*

### Watch & learn

1. **Structured Setup Path:** Follow the official [NVIDIA Robotics Learning Path](https://www.nvidia.com/en-us/learn/learning-path/robotics/) and [Isaac Lab 3.0 + Isaac Sim Setup Using UV](https://www.youtube.com/watch?v=sKH-3jV8YaM) on your Linux dual-boot.
2. **ROS 2 Perception Bridge:** Watch [Autonomous Navigation with nvblox, Isaac ROS & Nav2](https://www.youtube.com/watch?v=TDBBP5OYE4Q) to see Isaac Sim camera/LiDAR streams plug straight into ROS 2.

### Try it

- [ ] **Ex 1 (URDF → USD):** Import your custom arm URDF from [[URDF, TF2 & RViz2]] into Isaac Sim and apply joint position drives.
- [ ] **Ex 2 (ROS 2 Bridge):** Stream a virtual RGB camera topic from Isaac Sim straight into **ROS 2 / RViz2** (or Foxglove) and measure frame rate.
- [ ] **Ex 3 (Domain Randomization):** Randomize table lighting, texture color, and object position across 50 rendered frames and save a mini synthetic dataset (RGB + 2D bounding boxes)!

---

← [[MuJoCo Warp (GPU Parallel Sim)]]  |  **Next:** [[Isaac Lab (GPU RL)]] — Run GPU-parallel RL locomotion and manipulation policies with domain randomization.
