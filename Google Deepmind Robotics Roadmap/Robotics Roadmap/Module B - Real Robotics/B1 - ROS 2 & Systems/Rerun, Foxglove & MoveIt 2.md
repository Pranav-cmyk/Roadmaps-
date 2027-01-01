# Rerun, Foxglove & MoveIt 2

*1-Week Module · Module B1 · Goal: Debug multimodal robot data on a synced timeline and plan collision-free arm motion with MoveIt 2*

## 1. Introduction

**Rerun** and **Foxglove** let you inspect synced camera, 3D, and motor data on one timeline; **MoveIt 2** is the open-source standard for planning collision-free robot arm motion.

Instead of searching through `std::cout` (raw terminal prints) after a dropped mug, scrub the timeline back to `t = 4.25 s` to inspect **camera frame + torque spike + planned vs actual pose** synced to the millisecond.

**How this builds toward Sim → Humanoid:** Complex manipulation and humanoid failures are almost never obvious from logs alone. Time-synced 3D visualization plus collision-free planning lets you diagnose sim-to-real mismatches fast and safely plan upper-body reaches.

**Read / clone:** [Rerun — Fast Multimodal Robotics Visualizer](https://rerun.io/) · [Foxglove — Robot Data & Telemetry Studio](https://foxglove.dev/) · [MoveIt 2 Motion Planning Docs](https://moveit.picknik.ai/)

---

## 2. Quickstart — Jump Straight to What We're Building

Pop open a live Rerun viewer plotting a 1-second joint wave in 6 lines of Python:

```python
import math, rerun as rr
rr.init("hello_joint", spawn=True)
for i in range(60):
    rr.set_time_seconds("sim_time", i * 0.02)
    rr.log("joints/shoulder", rr.Scalars(math.sin(i * 0.1)) if hasattr(rr, "Scalars") else rr.Scalar(math.sin(i * 0.1)))
```
**Expected output:** Rerun desktop viewer opens with an interactive sine-wave plot you can scrub across `sim_time`.

---

## 3. Daily Milestones (1-Week Module)

### Day 1 (~35 min) — Rerun Multimodal Logging

- [ ] Watch [Intro to Rerun](https://www.youtube.com/watch?v=kzafl642qqs).
- [ ] **Focus:** static vs timeline logs (`rr.set_time`), entity paths (`world/cloud`, `camera/rgb`, `joints/shoulder`).
- [ ] **Done:** **Ex 1** scrubs synced 3D cloud, video, and sine curve.

> **Why it matters:** Seeing video, 3D geometry, and joint plots move together makes perception and timing bugs obvious in seconds.

**Try it:**

- [ ] **Ex 1 (First Rerun Log):** `pip install rerun-sdk` and log a 3D animated point cloud + your webcam image + a live sine-wave joint angle scalar curve in one Python viewer.

> **Solution (Solution — Ex 1):** [[Rerun, Foxglove & MoveIt 2 — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

### Day 2 (~30 min) — Foxglove & WebSocket Bridge

- [ ] Watch [Foxglove 5-Min Intro](https://www.youtube.com/watch?v=jtmoPsVd2vg) + [Web Monitoring](https://www.youtube.com/watch?v=S0dwRNwI050).
- [ ] **Focus:** `foxglove_bridge` **WebSocket** (`8765`) bypassing multicast **DDS** (ROS 2 discovery) issues.
- [ ] **Done:** **Ex 2** plots `/sim/joint_states` live.

> **Why it matters:** Connecting to a robot over Wi-Fi/LAN without fighting DDS multicast saves major frustration on real hardware like your RPi 5.

**Try it:**

- [ ] **Ex 2 (Foxglove ROS 2 Bridge):** Connect Foxglove to your running ROS 2 topics via `foxglove_bridge` (works over **LAN** [local network] to your **RPi 5** too!).

> **Solution (Solution — Ex 2):** [[Rerun, Foxglove & MoveIt 2 — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

### Day 3 (~45 min) — MoveIt 2 Pipeline Architecture

- [ ] Watch [MoveIt 2 Crash Course](https://www.youtube.com/watch?v=-xDyxxRiW7M) *(Part 1: first 40 min)*.
- [ ] **Focus:** **FCL** (collision checks), **KDL/TRAC-IK** (inverse kinematics), **OMPL RRT-Connect** (path planning), and time parameterization.
- [ ] **Done:** you can trace the flow from target gripper pose → IK → collision-free path → timed joint trajectory.

> **Why it matters:** MoveIt 2 bundles collision checking, IK, and trajectory smoothing — letting you prototype manipulation safely in sim before moving real joints.

### Day 4 (~40 min) — MoveIt 2 Quickstart in RViz2

- [ ] **Focus:** interactive planning scene obstacles, `OMPLPlanner` / `RRTConnect`, and **Plan & Execute**.
- [ ] **Done:** **Ex 3** Panda arm plans cleanly around a collision box.

> **Why it matters:** Adding a real obstacle and watching the planner reroute builds instant intuition for how collision-free arm control behaves near limits.

**Try it:**

- [ ] **Ex 3 (MoveIt 2 Quickstart):** Run the MoveIt 2 Panda arm demo in **RViz2** (ROS 2's 3D viewer), drag the interactive 3D gripper marker around an obstacle, and watch **OMPL (RRT-Connect)** (sampling-based path planner) solve collision-free joint trajectories!

> **Solution (Solution — Ex 3):** [[Rerun, Foxglove & MoveIt 2 — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

### Day 5 (~25 min) — Jazzy Config & Pick-and-Place Preview

- [ ] Bookmark & skim [Jazzy Config](https://www.youtube.com/watch?v=c2Cm5bYHNFo) *(first 15 min)* & [Pick & Place](https://www.youtube.com/watch?v=SqVqyGrzpag) *(first 15 min)*.
- [ ] **Focus:** how your custom URDF maps into MoveIt Setup Assistant and pick-and-place stages.
- [ ] **Done:** B1 tooling stack complete—ready to move into Module B2 robotics math!

> **Why it matters:** Knowing how to configure your own robot in MoveIt 2 connects B1's ROS 2 infrastructure directly to B2's kinematics and grasping math.

---

## 4. Key Terms Used

| Term / Symbol | Plain-English meaning |
|---|---|
| `Rerun` | Code-first visualizer for logging 3D clouds, images, and plots onto one synced timeline |
| `Foxglove` | Desktop/web studio for live ROS 2 telemetry, plotting, and bag replay |
| `MoveIt 2` | Standard open-source ROS 2 framework for collision-free arm motion planning |
| `std::cout` | Standard C++ terminal text printing (hard to line up with images or torques) |
| `t` / `sim_time` | Elapsed simulation timestamp (seconds) syncing every logged panel |
| `rr.set_time` / `set_time_seconds` | Rerun calls stamping subsequent logs onto a named clock timeline |
| `DDS` | Data Distribution Service — ROS 2's peer-to-peer layer (multicast often breaks over Wi-Fi) |
| `foxglove_bridge` / `WebSocket` | ROS 2 node streaming topics over one TCP port (`8765`), bypassing DDS multicast issues |
| `LAN` / `TCP` / `ufw` | Local Area Network / reliable network transport / Ubuntu Firewall (`8765/tcp`) |
| `RPi 5` (`<RPI5_IP>`) | Raspberry Pi 5 onboard computer and its local network IP address |
| `RViz2` | ROS 2's built-in 3D viewer for robot arms, frames, and MoveIt 2 markers |
| `FCL` | Flexible Collision Library — geometry engine checking link/obstacle collisions |
| `KDL` / `TRAC-IK` | Inverse Kinematics (IK) solvers finding joint angles for a target gripper pose |
| `OMPL` | Open Motion Planning Library — randomized path planners used by MoveIt 2 |
| `RRT-Connect` | Fast two-tree sampling planner growing from start and goal around obstacles |
| `Time parameterization` | Assigning safe speeds and accelerations to a geometric path |
| `BGR` / `RGB` | Color order: OpenCV captures Blue-Green-Red; Rerun expects Red-Green-Blue |
| `R` / `R.T` | 3×3 rotation matrix and its transpose spinning the 3D point cloud |
| `q` / `rad` | Joint angle in radians (π rad = 180°) |

---

## 5. Next Module

← [[SLAM Toolbox & Nav2]]  |  **Next:** [[Modern Robotics (Kinematics & Dynamics)]] — Ground all that middleware in the formal kinematics and dynamics behind motion.
