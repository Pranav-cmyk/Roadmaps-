# MR Part 1 — C-Space, Frames & FK (Ch. 2–4 + RTB)

*1-Week Module · Module B2 · Goal: Represent 3D rotations/poses without gimbal lock and compute forward kinematics (`q → T`) on real robot arms*

## 1. Introduction

This note covers Chapters 2–4 of *Modern Robotics*: describing a robot's joint angles, representing 3D rotations and poses without gimbal lock, and computing where the hand lands.

> **How to use:** Check off **every individual lecture** as you watch it (~5–10 min each), then run the tiny `robotics-toolbox-python` (`RTB`) follow-up right underneath to see the math move.

> [!tip] Vector order cheat-sheet & Python basics
> *Modern Robotics* puts angular first: `[ω, v]`. Peter Corke's `RTB` / `spatialmath` puts linear first: `[v, ω]`. Need the 8 `NumPy`/`Matplotlib` basics first? Skim [[NumPy & Matplotlib — Bare-Minimum Toolkit]].

**How this builds toward Sim → Humanoid:** Every humanoid joint, camera mount, IMU frame, and target grasp pose lives in `SO(3)` / `SE(3)`. Knowing `C-space` and Forward Kinematics (`FK`) is how you map raw encoder angles into exact 3D hand and foot positions in the world.

---

## 2. Quickstart — Jump Straight to What We're Building

Compute a real 7-DOF Franka Panda arm's exact 3D hand position from its ready joint angles in 4 lines:

```python
import roboticstoolbox as rtb
panda = rtb.models.Panda()
T = panda.fkine(panda.qr)
print("Panda hand (m):", T.t.round(3))
```
**Expected output:** `Panda hand (m): [0.484 0.    0.413]` (roughly half a meter straight in front of the base).

---

## 3. Daily Milestones (1-Week Module)

### Day 1 (~45 min) — Chapter 2: Configuration Space

*Big idea: How many independent numbers (`DOF` = degrees of freedom) do you need to describe where every part of the robot is? That list of numbers is its `C-space` (configuration space).*

- [ ] [Foundations of Robot Motion](https://modernrobotics.northwestern.edu/nu-gm-book-resource/foundations-of-robot-motion/)
- [ ] [2.1. Degrees of Freedom of a Rigid Body](https://modernrobotics.northwestern.edu/nu-gm-book-resource/2-1-degrees-of-freedom-of-a-rigid-body/)
- [ ] [2.2. Degrees of Freedom of a Robot](https://modernrobotics.northwestern.edu/nu-gm-book-resource/) *(on Ch. 2 TOC)*
- [ ] [2.3.1. Configuration Space Topology](https://modernrobotics.northwestern.edu/nu-gm-book-resource/2-3-1-configuration-space-topology/)
- [ ] [2.3.2. Configuration Space Representation](https://modernrobotics.northwestern.edu/nu-gm-book-resource/2-3-2-configuration-space-representation/)
- [ ] [2.4. Configuration and Velocity Constraints](https://modernrobotics.northwestern.edu/nu-gm-book-resource/2-4-configuration-and-velocity-constraints/)
- [ ] [2.5. Task Space and Workspace](https://modernrobotics.northwestern.edu/nu-gm-book-resource/2-5-task-space-and-workspace/)

> **Why it matters:** Before planning a grab, you have to know which points the arm can actually reach without hitting a joint stop.

**Practical Follow-Up — Ch. 2 (`RTB`):**

- [ ] **Run it:** Load a 7-joint `Panda` and check its DOF (`panda.n` = joint count) and joint limits (`panda.qlim` = min/max angle in `rad`, radians). Then sample a tiny 2-joint arm's workspace cloud.

> [!check]- Example + Solution — Ch. 2 (DOF & Workspace)
> ```python
> import numpy as np
> import matplotlib.pyplot as plt
> import roboticstoolbox as rtb
>
> # 1) Every Panda joint adds 1 DOF -> C-space is 7-dimensional
> panda = rtb.models.Panda()
> print("Panda DOF:", panda.n)            # 7
> print("Joint 1 limits (rad):", panda.qlim[:, 0].round(2))
>
> # 2) 2-link arm workspace = every (x, y) the fingertip can reach
> q1 = np.random.uniform(-np.pi / 2, np.pi / 2, 1500)
> q2 = np.random.uniform(0, np.deg2rad(150), 1500)
> x = 0.6 * np.cos(q1) + 0.4 * np.cos(q1 + q2)
> y = 0.6 * np.sin(q1) + 0.4 * np.sin(q1 + q2)
> plt.scatter(x, y, s=3, alpha=0.4); plt.axis("equal"); plt.grid(True)
> plt.title("2R Workspace (limited joints)"); plt.show()
> ```
> **What you see:** `Panda DOF: 7`, plus a crescent-shaped reachable area (task space = `(x, y)` plane; workspace = just the dots the arm can actually touch).

### Day 2 (~45 min) — Chapter 3 (Part 1): Rotations & `SO(3)`

*Big idea: Represent any 3D orientation (`SO(3)` = 3D rotation matrices) and spin velocity (`ω`) cleanly without gimbal lock.*

- [ ] [Introduction to Rigid-Body Motions](https://modernrobotics.northwestern.edu/nu-gm-book-resource/introduction-to-rigid-body-motions/)
- [ ] [3.2.1. Rotation Matrices (Part 1 of 2)](https://modernrobotics.northwestern.edu/nu-gm-book-resource/3-2-1-rotation-matrices-part-1-of-2/)
- [ ] [3.2.1. Rotation Matrices (Part 2 of 2)](https://modernrobotics.northwestern.edu/nu-gm-book-resource/3-2-1-rotation-matrices-part-2-of-2/)
- [ ] [3.2.2. Angular Velocities](https://modernrobotics.northwestern.edu/nu-gm-book-resource/) *(on Ch. 3 TOC)*
- [ ] [3.2.3. Exponential Coordinates of Rotation (Part 1 of 2)](https://modernrobotics.northwestern.edu/nu-gm-book-resource/3-2-3-exponential-coordinates-of-rotation-part-1-of-2/)
- [ ] [3.2.3. Exponential Coordinates of Rotation (Part 2 of 2)](https://modernrobotics.northwestern.edu/nu-gm-book-resource/) *(on Ch. 3 TOC)*

> **Why it matters:** Rotation matrices and exponential coordinates let robots spin smoothly in any 3D direction—unlike Euler angles, which break at gimbal lock.

### Day 3 (~45 min) — Chapter 3 (Part 2): `SE(3)`, Twists & Wrenches

*Big idea: Pack rotation + position into one 4×4 matrix (`SE(3)`), velocity into a **twist** (`ω, v`), and force + torque into a **wrench**.*

- [ ] [3.3.1. Homogeneous Transformation Matrices](https://modernrobotics.northwestern.edu/nu-gm-book-resource/) *(on Ch. 3 TOC)*
- [ ] [3.3.2. Twists (Part 1 of 2)](https://modernrobotics.northwestern.edu/nu-gm-book-resource/3-3-2-twists-part-1-of-2/)
- [ ] [3.3.2. Twists (Part 2 of 2)](https://modernrobotics.northwestern.edu/nu-gm-book-resource/3-3-2-twists-part-2-of-2/)
- [ ] [3.3.3. Exponential Coordinates of Rigid-Body Motion](https://modernrobotics.northwestern.edu/nu-gm-book-resource/3-3-3-exponential-coordinates-of-rigid-body-motion/)
- [ ] [3.4. Wrenches](https://modernrobotics.northwestern.edu/nu-gm-book-resource/) *(on Ch. 3 TOC)*

> **Why it matters:** Chaining `SE3` matrices cancels intermediate frames automatically—the exact math powering ROS 2's TF2 tree.

**Practical Follow-Up — Ch. 3 (`spatialmath` + `RTB`):**

- [ ] **Run it:** Use `SO3.Exp` (matrix exponential; spin 90° around Z), chain `SE3` frames (world → torso → camera), and print `Puma560`'s joint screw twists (`twists()`). Inside the code, `R.R.T @ R.R` checks orthogonality (`.T` = transpose, swaps rows and columns; `@` = matrix multiply).

> [!check]- Example + Solution — Ch. 3 (Frames, Exp & Twists)
> ```python
> import numpy as np
> import roboticstoolbox as rtb
> from spatialmath import SO3, SE3
>
> # 3.2.3: Matrix exponential e^([w] * theta) builds a rotation directly
> R = SO3.Exp([0, 0, np.pi / 2])          # 90 deg around Z
> print("Is valid SO(3)?", np.allclose(R.R.T @ R.R, np.eye(3)))
>
> # 3.3.1: Chain transforms left-to-right (world -> torso -> camera)
> T_world_torso = SE3.Trans(0, 0, 1.0) * SE3.Rz(90, unit="deg")
> T_torso_cam = SE3.Trans(0.2, 0, 0.4)
> T_world_cam = T_world_torso * T_torso_cam
> print("Camera position in world:", T_world_cam.t.round(3))  # [0, 0.2, 1.4]
>
> # 3.3.2: Real screw axes (twists) of a 6-axis robot arm
> puma = rtb.models.DH.Puma560()
> tw, T0 = puma.twists()
> print("Joint 1 twist (v, w):", tw[0].v.round(2), tw[0].w.round(2))
> ```
> **What you see:** `T_world_torso * T_torso_cam` cancels the middle `torso` frame automatically, and `puma.twists()` prints each joint's screw axis.

### Day 4 (~40 min) — Chapter 4: Forward Kinematics (`PoE`)

*Big idea: Multiply each joint's transform together (via `PoE` = Product of Exponentials) to find where the hand lands (`FK`: `q → T`, joint angles to 4×4 hand pose).*

- [ ] [Chapter 4 Autoplay](https://modernrobotics.northwestern.edu/nu-gm-book-resource/chapter-4-autoplay/) *(optional playlist view)*
- [ ] [4.1.1. Product of Exponentials Formula in the Space Frame](https://modernrobotics.northwestern.edu/nu-gm-book-resource/4-1-1-product-of-exponentials-formula-in-the-space-frame/)
- [ ] [4.1.2. Product of Exponentials Formula in the End-Effector Frame](https://modernrobotics.northwestern.edu/nu-gm-book-resource/4-1-2-product-of-exponentials-formula-in-the-end-effector-frame/)
- [ ] [Forward Kinematics Example](https://modernrobotics.northwestern.edu/nu-gm-book-resource/forward-kinematics-example/)

> **Why it matters:** Product of Exponentials (`PoE`) skips messy DH-parameter frame gymnastics—you only need each joint's screw axis in the home pose `T0`.

**Practical Follow-Up — Ch. 4 (`RTB`):**

- [ ] **Run it:** Build your own 3-joint arm in 2 lines with `ET` (Elementary Transform — one shift like `tz` or rotation like `Rz`), move it to `[0, 0.5, -0.5]`, and compare with `Panda().fkine()` (computes `FK`).

> [!check]- Example + Solution — Ch. 4 (Build & Move an Arm)
> ```python
> import roboticstoolbox as rtb
> from roboticstoolbox import ET, Robot
>
> # Chain elementary transforms: go up 0.3m, rotate Z, tilt Y, go 0.4m, tilt Y, go 0.3m
> e = ET.tz(0.3) * ET.Rz() * ET.Ry() * ET.tx(0.4) * ET.Ry() * ET.tx(0.3)
> arm = Robot(e, name="My3R")
>
> T_tip = arm.fkine([0.0, 0.5, -0.5])
> print("My3R hand position (m):", T_tip.t.round(3))
>
> # Same fkine() call works on real robot models:
> panda = rtb.models.Panda()
> print("Panda ready pos (m):  ", panda.fkine(panda.qr).t.round(3))
> # Uncomment to view it in 3D locally:
> # arm.plot([0.0, 0.5, -0.5], backend="pyplot", block=True)
> ```
> **What you see:** `arm.fkine(q)` returns the exact 4×4 hand pose for any joint angles you pass in.

### Day 5 (~20 min) — Week 1 Review

- [ ] Double-check vector ordering: *Modern Robotics* uses `[ω, v]`, `RTB`/`spatialmath` uses `[v, ω]`.
- [ ] **Focus:** confirming `C-space → SE(3) → FK` intuition with zero memorized derivations needed.
- [ ] **Done:** Ready to flip FK around and compute Jacobians & IK in Part 2!

> **Why it matters:** Spotting the `[ω, v]` vs `[v, ω]` convention difference early prevents one of the most common sign/axis bugs in robotics code.

---

## 4. Key Terms Used

| Term / Symbol | Plain-English meaning |
|---|---|
| `RTB` | Robotics Toolbox for Python (`robotics-toolbox-python`) |
| `spatialmath` | Python math library bundled with `RTB` for 3D rotations and poses |
| `DOF` | Degrees of freedom — independent numbers needed to describe robot pose |
| `C-space` | Configuration space — the list of all joint angles describing the robot |
| `TOC` | Table of contents (the chapter index page on the course site) |
| `q` / `q1`, `q2` / `qr` | Joint angle(s) / Panda arm's built-in ready pose |
| `panda.n` / `qlim` | Number of joints (`DOF`) / lower and upper joint angle limits |
| `rad` / `deg` | Radians / degrees (angle units; `180° = π rad`) |
| `SO(3)` / `SO3.Exp` | Set of 3D rotation matrices; `Exp` turns axis-angle spin into a rotation |
| `SE(3)` / `SE3` | Set of 4×4 pose matrices (3D rotation + 3D position) |
| `R` / `.T` / `@` | 3×3 rotation matrix / transpose (swaps rows and columns) / matrix multiply |
| `T` / `T.t` / `T0` | 4×4 transform matrix / `[x, y, z]` position inside `T` / home pose at `q = 0` |
| `ω` (`w`) / `v` | Angular velocity (spin speed/axis) / linear velocity (straight-line speed) |
| `twist` | Combined spin + linear velocity (`[ω, v]` or `[v, ω]`), or a joint's screw axis |
| `wrench` | Combined torque + force vector acting on a body |
| `e^([w] * theta)` / `θ` | Matrix exponential turning spin axis `w` and angle `θ` into a rotation |
| `Rz`, `Ry` / `Trans`, `tz`, `tx` | Rotate about Z or Y axis / shift in 3D, along Z, or along X |
| `twists()` | Returns each joint's screw axis (`v`, `w`) and home pose `T0` |
| `FK` / `fkine()` | Forward Kinematics (`q → T`) — joint angles to hand pose |
| `PoE` | Product of Exponentials — multiplying joint screw exponentials for FK |
| `ET` / `Robot` | Elementary Transform (one shift or rotation) / robot built from `ET`s |
| `2R` / `3R` | 2-joint / 3-joint revolute (rotating) robot arm |
| `m` | Meters (distance unit) |

---

## 5. Next Module

← [[Modern Robotics (Kinematics & Dynamics)]]  |  **Next:** [[MR Part 2 — Jacobians, IK & Closed Chains (Ch. 5–7 + RTB)]] — Turn joint speeds into hand speeds, solve IK, and close mechanical loops.
