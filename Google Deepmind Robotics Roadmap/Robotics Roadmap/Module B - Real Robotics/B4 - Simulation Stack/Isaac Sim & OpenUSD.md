# Isaac Sim & OpenUSD (Photoreal Sim + Synthetic Data)

> [!note] Status: **Deferred** ([[2027-2028 Master Plan]])
> MuJoCo is enough for **Phases 0–5**. Return to Isaac Sim only after passing Phase 4.


*1-Week Module · Module B4 (Simulation Stack) · Goal: Import URDFs into OpenUSD, stream RTX cameras to ROS 2, and generate synthetic labeled datasets*

## 1. Introduction

**Isaac Sim** is NVIDIA's heavy-duty robot simulator built for **photorealistic cameras, RTX lighting, ROS 2 bridges, and synthetic perception data** — running directly on your Linux LOQ laptop.

In our **Sim → Humanoid** path, Isaac Sim complements MuJoCo:
- **MuJoCo:** Fast, crisp contacts, lightweight — **control, `MPC`, `RL` locomotion, fast iteration**.
- **Isaac Sim (`OpenUSD`):** Heavy `RTX` graphics & sensors (depth, `LiDAR`, `RGB`) — **vision policies, synthetic data, camera domain randomization, `ROS 2` digital twins**.

**Read / clone:** [NVIDIA Robotics Learning Path (Isaac Sim / Lab)](https://www.nvidia.com/en-us/learn/learning-path/robotics/) · [NVIDIA Omniverse / OpenUSD Docs](https://developer.nvidia.com/omniverse) *(from your canvas!)*

## 2. Quickstart — Jump Straight to What We're Building

Here is the core end-of-week check — once Isaac Sim publishes its virtual `RGB` camera onto `ROS 2`, your exact perception code reads live simulated frames like a real hardware camera:

```bash
export ROS_DOMAIN_ID=42
ros2 topic hz /sim_camera/rgb
```

**Expected output:** `25–30 Hz` at `640×480` on RTX 4060 (viewable live via RViz2 `Image` display).

## 3. Daily Milestones (1-Week Module)

### Day 1 (~40 min) — Setup & OpenUSD

- [ ] Watch [UV Setup](https://www.youtube.com/watch?v=sKH-3jV8YaM) (`<= 15 min`), skim [NVIDIA Robotics Learning Path](https://www.nvidia.com/en-us/learn/learning-path/robotics/) (USD/Import), and bookmark [NVIDIA Omniverse / OpenUSD Docs](https://developer.nvidia.com/omniverse).
- [ ] Focus on `USD` hierarchy (`Prims`, `Xforms`, `Articulation Root`) and `DriveAPI` `stiffness`/`damping` converted from `URDF`.
- [ ] Done when **Ex 1** makes your imported arm move smoothly in the Physics Inspector.

> **Why it matters:** Every robot you bring into Isaac Sim lives as a `USD` tree of `Prims` with motor `DriveAPI` settings. Understanding that structure prevents exploding joints or limp arms when you press Play.

**Try it:**

- [ ] **Ex 1 (URDF → USD):** Import your custom arm `URDF` (XML robot description) from [[URDF, TF2 & RViz2]] into Isaac Sim (`USD` scene format) and apply joint position drives (`DriveAPI`).

> **Solution (Solution — Ex 1):** [[Isaac Sim & OpenUSD — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

---

### Day 2 (~40 min) — ROS 2 Bridge & Replicator

- [ ] Watch [nvblox, Isaac ROS & Nav2](https://www.youtube.com/watch?v=TDBBP5OYE4Q) (`OmniGraph` bridge section, `<= 30 min`).
- [ ] Focus on `isaacsim.ros2.bridge`, `ROS_DOMAIN_ID`, and `omni.replicator.core` generating `RGB` + 2D bounding boxes (`bboxes`).
- [ ] Done when **Ex 2** measures your live topic `Hz` and **Ex 3** saves 50 randomized frames.

> **Why it matters:** Streaming virtual cameras over `ROS 2` lets you test your exact perception code before buying hardware, and Replicator produces free, perfectly labeled training images with zero manual tagging.

**Try it:**

- [ ] **Ex 2 (ROS 2 Bridge):** Stream a virtual `RGB` camera topic from Isaac Sim straight into **ROS 2 / RViz2** (or Foxglove) and measure frame rate (`Hz`).

> **Solution (Solution — Ex 2):** [[Isaac Sim & OpenUSD — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

- [ ] **Ex 3 (Domain Randomization):** Randomize table lighting, texture color, and object position across 50 rendered frames and save a mini **synthetic dataset** (simulated `RGB` + 2D bounding boxes)!

> **Solution (Solution — Ex 3):** [[Isaac Sim & OpenUSD — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

---

### Day 3–7 (~15–30 min/day, Optional Stretch) — Verify Your Digital Twin

- [ ] **Day 3–4:** Open a few saved `rgb_*.png` images from `./synth_dataset_50/` and plot their 2D bounding boxes to verify alignment.
- [ ] **Day 5–7:** Save `my_arm.usd` cleanly and record your `/sim_camera/rgb` frame rate at `640×480` on RTX 4060.

> **Why it matters:** Spot-checking synthetic labels right away prevents training a downstream vision policy on misaligned boxes or blank frames.

## 4. Key Terms Used

| Term / Symbol | Plain-English meaning |
|---|---|
| `OpenUSD` / `USD` | **Universal Scene Description** — Pixar/NVIDIA 3D scene format used by Isaac Sim for robots, lights, and materials |
| `RTX` | NVIDIA's ray-traced graphics engine for realistic shadows, reflections, and virtual cameras |
| `LiDAR` | Laser distance scanner that measures 3D surroundings as a point cloud |
| `RGB` | Standard Red-Green-Blue color camera image |
| `MPC` / `RL` | **Model Predictive Control** (look-ahead math planner) and **Reinforcement Learning** (trial-and-error policy training) |
| `DR` (Domain randomization) | Randomly changing lighting, colors, and object positions so perception models work in the real world |
| `Synthetic data` | Labeled camera images generated inside a simulator instead of photographed and tagged by hand |
| `Digital twin` | A virtual copy of a real robot and room wired to the same `ROS 2` topics |
| `URDF` | **Unified Robot Description Format** — XML file describing a robot's links, joints, and shapes |
| `Prim` | Any object node in a USD scene tree (robot, link, joint, camera, light) |
| `Xform` | A transform node in USD storing position, rotation, and scale |
| `Articulation Root` | USD marker telling the physics engine where a jointed robot tree begins |
| `RevoluteJoint` | A hinge joint that spins around one axis |
| `DriveAPI` | USD motor settings controlling joint `stiffness` (spring pull toward target) and `damping` (braking) |
| `OmniGraph` | Isaac Sim's visual node-wiring system used to connect playback ticks, cameras, and `ROS 2` |
| `ROS 2` / `isaacsim.ros2.bridge` | Robot middleware and the Isaac Sim extension that publishes simulated sensors onto `ROS 2` topics |
| `ROS_DOMAIN_ID` | Group ID number (`42`) so `ROS 2` programs on the same network see each other |
| `Hz` | Cycles (frames) per second — `30 Hz` means 30 camera images published every second |
| `RViz2` / `Foxglove` | Tools for viewing live `ROS 2` camera streams and 3D robot views |
| `omni.replicator.core` | Isaac Sim's tool for automating randomized rendering and saving labeled datasets |
| `2D bboxes` | Tight 2D bounding boxes saved automatically around rendered objects (`bounding_box_2d_tight`) |
| `nvblox` / `Nav2` | NVIDIA's fast 3D mapping library (`nvblox`) and `ROS 2` navigation stack (`Nav2`) |
| `UV` (`uv`) | Fast Python package and virtual-environment tool |

## 5. Next Module

← [[MuJoCo Warp (GPU Parallel Sim)]]  |  **Next:** [[Isaac Lab (GPU RL)]] — Run GPU-parallel RL locomotion and manipulation policies with domain randomization.
