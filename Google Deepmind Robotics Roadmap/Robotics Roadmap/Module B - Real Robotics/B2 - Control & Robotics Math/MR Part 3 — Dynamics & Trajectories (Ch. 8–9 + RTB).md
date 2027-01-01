# MR Part 3 — Dynamics & Trajectories (Ch. 8–9 + RTB)

*1-Week Module · Module B2 · Goal: Compute real motor torques (`M·q̈ + C·q̇ + g`) and plan smooth, jerk-free arm trajectories*

## 1. Introduction

This note covers Chapters 8–9 of *Modern Robotics*: computing the motor torques needed to move a heavy robot arm and planning smooth, jerk-free motion curves between poses.

> **How to use:** Check off **each lecture video** as you go, then run the short `robotics-toolbox-python` (`RTB`) follow-up to compute real motor torques and smooth arm paths.

**How this builds toward Sim → Humanoid:** Physics engines like MuJoCo solve these exact rigid-body dynamics equations thousands of times per second. Knowing gravity hold torque (`g(q)`), inertia (`M(q)`), and smooth quintic paths lets you size real motors and avoid violent motion commands.

---

## 2. Quickstart — Jump Straight to What We're Building

Print the exact motor torques required just to hold a `Puma560` arm still against gravity in 3 lines:

```python
import numpy as np, roboticstoolbox as rtb
puma = rtb.models.DH.Puma560().nofriction()
print("Gravity hold torques (Nm):", np.round(puma.gravload(puma.qn), 2))
```
**Expected output:** 6 torque values (in `Nm`) with Joint 2 (the shoulder) working hardest against gravity.

---

## 3. Daily Milestones (1-Week Module)

### Day 1 (~35 min) — Chapter 8 (Part 1): Lagrangian Dynamics & Mass Matrix

*Big idea: How hard must the motors push to move a real heavy arm? $\tau = M(q)\ddot{q} + C(q,\dot{q})\dot{q} + g(q)$, where `τ` = motor torque, `M(q)` = mass/inertia matrix, `C` = Coriolis/centrifugal term, `g(q)` = gravity torque, and `q` / `q̇` / `q̈` = joint angle / speed / acceleration.*

- [ ] [Chapter 8 Autoplay](https://modernrobotics.northwestern.edu/nu-gm-book-resource/chapter-8-autoplay/) *(optional playlist view)*
- [ ] [8.1. Lagrangian Formulation of Dynamics (Part 1 of 2)](https://modernrobotics.northwestern.edu/nu-gm-book-resource/chapter-8-1-lagrangian-formulation-of-dynamics-part-1-of-2/)
- [ ] [8.1. Lagrangian Formulation of Dynamics (Part 2 of 2)](https://modernrobotics.northwestern.edu/nu-gm-book-resource/8-1-lagrangian-formulation-of-dynamics-part-2-of-2/)
- [ ] [8.1.3. Understanding the Mass Matrix](https://modernrobotics.northwestern.edu/nu-gm-book-resource/8-1-3-understanding-the-mass-matrix/)

> **Why it matters:** A robot's effective inertia changes completely when its arm stretches out vs tucks in—`M(q)` captures that exact physics.

### Day 2 (~30 min) — Chapter 8 (Part 2): Single Rigid Body & Newton-Euler

- [ ] [8.2. Dynamics of a Single Rigid Body (Part 1 of 2)](https://modernrobotics.northwestern.edu/nu-gm-book-resource/8-2-dynamics-of-a-single-rigid-body-part-1-of-2/)
- [ ] [8.2. Dynamics of a Single Rigid Body (Part 2 of 2)](https://modernrobotics.northwestern.edu/nu-gm-book-resource/chapter-8-autoplay/) *(in Ch. 8 Autoplay)*
- [ ] [8.3. Newton-Euler Inverse Dynamics](https://modernrobotics.northwestern.edu/nu-gm-book-resource/8-3-newton-euler-inverse-dynamics/)

> **Why it matters:** Recursive Newton-Euler (`rne`) scales linearly with joint count—making real-time inverse dynamics fast even for 30-DOF humanoids.

### Day 3 (~45 min) — Chapter 8 (Part 3): Forward, Task-Space & Constrained Dynamics

- [ ] [8.5. Forward Dynamics of Open Chains](https://modernrobotics.northwestern.edu/nu-gm-book-resource/8-5-forward-dynamics-of-open-chains/)
- [ ] [8.6. Dynamics in the Task Space](https://modernrobotics.northwestern.edu/nu-gm-book-resource/chapter-8-autoplay/) *(in Ch. 8 Autoplay)*
- [ ] [8.7. Constrained Dynamics](https://modernrobotics.northwestern.edu/nu-gm-book-resource/8-7-constrained-dynamics/)
- [ ] [8.9. Actuation, Gearing, and Friction](https://modernrobotics.northwestern.edu/nu-gm-book-resource/chapter-8-autoplay/) *(in Ch. 8 Autoplay)*

> **Why it matters:** Tells you how strong a motor you need to buy so the arm doesn't sag under its own weight (or overheat lifting a mug).

**Practical Follow-Up — Ch. 8 (`RTB`):**

- [ ] **Run it:** Load `Puma560` (ships with full link masses & inertias), print the torques needed just to **hold still against gravity** (`gravload`), and confirm `M·q̈ + C·q̇ + g == rne` (`rne` = fast Recursive Newton-Euler; bonus uses `fdyn` = forward dynamics).

> **Solution (Example + Solution — Ch. 8 (Gravity, Mass Matrix & `rne`)):** [[MR Part 3 — Dynamics & Trajectories (Ch. 8–9 + RTB) — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

### Day 4 (~35 min) — Chapter 9 (Part 1): Point-to-Point & Via-Point Trajectories

*Big idea: Turn "start here, end there" into a smooth curve (e.g., a `quintic` 5th-degree polynomial) with gentle speed and acceleration so motors don't jerk.*

- [ ] [Chapter 9 Autoplay](https://modernrobotics.northwestern.edu/nu-gm-book-resource/chapter-9-autoplay/) *(optional playlist view)*
- [ ] [9.1 and 9.2. Point-to-Point Trajectories (Part 1 of 2)](https://modernrobotics.northwestern.edu/nu-gm-book-resource/9-1-and-9-2-point-to-point-trajectories-part-1-of-2/)
- [ ] [9.1 and 9.2. Point-to-Point Trajectories (Part 2 of 2)](https://modernrobotics.northwestern.edu/nu-gm-book-resource/9-1-and-9-2-point-to-point-trajectories-part-2-of-2/)
- [ ] [9.3. Polynomial Via Point Trajectories](https://modernrobotics.northwestern.edu/nu-gm-book-resource/chapter-9-autoplay/) *(in Ch. 9 Autoplay)*

> **Why it matters:** Instant step commands saturate motors and shake gears apart; smooth polynomial paths give gentle starts and stops automatically.

### Day 5 (~35 min) — Chapter 9 (Part 2): Time-Optimal Time Scaling

- [ ] [9.4. Time-Optimal Time Scaling (Part 1 of 3)](https://modernrobotics.northwestern.edu/nu-gm-book-resource/9-4-time-optimal-time-scaling-part-1-of-3/)
- [ ] [9.4. Time-Optimal Time Scaling (Part 2 of 3)](https://modernrobotics.northwestern.edu/nu-gm-book-resource/9-4-time-optimal-time-scaling-part-2-of-3/)
- [ ] [9.4. Time-Optimal Time Scaling (Part 3 of 3)](https://modernrobotics.northwestern.edu/nu-gm-book-resource/chapter-9-autoplay/) *(in Ch. 9 Autoplay)*

> **Why it matters:** Time scaling squeezes maximum speed out of a geometric path without violating any joint's torque limit.

**Practical Follow-Up — Ch. 9 (`RTB`):**

- [ ] **Run it:** Compare `rtb.jtraj` (joint-space trajectory — smooth bell-shaped joint curve) with `rtb.ctraj` (Cartesian trajectory — straight-line hand path). *(See also `quintic_polynomials_planner.py` in [[PythonRobotics Algorithms]]!)*

> **Solution (Example + Solution — Ch. 9 (`jtraj` vs `ctraj`)):** [[MR Part 3 — Dynamics & Trajectories (Ch. 8–9 + RTB) — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

---

## 4. Key Terms Used

| Term / Symbol | Plain-English meaning |
|---|---|
| `RTB` | Robotics Toolbox for Python (`robotics-toolbox-python`) |
| `spatialmath` | Python library bundled with `RTB` for 3D pose objects (`SE3`) |
| `τ` (`tau`) | Joint torque vector — twisting effort each motor applies |
| `q` / `q̇` (`qd`) / `q̈` (`qdd`) | Joint angles / joint speeds / joint accelerations |
| `qn` / `qr` | Built-in nominal pose (`Puma560`) / ready pose (`Panda`) |
| `M(q)` / `inertia(q)` | Mass/inertia matrix — how hard it is to accelerate each joint |
| `C(q, q̇)` / `coriolis(q, qd)` | Coriolis & centrifugal term — forces from links already moving |
| `g(q)` / `gravload(q)` | Gravity torque — effort needed just to hold still against gravity |
| `@` | Matrix multiplication operator in Python/NumPy |
| `rne` | Recursive Newton-Euler — fast inverse dynamics (motion → torques) |
| `fdyn` | Forward dynamics — simulates motion from torques (torques → motion) |
| `dt` / `sim.t` / `sim.q` | Time step (seconds) / simulated timestamps / joint angles over time |
| `J2` | Joint 2 (the shoulder joint on `Puma560`) |
| `Nm` / `deg` | Newton-meters (torque unit) / degrees (angle unit) |
| `SE3` / `SE3.Trans` | 4×4 pose matrix object / pure 3D shift transform |
| `T0`, `T1` / `T.t` | Start and goal 4×4 poses / `[x, y, z]` position inside `T` |
| `fkine()` / `ik_LM()` | Forward Kinematics (`q → T`) / numerical Inverse Kinematics (`T → q`) |
| `jtraj` | Joint-space trajectory — smooth curve per joint (hand paths curve) |
| `ctraj` | Cartesian trajectory — straight-line screw path for the hand |
| `quintic` | 5th-degree polynomial curve (smooth position, speed, and acceleration) |

---

## 5. Next Module

← [[MR Part 2 — Jacobians, IK & Closed Chains (Ch. 5–7 + RTB)]]  |  **Next:** [[MR Part 4 — Planning, Control, Grasping & Mobile (Ch. 10–13 + RTB)]] — Plan around obstacles, close feedback loops, grasp objects, and drive mobile robots.
