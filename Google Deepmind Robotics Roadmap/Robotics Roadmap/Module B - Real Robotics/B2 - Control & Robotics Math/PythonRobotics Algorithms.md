# PythonRobotics Algorithms (`AtsushiSakai/PythonRobotics`)

Pure-Python, minimal-dependency, animated implementations of **every core robotics algorithm** — bridges math equations straight into visual understanding in minutes!

### Reading Code Beats Reading 50 Pages

Instead of memorizing Extended Kalman Filter Jacobian derivations passively, clone `PythonRobotics`, run `extended_kalman_filter.py`, change one noise parameter, and *watch* the uncertainty ellipse grow and shrink live!

**Read / clone:** [PythonRobotics (`AtsushiSakai/PythonRobotics`)](https://github.com/AtsushiSakai/PythonRobotics)

### Daily milestones

- [ ] **Day 1 (~40 min) — Kalman Filters & Localization:** Watch [Michel van Biezen — What is a Kalman Filter? (1 of 55)](https://www.youtube.com/watch?v=CaCcOwJPytQ) and [Tracking Example (27 of 55)](https://www.youtube.com/watch?v=fwM66qohrJ8), then skim the Predict/Update chapter of [Kalman and Bayesian Filters in Python](https://rlabbe.github.io/Kalman-and-Bayesian-Filters-in-Python/).
	- **Learn specifically:** Why Kalman gain automatically balances process noise `Q` (motion uncertainty) against measurement noise `R` (sensor uncertainty), and why Gaussian EKF cannot represent multi-modal hypotheses while Particle Filters can.
	- **Done when:** You finish **Ex 1** and can explain why EKF struggles after a massive initial pose error.
- [ ] **Day 2 (~40 min) — Mapping & Graph vs Sampling Planning:** Review [Sebastian Lague — A* Algorithm](https://www.youtube.com/watch?v=-L-WgKMFuhE) and run the ray-casting & planning scripts from `PythonRobotics`.
	- **Learn specifically:** How Bresenham ray casting marks free vs occupied cells, and the tradeoff between deterministic grid search (`A*`) vs continuous asymptotically-optimal sampling (`RRT*`).
	- **Done when:** You complete **Ex 2** and **Ex 3** and record runtime vs path length for `a_star.py` vs `rrt_star.py`.
- [ ] **Day 3 (~35 min) — Path Tracking (Pure Pursuit vs MPC):** Run both trackers in **Ex 4** and inspect how lookahead distance affects corner-cutting at high speed.
	- **Learn specifically:** Why reactive geometric steering (`pure_pursuit`) lags sharp curves while receding-horizon optimization (`MPC`) slows down *before* entering the turn.
	- **Done when:** You finish **Ex 4** and verify the exact speed where Pure Pursuit starts cutting inside the curve.

### Try it — Pick 1 Algorithm Per Week

- [ ] **Ex 1 (Localization):** Run `extended_kalman_filter.py` and `particle_filter.py`. Break the initial pose guess badly — which recovers better?

> [!check]- Solution — Ex 1
> ```bash
> git clone https://github.com/AtsushiSakai/PythonRobotics
> cd PythonRobotics
> pip install numpy scipy matplotlib cvxpy
>
> # Run both baselines first
> python3 Localization/extended_kalman_filter/extended_kalman_filter.py
> python3 Localization/particle_filter/particle_filter.py
>
> # Quick pose-kidnapping / bad-init test without editing repo files:
> python3 - <<'EOF'
> import sys, numpy as np
> sys.path.append("Localization/extended_kalman_filter")
> sys.path.append("Localization/particle_filter")
> import extended_kalman_filter as ekf
> import particle_filter as pf
>
> # Inject a 10 m, 90 deg initial guess error into EKF
> xEst = np.array([[10.0], [10.0], [np.pi / 2], [0.0]])
> PEst = np.eye(4)
> xTrue = np.zeros((4, 1))
> for _ in range(100):
>     u = ekf.calc_input()
>     xTrue, z, _, ud = ekf.observation(xTrue, xTrue, u)
>     xEst, PEst = ekf.ekf_estimation(xEst, PEst, z, ud)
> print("EKF final pos error (bad init):", round(np.linalg.norm(xEst[:2] - xTrue[:2]), 3), "m")
>
> # Particle filter spreads hypotheses — inspect spread in its simulation
> px = np.random.uniform(-10, 10, (4, pf.NP))
> px[2, :] = np.random.uniform(-np.pi, np.pi, pf.NP)
> pw = np.full((1, pf.NP), 1.0 / pf.NP)
> xTrue_pf = np.zeros((4, 1))
> xDR = np.zeros((4, 1))
> for _ in range(100):
>     u = pf.calc_input()
>     xTrue_pf, z, xDR, ud = pf.observation(xTrue_pf, xDR, u)
>     xEst_pf, PEst_pf, px, pw = pf.pf_localization(px, pw, z, ud)
> print("PF  final pos error (global init):", round(np.linalg.norm(xEst_pf[:2] - xTrue_pf[:2]), 3), "m")
> EOF
> ```
> **Key takeaway:** EKF assumes a *single* Gaussian linearized around `xEst` — if the initial guess is badly wrong (or landmarks are ambiguous), Jacobian errors pull it slowly or diverge. **Particle Filter** maintains `NP=100` hypotheses scattered across the map and **recovers faster** once enough range measurements kill off wrong particles! (You can also fix EKF partially by inflating initial covariance `PEst = np.diag([25, 25, 4, 1])`.)

- [ ] **Ex 2 (Mapping):** Run `ray_casting_grid_map.py` and visualize how LiDAR hits mark *occupied* and beams mark *free* space.

> [!check]- Solution — Ex 2
> ```bash
> cd PythonRobotics
> python3 Mapping/ray_casting_grid_map/ray_casting_grid_map.py
>
> # Minimal standalone check of occupancy values (0=free, 0.5=unknown, 1=occupied):
> python3 - <<'EOF'
> import sys, numpy as np
> sys.path.append("Mapping/ray_casting_grid_map")
> import ray_casting_grid_map as rcm
>
> rcm.show_animation = False
> ox = np.array([2.0, 2.0, 2.0, -1.5, -1.5])
> oy = np.array([0.0, 0.5, 1.0,  1.0,  1.5])
> pmap, minx, maxx, miny, maxy, xyreso = rcm.generate_ray_casting_grid_map(ox, oy, 0.25, np.deg2rad(2.0))
> arr = np.array(pmap)
> print("Grid shape:", arr.shape)
> print(f"Free cells (0.0):     {(arr == 0.0).sum()}")
> print(f"Unknown cells (0.5):  {(arr == 0.5).sum()}")
> print(f"Occupied cells (1.0): {(arr == 1.0).sum()}")
> EOF
> ```
> **Expected behavior:** The plot shows white/blue rays carving **free space (`0.0`)** from the sensor origin out to each obstacle hit (**occupied `1.0`**), while cells hidden *behind* the walls stay **unknown (`0.5`)** because beams stop at the first obstacle hit.

- [ ] **Ex 3 (Planning):** Run `rrt_star.py` vs `a_star.py` on the same obstacle layout — compare speed vs smoothness vs optimality!

> [!check]- Solution — Ex 3
> ```bash
> cd PythonRobotics
> python3 PathPlanning/AStar/a_star.py
> python3 PathPlanning/RRTStar/rrt_star.py
>
> # Side-by-side benchmark on the same obstacle arena:
> python3 - <<'EOF'
> import sys, time, math
> sys.path.append("PathPlanning/AStar")
> sys.path.append("PathPlanning/RRTStar")
> import a_star, rrt_star
>
> a_star.show_animation = False
> rrt_star.show_animation = False
>
> def path_len(xs, ys):
>     return sum(math.hypot(x2 - x1, y2 - y1) for (x1, y1, x2, y2) in zip(xs, ys, xs[1:], ys[1:]))
>
> # Shared obstacles (walls inside 0..14 x 0..14)
> ox, oy = [], []
> for i in range(15):
>     ox += [i, i, 0, 14]; oy += [0, 14, i, i]
> for y in range(0, 10):
>     ox.append(5); oy.append(y)
> for y in range(5, 15):
>     ox.append(10); oy.append(y)
>
> t0 = time.perf_counter()
> planner = a_star.AStarPlanner(ox, oy, resolution=0.5, rr=0.6)
> ax, ay = planner.planning(2.0, 2.0, 12.0, 12.0)
> t_a = time.perf_counter() - t0
>
> obs_list = [(5, 4.5, 0.9), (10, 9.5, 0.9)]
> t0 = time.perf_counter()
> rrt = rrt_star.RRTStar(start=[2, 2], goal=[12, 12], rand_area=[0, 14],
>                        obstacle_list=obs_list, expand_dis=1.5, max_iter=300)
> rpath = rrt.planning(animation=False)
> t_r = time.perf_counter() - t0
>
> print(f"A*   | time={t_a*1e3:6.1f} ms  length={path_len(ax, ay):.2f} m  (deterministic, grid-optimal)")
> if rpath:
>     rx, ry = zip(*rpath)
>     print(f"RRT* | time={t_r*1e3:6.1f} ms  length={path_len(rx, ry):.2f} m  (anytime, continuous space)")
> EOF
> ```
> **Expected comparison:** In 2D, **A\*** is typically **faster and deterministic** with exact grid-resolution optimality (though jagged 8-connected steps). **RRT\*** explores continuous space with diagonal shortcuts and scales far better to **high-DOF robot arms (6–7+ DOF)** where building an explicit grid is impossible!

- [ ] **Ex 4 (Tracking):** Run `pure_pursuit.py` vs `model_predictive_speed_and_steer_control.py` (MPC) on a curvy path and crank the speed up until pure pursuit cuts corners!

> [!check]- Solution — Ex 4
> ```bash
> cd PythonRobotics
> python3 PathTracking/pure_pursuit/pure_pursuit.py
> python3 PathTracking/model_predictive_speed_and_steer_control/model_predictive_speed_and_steer_control.py
>
> # Sweep Pure Pursuit target speed and measure max cross-track error (corner cutting!):
> python3 - <<'EOF'
> import sys, numpy as np
> sys.path.append("PathTracking/pure_pursuit")
> import pure_pursuit as pp
>
> pp.show_animation = False
> cx = np.arange(0, 50, 0.5)
> cy = [np.sin(x / 5.0) * x / 2.0 for x in cx]
>
> for speed_kmh in [10.0, 25.0, 45.0]:
>     target_speed = speed_kmh / 3.6
>     state = pp.State(x=-0.0, y=-3.0, yaw=0.0, v=0.0)
>     course = pp.TargetCourse(cx, cy)
>     target_ind, _ = course.search_target_index(state)
>     max_cte = 0.0
>     t = 0.0
>     while t < 40.0 and target_ind < len(cx) - 1:
>         ai = pp.proportional_control(target_speed, state.v)
>         di, target_ind = pp.pure_pursuit_steer_control(state, course, target_ind)
>         state.update(ai, di)
>         cte = float(np.min(np.hypot(cx - state.x, cy - state.y)))
>         max_cte = max(max_cte, cte)
>         t += pp.dt
>     print(f"Pure Pursuit @ {speed_kmh:4.0f} km/h -> max cross-track error = {max_cte:.2f} m")
> EOF
> ```
> **Expected result:** As speed increases (`10 → 25 → 45 km/h`), Pure Pursuit's lookahead distance `L_d = k·v + Lfc` grows so large that the steering chord slices straight across hairpin turns — **max cross-track error spikes dramatically!** In contrast, MPC predicts `T` steps ahead with steering/accel constraints and **slows down ahead of sharp curves**, holding tight tracking.

---

← [[PID, LQR & State-Space Control]]  |  **Next:** [[MuJoCo MPC & Underactuated Robotics]] — Scale classical control up to real-time receding-horizon planning for humanoids.
