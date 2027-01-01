# PythonRobotics Algorithms (`AtsushiSakai/PythonRobotics`)

*1-Week Module · Module B2 · Goal: Run & tweak visual Python demos of EKF, Particle Filter, LiDAR ray-casting, A*, RRT*, Pure Pursuit & MPC*

## 1. Introduction

Minimal-dependency Python animations of core robotics algorithms — tweak one parameter and immediately watch uncertainty, occupancy grids, or path tracking respond live.

**How this builds toward Sim → Humanoid:** Before trusting black-box Nav2 or MoveIt 2 packages, seeing the exact math of localization (`EKF`/`PF`), mapping (ray-casting), planning (`A*`/`RRT*`), and tracking (`Pure Pursuit`/`MPC`) run in 100-line Python scripts makes every real-world failure transparent.

**Read / clone:** [PythonRobotics (`AtsushiSakai/PythonRobotics`)](https://github.com/AtsushiSakai/PythonRobotics)

---

## 2. Quickstart — Jump Straight to What We're Building

Clone the repo and run an animated Extended Kalman Filter tracking a moving robot in 3 commands:

```bash
git clone https://github.com/AtsushiSakai/PythonRobotics && cd PythonRobotics
pip install numpy scipy matplotlib cvxpy
python3 Localization/extended_kalman_filter/extended_kalman_filter.py
```
**Expected output:** A live Matplotlib animation showing the blue true path, black dead-reckoning drift, red EKF estimate, and green uncertainty ellipse.

---

## 3. Daily Milestones (1-Week Module)

### Day 1 (~40 min) — Kalman & Localization (`EKF` vs `PF`)

- [ ] Watch [What is a Kalman Filter?](https://www.youtube.com/watch?v=CaCcOwJPytQ), [Tracking Example](https://www.youtube.com/watch?v=fwM66qohrJ8) & Predict/Update in [Kalman & Bayesian Filters](https://rlabbe.github.io/Kalman-and-Bayesian-Filters-in-Python/).
- [ ] **Focus:** `Q` vs `R` gain balance; single-Gaussian **EKF** (Extended Kalman Filter) vs multi-modal **PF** (Particle Filter).
- [ ] **Done:** **Ex 1** explains EKF bad-init failure.

> **Why it matters:** Every robot blends imperfect wheels with noisy sensors — knowing when a single-Gaussian filter diverges avoids catastrophic localization drift.

**Try it:**

- [ ] **Ex 1 (Localization):** Run `extended_kalman_filter.py` (**EKF**) and `particle_filter.py` (**PF**). Break the initial pose guess badly — which recovers better?

> **Solution (Solution — Ex 1):** [[PythonRobotics Algorithms — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

### Day 2 (~35 min) — LiDAR Ray-Casting Occupancy Mapping

- [ ] **Focus:** ray-casting occupancy marking cells free (`0.0`), unknown (`0.5`), or occupied (`1.0`).
- [ ] **Done:** **Ex 2** prints free/unknown/occupied counts cleanly.

> **Why it matters:** This tiny script is the exact core loop inside 2D SLAM maps like `slam_toolbox`.

**Try it:**

- [ ] **Ex 2 (Mapping):** Run `ray_casting_grid_map.py` and visualize how **LiDAR** (laser scanner) hits mark *occupied* and beams mark *free* space.

> **Solution (Solution — Ex 2):** [[PythonRobotics Algorithms — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

### Day 3 (~40 min) — Planning: `A*` vs `RRT*`

- [ ] Watch [Sebastian Lague A*](https://www.youtube.com/watch?v=-L-WgKMFuhE) + run `PythonRobotics` planning scripts.
- [ ] **Focus:** deterministic `A*` vs sampling `RRT*`.
- [ ] **Done:** **Ex 3** runtime/path-length comparison logged.

> **Why it matters:** Understanding why `A*` wins on flat 2D grids while `RRT*` scales to 7-DOF arms links directly to Nav2 and MoveIt 2.

**Try it:**

- [ ] **Ex 3 (Planning):** Run `rrt_star.py` (**RRT*** sampling tree) vs `a_star.py` (**A*** grid search) on the same obstacle layout — compare speed vs smoothness vs optimality!

> **Solution (Solution — Ex 3):** [[PythonRobotics Algorithms — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

### Day 4 (~35 min) — Path Tracking: Pure Pursuit vs MPC

- [ ] Run both trackers in **Ex 4**.
- [ ] **Focus:** **Pure Pursuit** lookahead corner-cutting vs receding-horizon **MPC** (Model Predictive Control).
- [ ] **Done:** **Ex 4** logs the speed where **CTE** (cross-track error) spikes.

> **Why it matters:** Geometric trackers work great at low speed, but seeing corner-cutting firsthand shows why real autonomous stacks look ahead with MPC.

**Try it:**

- [ ] **Ex 4 (Tracking):** Run `pure_pursuit.py` vs `model_predictive_speed_and_steer_control.py` (**MPC**, Model Predictive Control) on a curvy path and crank the speed up until pure pursuit cuts corners!

> **Solution (Solution — Ex 4):** [[PythonRobotics Algorithms — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

### Day 5 (~20 min) — Algorithm Map Review

- [ ] Jot down 1 line each: when to pick **EKF vs PF**, **A* vs RRT***, and **Pure Pursuit vs MPC**.
- [ ] **Focus:** locking in algorithm tradeoffs before scaling up to MuJoCo MPC on humanoids.
- [ ] **Done:** Ready for [[MuJoCo MPC & Underactuated Robotics]]!

> **Why it matters:** Choosing the right algorithm in 10 seconds saves days of trying to force a 2D tool onto a high-DOF humanoid problem.

---

## 4. Key Terms Used

| Term / Symbol | Plain-English meaning |
|---|---|
| `Kalman Filter` | Algorithm optimally blending noisy motion predictions with noisy sensor readings |
| `EKF` | Extended Kalman Filter — nonlinear Kalman version tracking one Gaussian belief |
| `PF` | Particle Filter — tracks many weighted pose guesses (`NP` particles) at once |
| `NP` | Number of particles (e.g., `100` hypotheses in the PF script) |
| `Gaussian` / `multi-modal` | Single bell-curve estimate vs multiple separate location peaks at once |
| `Q` / `R` | Process noise (motion uncertainty) vs measurement noise (sensor uncertainty) |
| `xEst` / `PEst` / `xTrue` / `xDR` | Estimated pose, uncertainty covariance, true pose, and dead-reckoning (odometry-only) pose |
| `z` / `ud` | Noisy sensor reading (`z`) and control input (`ud`) |
| `px` / `pw` | Particle pose array and each particle's normalized weight |
| `LiDAR` | Light Detection and Ranging — laser scanner measuring distances around the robot |
| `Ray-casting` / `occupancy grid` | Tracing beams to mark cells free (`0.0`), unknown (`0.5`), or occupied (`1.0`) |
| `A*` | Deterministic grid search combining cost-so-far + heuristic for shortest 2D paths |
| `RRT*` | Optimal Rapidly-exploring Random Tree — sampling planner for continuous/high-DOF spaces |
| `DOF` | Degrees of Freedom — number of independent axes or joints a robot can move |
| `rr` / `expand_dis` / `max_iter` | A* robot radius padding / RRT* step extension length / sampling iteration cap |
| `Pure Pursuit` | Geometric path tracker steering toward a target point ahead on the curve |
| `L_d = k·v + Lfc` | Lookahead distance scaling with speed `v` (gain `k` + base lookahead `Lfc`) |
| `CTE` | Cross-Track Error — perpendicular distance from the robot to the desired path |
| `MPC` | Model Predictive Control — receding-horizon optimizer slowing cleanly ahead of sharp turns |
| `cvxpy` | Python library solving convex optimization problems (used by MPC) |
| `yaw` | Robot heading angle on the flat ground plane (`rad`) |

---

## 5. Next Module

← [[PID, LQR & State-Space Control]]  |  **Next:** [[MuJoCo MPC & Underactuated Robotics]] — Scale classical control up to real-time receding-horizon planning for humanoids.
