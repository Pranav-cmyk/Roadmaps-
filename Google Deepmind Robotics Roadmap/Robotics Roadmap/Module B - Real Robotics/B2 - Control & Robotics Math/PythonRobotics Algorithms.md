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

> [!check]- Solution — Ex 1
> ```bash
> git clone https://github.com/AtsushiSakai/PythonRobotics && cd PythonRobotics
> pip install numpy scipy matplotlib cvxpy
> python3 Localization/extended_kalman_filter/extended_kalman_filter.py
> python3 Localization/particle_filter/particle_filter.py
> python3 - <<'EOF'
> import sys, numpy as np
> sys.path += ["Localization/extended_kalman_filter", "Localization/particle_filter"]
> import extended_kalman_filter as ekf, particle_filter as pf
> xEst, PEst, xTrue = np.array([[10.0], [10.0], [np.pi / 2], [0.0]]), np.eye(4), np.zeros((4, 1))
> for _ in range(100):
>     xTrue, z, _, ud = ekf.observation(xTrue, xTrue, ekf.calc_input())
>     xEst, PEst = ekf.ekf_estimation(xEst, PEst, z, ud)
> print("EKF err:", round(np.linalg.norm(xEst[:2] - xTrue[:2]), 3), "m")
> px = np.random.uniform(-10, 10, (4, pf.NP))
> px[2, :] = np.random.uniform(-np.pi, np.pi, pf.NP)
> pw, xTrue_pf, xDR = np.full((1, pf.NP), 1.0 / pf.NP), np.zeros((4, 1)), np.zeros((4, 1))
> for _ in range(100):
>     xTrue_pf, z, xDR, ud = pf.observation(xTrue_pf, xDR, pf.calc_input())
>     xEst_pf, _, px, pw = pf.pf_localization(px, pw, z, ud)
> print("PF  err:", round(np.linalg.norm(xEst_pf[:2] - xTrue_pf[:2]), 3), "m")
> EOF
> ```
> **Takeaway:** PF's `NP=100` hypotheses recover faster from kidnapped/bad init; EKF diverges or lags (partially helped by larger initial `PEst = np.diag([25, 25, 4, 1])`).

### Day 2 (~35 min) — LiDAR Ray-Casting Occupancy Mapping

- [ ] **Focus:** ray-casting occupancy marking cells free (`0.0`), unknown (`0.5`), or occupied (`1.0`).
- [ ] **Done:** **Ex 2** prints free/unknown/occupied counts cleanly.

> **Why it matters:** This tiny script is the exact core loop inside 2D SLAM maps like `slam_toolbox`.

**Try it:**

- [ ] **Ex 2 (Mapping):** Run `ray_casting_grid_map.py` and visualize how **LiDAR** (laser scanner) hits mark *occupied* and beams mark *free* space.

> [!check]- Solution — Ex 2
> ```bash
> cd PythonRobotics
> python3 Mapping/ray_casting_grid_map/ray_casting_grid_map.py
> python3 - <<'EOF'
> import sys, numpy as np
> sys.path.append("Mapping/ray_casting_grid_map")
> import ray_casting_grid_map as rcm
> rcm.show_animation = False
> ox, oy = np.array([2.0, 2.0, 2.0, -1.5, -1.5]), np.array([0.0, 0.5, 1.0, 1.0, 1.5])
> pmap, *_ = rcm.generate_ray_casting_grid_map(ox, oy, 0.25, np.deg2rad(2.0))
> arr = np.array(pmap)
> print(f"shape={arr.shape} free={(arr==0).sum()} unknown={(arr==0.5).sum()} occ={(arr==1).sum()}")
> EOF
> ```
> **Expected:** Rays carve free (`0.0`) up to hits (`1.0`); behind walls stays unknown (`0.5`).

### Day 3 (~40 min) — Planning: `A*` vs `RRT*`

- [ ] Watch [Sebastian Lague A*](https://www.youtube.com/watch?v=-L-WgKMFuhE) + run `PythonRobotics` planning scripts.
- [ ] **Focus:** deterministic `A*` vs sampling `RRT*`.
- [ ] **Done:** **Ex 3** runtime/path-length comparison logged.

> **Why it matters:** Understanding why `A*` wins on flat 2D grids while `RRT*` scales to 7-DOF arms links directly to Nav2 and MoveIt 2.

**Try it:**

- [ ] **Ex 3 (Planning):** Run `rrt_star.py` (**RRT*** sampling tree) vs `a_star.py` (**A*** grid search) on the same obstacle layout — compare speed vs smoothness vs optimality!

> [!check]- Solution — Ex 3
> ```bash
> cd PythonRobotics
> python3 PathPlanning/AStar/a_star.py && python3 PathPlanning/RRTStar/rrt_star.py
> python3 - <<'EOF'
> import sys, time, math
> sys.path += ["PathPlanning/AStar", "PathPlanning/RRTStar"]
> import a_star, rrt_star
> a_star.show_animation = rrt_star.show_animation = False
> path_len = lambda xs, ys: sum(math.hypot(x2 - x1, y2 - y1) for x1, y1, x2, y2 in zip(xs, ys, xs[1:], ys[1:]))
> ox, oy = [], []
> for i in range(15):
>     ox += [i, i, 0, 14]; oy += [0, 14, i, i]
> for y in range(0, 10):
>     ox.append(5); oy.append(y)
> for y in range(5, 15):
>     ox.append(10); oy.append(y)
> t0 = time.perf_counter()
> ax, ay = a_star.AStarPlanner(ox, oy, resolution=0.5, rr=0.6).planning(2.0, 2.0, 12.0, 12.0)
> t_a = time.perf_counter() - t0
> t0 = time.perf_counter()
> rpath = rrt_star.RRTStar(start=[2, 2], goal=[12, 12], rand_area=[0, 14],
>                          obstacle_list=[(5, 4.5, 0.9), (10, 9.5, 0.9)], expand_dis=1.5, max_iter=300).planning(animation=False)
> t_r = time.perf_counter() - t0
> print(f"A*   time={t_a*1e3:6.1f} ms  len={path_len(ax, ay):.2f} m")
> if rpath:
>     rx, ry = zip(*rpath)
>     print(f"RRT* time={t_r*1e3:6.1f} ms  len={path_len(rx, ry):.2f} m")
> EOF
> ```
> **Expected:** `A*` is faster/grid-optimal in 2D; `RRT*` handles continuous/high-DOF spaces without explicit grids.

### Day 4 (~35 min) — Path Tracking: Pure Pursuit vs MPC

- [ ] Run both trackers in **Ex 4**.
- [ ] **Focus:** **Pure Pursuit** lookahead corner-cutting vs receding-horizon **MPC** (Model Predictive Control).
- [ ] **Done:** **Ex 4** logs the speed where **CTE** (cross-track error) spikes.

> **Why it matters:** Geometric trackers work great at low speed, but seeing corner-cutting firsthand shows why real autonomous stacks look ahead with MPC.

**Try it:**

- [ ] **Ex 4 (Tracking):** Run `pure_pursuit.py` vs `model_predictive_speed_and_steer_control.py` (**MPC**, Model Predictive Control) on a curvy path and crank the speed up until pure pursuit cuts corners!

> [!check]- Solution — Ex 4
> ```bash
> cd PythonRobotics
> python3 PathTracking/pure_pursuit/pure_pursuit.py
> python3 PathTracking/model_predictive_speed_and_steer_control/model_predictive_speed_and_steer_control.py
> python3 - <<'EOF'
> import sys, numpy as np
> sys.path.append("PathTracking/pure_pursuit")
> import pure_pursuit as pp
> pp.show_animation = False
> cx = np.arange(0, 50, 0.5)
> cy = [np.sin(x / 5.0) * x / 2.0 for x in cx]
> for speed_kmh in [10.0, 25.0, 45.0]:
>     state, course = pp.State(x=0.0, y=-3.0, yaw=0.0, v=0.0), pp.TargetCourse(cx, cy)
>     idx, _ = course.search_target_index(state)
>     max_cte = t = 0.0
>     while t < 40.0 and idx < len(cx) - 1:
>         di, idx = pp.pure_pursuit_steer_control(state, course, idx)
>         state.update(pp.proportional_control(speed_kmh / 3.6, state.v), di)
>         max_cte = max(max_cte, float(np.min(np.hypot(cx - state.x, cy - state.y))))
>         t += pp.dt
>     print(f"Pure Pursuit @ {speed_kmh:4.0f} km/h -> max CTE={max_cte:.2f} m")
> EOF
> ```
> **Expected:** Higher speed grows lookahead `L_d = k·v + Lfc`, causing Pure Pursuit to slice corners; MPC slows ahead of turns.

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
