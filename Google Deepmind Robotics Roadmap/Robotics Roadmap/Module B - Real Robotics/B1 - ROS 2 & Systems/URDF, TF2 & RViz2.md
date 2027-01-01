# URDF, TF2 & RViz2

*1-Week Module · Module B1 · Goal: Model a multi-link robot arm in URDF, inspect its live TF2 frame tree, and compare URDF with MuJoCo MJCF*

## 1. Introduction

**URDF** (Unified Robot Description Format) describes a robot's links, joints, masses, and collision shapes; **TF2** tracks live 3D frame transforms over time; **RViz2** displays the robot and sensors in 3D.

Think of the **TF Tree** as a family tree of coordinate frames:

`odom → base_link → torso → shoulder → elbow → wrist → gripper_tip`

Query `gripper_tip` in `camera_optical_frame`, and **TF2** chains every timestamped **4×4 transform** (rotation + translation matrix) along the tree automatically.

**How this builds toward Sim → Humanoid:** Every simulator (Gazebo, Isaac Sim, MuJoCo), planner (MoveIt 2), and visualizer reads your robot's geometry and mass from URDF/MJCF. Getting frame conventions and inertias right once prevents silent bugs in every downstream controller and RL policy.

**Read / clone:** [ROS 2 Jazzy — Building a Visual Robot Model with URDF](https://docs.ros.org/en/jazzy/Tutorials/Intermediate/URDF/Building-a-Visual-Robot-Model-with-URDF-from-Scratch.html) · [ROS 2 Jazzy — Intermediate Tutorials (TF2 & RViz)](https://docs.ros.org/en/jazzy/Tutorials/Intermediate.html)

---

## 2. Quickstart — Jump Straight to What We're Building

Validate a URDF and immediately see the root-to-tip frame chain:

```bash
check_urdf ~/ros2_ws/my_arm.urdf
ros2 launch urdf_tutorial display.launch.py model:=$HOME/ros2_ws/my_arm.urdf
```
**Expected output:** `Successfully Parsed XML` with `root Link: base_link`, and RViz2 opens with interactive joint sliders moving the 3-link arm.

---

## 3. Daily Milestones (1-Week Module)

### Day 1 (~45 min) — URDF Basics & RViz2

- [ ] Watch [URDF Modeling (Jazzy)](https://www.youtube.com/watch?v=Nwr4VvJ17uM), skim [URDF Basics](https://www.youtube.com/watch?v=6vW-iJil6q4) & URDF/RViz in [Kevin Wood ROS 2](https://www.youtube.com/watch?v=HJAE5Pk8Nyw) *(relevant segment, ≤ 20 min)*.
- [ ] **Focus:** `<visual>`/`<collision>`/`<inertial>`, `<origin>` vs `<axis>`, and joint types (`revolute` vs `fixed`).
- [ ] **Done:** **Ex 1** sliders move `my_arm.urdf` in RViz2.

> **Why it matters:** Every simulator, motion planner, and visualizer in ROS 2 reads the exact same URDF — one typo in mass or joint axis breaks everything downstream.

**Try it:**

- [ ] **Ex 1 (Build a 3-Link Arm URDF):** Create a `my_arm.urdf` with base + 2 revolute (hinge) joints + a camera link, and drag sliders in `joint_state_publisher_gui` inside **RViz2** (ROS 2 3D viewer).

> **Solution (Solution — Ex 1):** [[URDF, TF2 & RViz2 — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

### Day 2 (~45 min) — TF2 & `robot_state_publisher`

- [ ] Watch [TF/TF2 Explained](https://www.youtube.com/watch?v=_t4HZ8r_qFM) + [URDF TFs with RSP](https://www.youtube.com/watch?v=V_C8Cmv4fgk).
- [ ] **Focus:** single-parent tree, `/tf` vs `/tf_static`, and camera **optical frame** (`Z` fwd, `X` right, `Y` down).
- [ ] **Done:** **Ex 2** `view_frames` shows one root tree down to `camera_optical_frame`.

> **Why it matters:** 80% of "my robot's camera points backward" bugs come from forgetting the `REP-103` optical frame rotation.

**Try it:**

- [ ] **Ex 2 (Inspect the TF Tree):** Generate a live **TF** (coordinate-frame) graph PDF (`ros2 run tf2_tools view_frames`) and verify there are no disconnected roots or cycles.

> **Solution (Solution — Ex 2):** [[URDF, TF2 & RViz2 — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

### Day 3 (~35 min) — Xacro Macros & Reusable Links

- [ ] Watch [URDF, Xacro & tf2](https://www.youtube.com/watch?v=tEVa6h8OxgQ).
- [ ] **Focus:** replacing repeated `<link>` blocks with `xacro` properties and macros.
- [ ] **Done:** you can explain why humanoids use `xacro` for mirrored left/right arms and legs.

> **Why it matters:** Hand-editing 30 duplicate humanoid links guarantees typos; `xacro` lets you parameterize link lengths, masses, and left/right signs once.

### Day 4 (~30 min) — URDF vs MuJoCo MJCF

- [ ] **Focus:** `check_urdf`, `tf2_echo`, and **URDF** vs MuJoCo **MJCF** (XML format).
- [ ] **Done:** **Ex 3** complete (3 differences memorized).

> **Why it matters:** ROS 2 stacks speak URDF/xacro while RL simulators like MuJoCo speak MJCF — knowing how they differ prevents silent angle-unit and inertia bugs.

**Try it:**

- [ ] **Ex 3 (URDF → MJCF Awareness):** Compare a simple URDF side-by-side with a MuJoCo XML (`.xml` **MJCF**, MuJoCo's native format) file from `mujoco_menagerie` — list 3 differences (e.g., collision/inertial defaults, actuator definitions, closed kinematic loops).

> **Solution (Solution — Ex 3):** [[URDF, TF2 & RViz2 — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

### Day 5 (~20 min) — Frame & Inertia Sanity Check

- [ ] Double-check `my_arm.urdf` visually in RViz2 with **TF** axes enabled and confirm every joint rotates around the expected axis (`+Y` pitch).
- [ ] **Focus:** matching `<visual>`, `<collision>`, and `<inertial>` origins before attaching controllers.
- [ ] **Done:** Clean, validated URDF ready for `ros2_control`.

> **Why it matters:** Catching a misaligned inertia or flipped joint axis in RViz2 takes 30 seconds; catching it on a powered robot arm costs a broken gearbox.

---

## 4. Key Terms Used

| Term / Symbol | Plain-English meaning |
|---|---|
| `URDF` | Unified Robot Description Format — XML file defining rigid parts (links), joints, and inertia |
| `TF2` | Transform Library 2 — ROS 2 system maintaining a live tree of timestamped 3D coordinate frames |
| `RViz2` | ROS 2's built-in 3D visualizer for robot models, sensors, and coordinate axes |
| `4×4 transform` | Homogeneous matrix combining 3D rotation and translation between two frames |
| `<visual>` / `<collision>` / `<inertial>` | URDF tags for appearance, simplified collision shape, and mass/inertia properties |
| `<origin>` / `<axis>` | Position/angle offset (`xyz` m, `rpy` rad) and the axis a joint rotates or slides around |
| `xyz` / `rpy` | 3D offset in meters / Roll-Pitch-Yaw rotations in radians (`1.5708 rad ≈ 90°`) |
| `ixx`, `iyy`, `izz`, `ixy`, `ixz`, `iyz` | Moments and products of inertia — how mass resists rotation around each axis |
| `revolute` / `fixed` | Joint types: rotates within limits vs rigidly welded together |
| `robot_state_publisher` (`RSP`) | Node reading URDF + joint angles and publishing live frame transforms to TF2 |
| `/tf` vs `/tf_static` | Moving joint transforms (continuous stream) vs fixed mounts (published once) |
| `REP-103` / `optical frame` | ROS axis standard: body frames use X-fwd/Z-up; camera optical frames use Z-fwd, X-right, Y-down |
| `joint_state_publisher_gui` | Slider GUI to manually move joints and test a URDF in RViz2 |
| `check_urdf` / `view_frames` / `tf2_echo` | CLI tools to validate URDF, draw the TF tree PDF, and print the transform between two frames |
| `xacro` | XML Macros — templating tool adding variables, math, and reusable blocks to simplify URDFs |
| `MJCF` | MuJoCo XML format — native MuJoCo robot description supporting closed loops and actuators |
| `mujoco_menagerie` | Google DeepMind's library of ready-to-use MJCF models for real robots |
| `solref` / `solimp` / `condim` | MuJoCo contact-solver settings tuning stiffness, softness, and friction dimensions |
| `inertiafromgeom="auto"` | MuJoCo attribute auto-calculating mass/inertia from geometry shapes |
| `rad` | Radians (angle unit; `π rad = 180°`) |

---

## 5. Next Module

← [[Modern C++ & CMake for Robotics]]  |  **Next:** [[ros2_control & Hardware Interfaces]] — Abstract motor drivers cleanly behind hardware-agnostic controllers.
