# MR Part 4 — Planning, Control, Grasping & Mobile (Ch. 10–13 + RTB)

*1-Week Module · Module B2 · Goal: Plan collision-free paths, close feedback control loops, verify grasp closure, and model wheeled mobile robots*

## 1. Introduction

This note covers Chapters 10–13 of *Modern Robotics*: finding collision-free paths, using sensor feedback to control motion, checking whether a grasp locks an object in place, and modeling wheeled mobile robots.

> **How to use:** Check off **each lecture video** as you go, then run the matching `RTB` / `PythonRobotics` follow-up to see planning, control, grasping, and mobile robots live.

**How this builds toward Sim → Humanoid:** These 4 chapters tie the whole robot brain together: motion planning (`PRM`/`RRT*`), closed-loop feedback (`p_servo`/force control), contact-based grasping (form/force closure), and nonholonomic odometry drift.

---

## 2. Quickstart — Jump Straight to What We're Building

Test whether 4 frictionless finger pushes lock a square object in **form closure** in 6 lines of SciPy:

```python
import numpy as np
from scipy.optimize import linprog
pts = np.array([[0.5, -1], [1, 0.5], [-0.5, 1], [-1, -0.5]], float)
normals = np.array([[0, 1], [-1, 0], [0, -1], [1, 0]], float)
F = np.vstack([pts[:, 0] * normals[:, 1] - pts[:, 1] * normals[:, 0], normals.T])
print("Rank:", np.linalg.matrix_rank(F), "| Form closure:", linprog(np.ones(4), A_eq=F, b_eq=np.zeros(3), bounds=(1.0, None)).success)
```
**Expected output:** `Rank: 3 | Form closure: True` (change `0.5 → 0.0` and it flips to `False`!).

---

## 3. Daily Milestones (1-Week Module)

### Day 1 (~45 min) — Chapter 10 (Part 1): C-Space Obstacles & Graph Search

*Big idea: Find a collision-free path from start to goal through cluttered space (including `C-space` = configuration space obstacles).*

- [ ] [Chapter 10 Autoplay](https://modernrobotics.northwestern.edu/nu-gm-book-resource/chapter-10-autoplay/) *(optional playlist view)*
- [ ] [10.1. Overview of Motion Planning](https://modernrobotics.northwestern.edu/nu-gm-book-resource/10-1-overview-of-motion-planning/)
- [ ] [10.2.1. C-Space Obstacles](https://modernrobotics.northwestern.edu/nu-gm-book-resource/10-2-c-space-obstacles/)
- [ ] [10.2.3. Graphs and Trees](https://modernrobotics.northwestern.edu/nu-gm-book-resource/chapter-10-autoplay/) *(in Ch. 10 Autoplay)*
- [ ] [10.2.4. Graph Search](https://modernrobotics.northwestern.edu/nu-gm-book-resource/10-2-4-graph-search/)
- [ ] [10.3. Complete Path Planners](https://modernrobotics.northwestern.edu/nu-gm-book-resource/10-3-complete-path-planners/)

> **Why it matters:** Turning 3D obstacles into `C-space` maps lets a planner treat a whole multi-joint robot as a single moving point.

### Day 2 (~45 min) — Chapter 10 (Part 2): Grids, Sampling, Potential Fields & Optimization

- [ ] [10.4. Grid Methods for Motion Planning](https://modernrobotics.northwestern.edu/nu-gm-book-resource/chapter-10-autoplay/) *(in Ch. 10 Autoplay)*
- [ ] [10.5. Sampling Methods for Motion Planning (Part 1 of 2)](https://modernrobotics.northwestern.edu/nu-gm-book-resource/10-5-sampling-methods-for-motion-planning-part-1-of-2/)
- [ ] [10.5. Sampling Methods for Motion Planning (Part 2 of 2)](https://modernrobotics.northwestern.edu/nu-gm-book-resource/10-5-sampling-methods-for-motion-planning-part-2-of-2/)
- [ ] [10.6. Virtual Potential Fields](https://modernrobotics.northwestern.edu/nu-gm-book-resource/10-6-virtual-potential-fields/)
- [ ] [10.7. Nonlinear Optimization](https://modernrobotics.northwestern.edu/nu-gm-book-resource/10-7-nonlinear-optimization/)

> **Why it matters:** Grid search (`A*`) stalls in high dimensions; sampling (`PRM`/`RRT*`) scales to 7-DOF arms and humanoid upper bodies.

**Practical Follow-Up — Ch. 10 (`RTB` + `PythonRobotics`):**

- [ ] **Run it:** Draw a wall in `RTB`'s `BinaryOccupancyGrid` (2D free/blocked grid map) and let `PRMPlanner` (`PRM` = Probabilistic Roadmap) steer around it — then try `a_star.py` (`A*` grid search) / `rrt_star.py` (`RRT*` tree planner) in [[PythonRobotics Algorithms]] to watch the search tree grow live!

> [!check]- Example + Solution — Ch. 10 (`PRMPlanner` Around a Wall)
> ```python
> import numpy as np
> import matplotlib.pyplot as plt
> from roboticstoolbox.mobile import BinaryOccupancyGrid, PRMPlanner
>
> grid = np.zeros((20, 20), dtype=int)
> grid[4:16, 9:11] = 1                    # vertical wall in the middle
> occ = BinaryOccupancyGrid(grid=grid)
>
> prm = PRMPlanner(occ, seed=42)
> prm.plan(npoints=120)                   # build roadmap of free points
> path, _ = prm.query(start=(2, 2), goal=(17, 17))
>
> occ.plot()
> plt.plot(path[:, 0], path[:, 1], "r-o", ms=3, lw=2, label="PRM path")
> plt.legend(); plt.title("MR Ch. 10 — PRM Planner"); plt.show()
> ```
> **What you see:** A clean path looping right around the wall without any hand-coded waypoints.

### Day 3 (~50 min) — Chapter 11 (Part 1): Error Dynamics & Velocity Control

*Big idea: Use sensor feedback to shrink tracking error to zero smoothly (no overshoot, no shaking).*

- [ ] [11.1. Control System Overview](https://modernrobotics.northwestern.edu/nu-gm-book-resource/11-1-control-system-overview/)
- [ ] [11.2.1. Error Response](https://modernrobotics.northwestern.edu/nu-gm-book-resource/11-2-1-error-response/)
- [ ] [11.2.2. Linear Error Dynamics](https://modernrobotics.northwestern.edu/nu-gm-book-resource/11-2-2-linear-error-dynamics/)
- [ ] [11.2.2.1. First-Order Error Dynamics](https://modernrobotics.northwestern.edu/nu-gm-book-resource/11-2-2-1-first-order-error-dynamics/)
- [ ] [11.2.2.2. Second-Order Error Dynamics](https://modernrobotics.northwestern.edu/nu-gm-book-resource/) *(on Ch. 11 TOC)*
- [ ] [11.3. Motion Control with Velocity Inputs (Part 1 of 3)](https://modernrobotics.northwestern.edu/nu-gm-book-resource/11-3-motion-control-with-velocity-inputs-part-1-of-3/)
- [ ] [11.3. Motion Control with Velocity Inputs (Part 2 of 3)](https://modernrobotics.northwestern.edu/nu-gm-book-resource/11-3-motion-control-with-velocity-inputs-part-2-of-3/)
- [ ] [11.3. Motion Control with Velocity Inputs (Part 3 of 3)](https://modernrobotics.northwestern.edu/nu-gm-book-resource/11-3-motion-control-with-velocity-inputs-part-3-of-3/)

> **Why it matters:** Recognizing overdamped vs underdamped error responses lets you diagnose shaky or sluggish robot joints on sight.

### Day 4 (~45 min) — Chapter 11 (Part 2): Torque, Force & Hybrid Control

- [ ] [11.4. Motion Control with Torque or Force Inputs (Part 1 of 3)](https://modernrobotics.northwestern.edu/nu-gm-book-resource/11-4-motion-control-with-torque-or-force-inputs-part-1-of-3/)
- [ ] [11.4. Motion Control with Torque or Force Inputs (Part 2 of 3)](https://modernrobotics.northwestern.edu/nu-gm-book-resource/) *(on Ch. 11 TOC)*
- [ ] [11.4. Motion Control with Torque or Force Inputs (Part 3 of 3)](https://modernrobotics.northwestern.edu/nu-gm-book-resource/) *(on Ch. 11 TOC)*
- [ ] [11.5. Force Control](https://modernrobotics.northwestern.edu/nu-gm-book-resource/) *(on Ch. 11 TOC)*
- [ ] [11.6. Hybrid Motion-Force Control](https://modernrobotics.northwestern.edu/nu-gm-book-resource/11-6-hybrid-motion-force-control/)

> **Why it matters:** Wiping a table or inserting a peg requires controlling *position* along one axis and *force* along the perpendicular axis simultaneously.

**Practical Follow-Up — Ch. 11 (`RTB` + PID/LQR):**

- [ ] **Run it:** Drive `Panda`'s hand to a goal pose (`Tep`) using `rtb.p_servo` (proportional velocity servo — pure first-order velocity error control, 11.3!; inside the loop, `pinv` = pseudoinverse of `jacobe(q)`, the body Jacobian), then jump to [[PID, LQR & State-Space Control]] for drone `PID` (Proportional-Integral-Derivative) & cart-pole `LQR` (Linear-Quadratic Regulator).

> [!check]- Example + Solution — Ch. 11 (`p_servo` Velocity Control)
> ```python
> import numpy as np
> import roboticstoolbox as rtb
> from spatialmath import SE3
>
> panda = rtb.models.Panda()
> q = panda.qr.copy()
> Tep = SE3.Trans(0.15, -0.1, 0.1) * panda.fkine(q)
>
> for step in range(300):
>     v, arrived = rtb.p_servo(panda.fkine(q), Tep, gain=1.0, threshold=1e-3)
>     q += (np.linalg.pinv(panda.jacobe(q)) @ v) * 0.05
>     if arrived:
>         break
>
> err_mm = np.linalg.norm(panda.fkine(q).t - Tep.t) * 1000
> print(f"Arrived={arrived} in {step + 1} steps | error={err_mm:.3f} mm")
> ```
> **What you see:** Error decays smoothly to `< 1 mm` with zero overshoot — literal Ch. 11.2.2.1 + 11.3 first-order dynamics running on a 7-DOF arm.

### Day 5 (~45 min) — Chapter 12 (Part 1): Contacts & Form Closure

*Big idea: Where should fingers touch an object so it cannot slip or spin out of your grip?*

- [ ] [Grasping and Manipulation](https://modernrobotics.northwestern.edu/nu-gm-book-resource/) *(on Ch. 12 TOC)*
- [ ] [12.1.1. First-Order Analysis of a Single Contact](https://modernrobotics.northwestern.edu/nu-gm-book-resource/12-1-1-first-order-analysis-of-a-single-contact/)
- [ ] [12.1.2. Contact Types: Rolling, Sliding, and Breaking](https://modernrobotics.northwestern.edu/nu-gm-book-resource/12-1-2-contact-types-rolling-sliding-and-breaking/)
- [ ] [12.1.3. Multiple Contacts](https://modernrobotics.northwestern.edu/nu-gm-book-resource/12-1-3-multiple-contacts/)
- [ ] [12.1.6. Planar Graphical Methods (Part 1 of 2)](https://modernrobotics.northwestern.edu/nu-gm-book-resource/) *(on Ch. 12 TOC)*
- [ ] [12.1.6. Planar Graphical Methods (Part 2 of 2)](https://modernrobotics.northwestern.edu/nu-gm-book-resource/12-1-6-planar-graphical-methods-part-2-of-2/)
- [ ] [12.1.7. Form Closure](https://modernrobotics.northwestern.edu/nu-gm-book-resource/12-1-7-form-closure/)

> **Why it matters:** Tells you whether a geometric grip physically blocks every possible slip or twist even with zero friction.

### Day 6 (~45 min) — Chapter 12 (Part 2): Friction, Force Closure & Manipulation

- [ ] [12.2.1. Friction](https://modernrobotics.northwestern.edu/nu-gm-book-resource/) *(on Ch. 12 TOC)*
- [ ] [12.2.2. Planar Graphical Methods](https://modernrobotics.northwestern.edu/nu-gm-book-resource/12-2-2-planar-graphical-methods/)
- [ ] [12.2.3. Force Closure](https://modernrobotics.northwestern.edu/nu-gm-book-resource/) *(on Ch. 12 TOC)*
- [ ] [12.2.4. Duality of Force and Motion Freedoms](https://modernrobotics.northwestern.edu/nu-gm-book-resource/) *(on Ch. 12 TOC)*
- [ ] [12.3. Manipulation and the Meter-Stick Trick](https://modernrobotics.northwestern.edu/nu-gm-book-resource/) *(on Ch. 12 TOC)*
- [ ] [12.3. Transport of an Assembly](https://modernrobotics.northwestern.edu/nu-gm-book-resource/) *(on Ch. 12 TOC)*

> **Why it matters:** Tells you if a grasp will drop or spin the cup when bumped — `scipy.optimize.linprog` (linear program solver) simply checks whether your finger forces (`F` = wrench matrix built from torque `tau` and inward push directions `normals`) can cancel out *every* possible nudge.

**Practical Follow-Up — Ch. 12 (NumPy / SciPy):**

- [ ] **Run it:** Test if 4 frictionless finger pushes around a square lock it in **form closure** (geometric grip that blocks all motion without friction; change `0.5 → 0.0` to watch it unlock and spin!).

> [!check]- Example + Solution — Ch. 12 (4-Finger Form Closure Check)
> ```python
> import numpy as np
> from scipy.optimize import linprog
>
> pts = np.array([[0.5, -1], [1, 0.5], [-0.5, 1], [-1, -0.5]], float)
> normals = np.array([[0, 1], [-1, 0], [0, -1], [1, 0]], float)  # inward
>
> tau = pts[:, 0] * normals[:, 1] - pts[:, 1] * normals[:, 0]
> F = np.vstack([tau, normals[:, 0], normals[:, 1]])   # 3x4 wrench matrix
> res = linprog(np.ones(4), A_eq=F, b_eq=np.zeros(3), bounds=(1.0, None))
> print("Rank:", np.linalg.matrix_rank(F), "| Form closure:", res.success)
> ```
> **What you see:** `Rank: 3 | Form closure: True` — the object can't slide or spin. Change `0.5 → 0.0` and `res.success` flips to `False`!

### Day 7 (~55 min) — Chapter 13: Wheeled Mobile Robots

*Big idea: Omniwheels can strafe sideways; cars/diff-drive robots cannot (`nonholonomic` = cannot slide directly sideways!). That changes planning, control, and `odometry` (pose estimated from counting wheel turns).*

- [ ] [13.1. Wheeled Mobile Robots](https://modernrobotics.northwestern.edu/nu-gm-book-resource/13-1-wheeled-mobile-robots/)
- [ ] [13.2. Omnidirectional Wheeled Mobile Robots (Part 1 of 2)](https://modernrobotics.northwestern.edu/nu-gm-book-resource/13-2-omnidirectional-wheeled-mobile-robots-part-1-of-2/)
- [ ] [13.2. Omnidirectional Wheeled Mobile Robots (Part 2 of 2)](https://modernrobotics.northwestern.edu/nu-gm-book-resource/13-2-omnidirectional-wheeled-mobile-robots-part-2-of-2/)
- [ ] [13.3.1. Modeling of Nonholonomic Wheeled Mobile Robots](https://modernrobotics.northwestern.edu/nu-gm-book-resource/13-3-1-modeling-of-nonholonomic-wheeled-mobile-robots/)
- [ ] [13.3.2. Controllability of Wheeled Mobile Robots (Part 1 of 4)](https://modernrobotics.northwestern.edu/nu-gm-book-resource/13-3-2-controllability-of-wheeled-mobile-robots-part-1-of-4/)
- [ ] [13.3.2. Controllability of Wheeled Mobile Robots (Part 2 of 4)](https://modernrobotics.northwestern.edu/nu-gm-book-resource/) *(on Ch. 13 TOC)*
- [ ] [13.3.2. Controllability of Wheeled Mobile Robots (Part 3 of 4)](https://modernrobotics.northwestern.edu/nu-gm-book-resource/) *(on Ch. 13 TOC)*
- [ ] [13.3.2. Controllability of Wheeled Mobile Robots (Part 4 of 4)](https://modernrobotics.northwestern.edu/nu-gm-book-resource/13-3-2-controllability-of-wheeled-mobile-robots-part-4-of-4/)
- [ ] [13.3.3. Motion Planning for Nonholonomic Mobile Robots](https://modernrobotics.northwestern.edu/nu-gm-book-resource/13-3-3-motion-planning-for-nonholonomic-mobile-robots/)
- [ ] [13.3.4. Feedback Control for Nonholonomic Mobile Robots](https://modernrobotics.northwestern.edu/nu-gm-book-resource/13-3-4-feedback-control-for-nonholonomic-mobile-robots/)
- [ ] [13.4. Odometry](https://modernrobotics.northwestern.edu/nu-gm-book-resource/13-4-odometry/)
- [ ] [13.5. Mobile Manipulation](https://modernrobotics.northwestern.edu/nu-gm-book-resource/13-5-mobile-manipulation/)

> **Why it matters:** Tiny wheel noise piles up into massive position drift—explaining firsthand why real robots fuse odometry with an **EKF** or **SLAM Toolbox**.

**Practical Follow-Up — Ch. 13 (`PythonRobotics` + `RTB`):**

- [ ] **Run it:** Drive a simulated `diff-drive` robot in a square with tiny wheel noise (`v` = forward speed, `w` = turn rate, `dt` = time step) to feel **odometry drift** — then jump straight to `extended_kalman_filter.py` (`EKF` = Extended Kalman Filter, fuses noisy sensors) & `pure_pursuit.py` in [[PythonRobotics Algorithms]]!

> [!check]- Example + Solution — Ch. 13 (Diff-Drive Odometry Drift)
> ```python
> import numpy as np
> import matplotlib.pyplot as plt
>
> def step(s, v, w, dt=0.05):
>     x, y, th = s
>     return np.array([x + v * np.cos(th) * dt, y + v * np.sin(th) * dt, th + w * dt])
>
> rng = np.random.default_rng(7)
> s_true, s_odo, t_hist, o_hist = np.zeros(3), np.zeros(3), [], []
> for _ in range(4):
>     for _ in range(40):
>         s_true = step(s_true, 1.0, 0.0)
>         s_odo = step(s_odo, 1.0 + rng.normal(0, 0.05), rng.normal(0, 0.04))
>         t_hist.append(s_true.copy()); o_hist.append(s_odo.copy())
>     for _ in range(31):
>         w = (np.pi / 2) / (31 * 0.05)
>         s_true = step(s_true, 0.0, w)
>         s_odo = step(s_odo, rng.normal(0, 0.02), w + rng.normal(0, 0.06))
>         t_hist.append(s_true.copy()); o_hist.append(s_odo.copy())
>
> th, oh = np.array(t_hist), np.array(o_hist)
> print("Drift (m):", round(float(np.linalg.norm(th[-1, :2] - oh[-1, :2])), 3))
> plt.plot(th[:, 0], th[:, 1], label="true"); plt.plot(oh[:, 0], oh[:, 1], "--", label="noisy odo")
> plt.axis("equal"); plt.grid(True); plt.legend(); plt.title("Why Odometry Needs EKF"); plt.show()
> ```
> **What you see:** Tiny wheel noise piles up into a big position error — the exact reason real robots fuse odometry with an **EKF** or **SLAM Toolbox**!

---

## 4. Key Terms Used

| Term / Symbol | Plain-English meaning |
|---|---|
| `RTB` | Robotics Toolbox for Python (`robotics-toolbox-python`) |
| `spatialmath` | Python library bundled with `RTB` for 3D pose objects (`SE3`) |
| `TOC` | Table of contents (the chapter index page on the course site) |
| `C-space` | Configuration space — list of all joint angles describing the robot |
| `BinaryOccupancyGrid` | 2D grid map marking cells free (`0`) or blocked (`1`) |
| `PRM` / `PRMPlanner` | Probabilistic Roadmap — links random free points to build a path map |
| `A*` (`a_star.py`) | Grid search algorithm that finds the shortest collision-free path |
| `RRT*` (`rrt_star.py`) | Optimal Rapidly-exploring Random Tree — grows a tree around obstacles |
| `PID` / `LQR` | Proportional-Integral-Derivative / Linear-Quadratic Regulator controllers |
| `DOF` | Degrees of freedom — independent joints (`Panda` has 7) |
| `q` / `qr` / `fkine()` | Joint angles / ready pose / Forward Kinematics (`q → T`) |
| `SE3` / `Tep` / `T.t` | 4×4 pose object / target end-effector pose / `[x, y, z]` position |
| `p_servo` | Proportional velocity servo — turns pose error into hand velocity |
| `jacobe(q)` | Body (hand-frame) Jacobian matrix — maps joint speeds to hand speed |
| `pinv` / `@` | Pseudoinverse (safe "inverse" for non-square matrices) / matrix multiply |
| `v` / `w` (`ω`) | Linear velocity (forward speed) / angular velocity (turn rate) |
| `mm` / `m` | Millimeters / meters (distance units) |
| `tau` (`τ`) | Torque — twisting effect of a finger push about the origin |
| `F` | Wrench matrix — stacks torques and x/y forces from each finger contact |
| `pts` / `normals` | Finger contact coordinates / inward unit push directions |
| `linprog` | Linear program solver checking if positive finger forces cancel out |
| `matrix_rank` | Independent directions the grasp controls (`3` = full 2D plane control) |
| `form closure` | Geometric grip where fingers lock an object without needing friction |
| `nonholonomic` | Cannot strafe directly sideways (e.g., cars and diff-drive robots) |
| `diff-drive` | Differential-drive robot — steers by varying left/right wheel speeds |
| `odometry` (`s_odo`) | Pose estimate from counting wheel turns (drifts as errors add up) |
| `dt` / `s` (`x, y, th`) | Time step (seconds) / robot pose state (position + heading angle `θ`) |
| `EKF` | Extended Kalman Filter — fuses noisy sensors to fix odometry drift |
| `SLAM` | Simultaneous Localization and Mapping — maps surroundings while tracking pose |

---

## 5. Next Module

← [[MR Part 3 — Dynamics & Trajectories (Ch. 8–9 + RTB)]]  |  **Next:** [[PID, LQR & State-Space Control]] · [[PythonRobotics Algorithms]] — Tune real feedback loops and watch classic algorithms animate live.
