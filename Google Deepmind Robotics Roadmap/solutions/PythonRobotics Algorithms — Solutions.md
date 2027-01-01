# PythonRobotics Algorithms — Solutions
*Back to note: [[PythonRobotics Algorithms]] · Rule: spend 30 min first, then close this file and rewrite from memory.*

## Solution — Ex 1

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


## Solution — Ex 2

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


## Solution — Ex 3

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


## Solution — Ex 4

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

