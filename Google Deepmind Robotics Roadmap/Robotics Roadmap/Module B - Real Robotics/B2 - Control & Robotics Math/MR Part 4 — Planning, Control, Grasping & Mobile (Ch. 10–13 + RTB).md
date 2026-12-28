# MR Part 4 — Planning, Control, Grasping & Mobile (Ch. 10–13 + RTB)

> **Intuition:** Everything comes together: find a collision-free path (**Ch. 10**), track it with feedback (**Ch. 11**), hold objects securely (**Ch. 12**), and move a wheeled base through the world (**Ch. 13**).

### Daily milestones (4 days · ~40–50 min/day)

- [ ] **Day 12 — Ch. 10: Motion Planning (`PRM`, `RRT`, Potential Fields):** Watch [Ch. 10 Autoplay](https://modernrobotics.northwestern.edu/nu-gm-book-resource/chapter-10-autoplay/) ([10.1 Overview](https://modernrobotics.northwestern.edu/nu-gm-book-resource/10-1-overview-of-motion-planning/), [10.5 PRM](https://modernrobotics.northwestern.edu/nu-gm-book-resource/10-5-sampling-methods-for-motion-planning-part-1-of-2/), [10.5 RRT](https://modernrobotics.northwestern.edu/nu-gm-book-resource/10-5-sampling-methods-for-motion-planning-part-2-of-2/), [10.6 Potential Fields](https://modernrobotics.northwestern.edu/nu-gm-book-resource/10-6-virtual-potential-fields/), [10.7 Optimization](https://modernrobotics.northwestern.edu/nu-gm-book-resource/10-7-nonlinear-optimization/)). *Focus:* `PRM` (multi-query roadmap) vs `RRT` (single-query tree) vs potential fields (fast, local minima!). *Done:* **Ex 1** (`BinaryOccupancyGrid` + `PRMPlanner`).
- [ ] **Day 13 — Ch. 11: Velocity & Torque Robot Control:** Watch [11.1 Overview](https://modernrobotics.northwestern.edu/nu-gm-book-resource/11-1-control-system-overview/), [11.3 Velocity Control](https://modernrobotics.northwestern.edu/nu-gm-book-resource/11-3-motion-control-with-velocity-inputs-part-3-of-3/) & [11.4 Torque PID](https://modernrobotics.northwestern.edu/nu-gm-book-resource/11-4-motion-control-with-torque-or-force-inputs-part-1-of-3/). *Focus:* velocity servo (`rtb.p_servo` + `pinv(J)`), feedforward + error dynamics, critical damping. *Done:* **Ex 2** (resolved-rate `Panda` servo loop without GUI).
- [ ] **Day 14 — Ch. 12: Grasping, Contacts & Form Closure:** Watch [12.1.1 Contact](https://modernrobotics.northwestern.edu/nu-gm-book-resource/12-1-1-first-order-analysis-of-a-single-contact/), [12.1.2 Rolling/Sliding](https://modernrobotics.northwestern.edu/nu-gm-book-resource/12-1-2-contact-types-rolling-sliding-and-breaking/) & [12.1.7 Form Closure](https://modernrobotics.northwestern.edu/nu-gm-book-resource/12-1-7-form-closure/). *Focus:* a frictionless planar body needs at least **4 contacts** for first-order form closure (wrench matrix rank 3 + positive combination equals 0). *Done:* **Ex 3** (check 4-contact grasp closure in NumPy).
- [ ] **Day 15 — Ch. 13: Wheeled Mobile Robots & Odometry:** Watch [13.1 Wheeled Mobile Robots](https://modernrobotics.northwestern.edu/nu-gm-book-resource/13-1-wheeled-mobile-robots/) & [13.2 Omniwheels](https://modernrobotics.northwestern.edu/nu-gm-book-resource/13-2-omnidirectional-wheeled-mobile-robots-part-2-of-2/). *Focus:* omni vs nonholonomic diff-drive (no sideways slip), wheel odometry drift (solved with `EKF` in `RTB`!). *Done:* **Ex 4** (simulate diff-drive odometry drift).

### Try it

- [ ] **Ex 1 (Ch. 10 — `PRMPlanner` on an Occupancy Grid):** Build a 20×20 obstacle grid with `BinaryOccupancyGrid`, plan a probabilistic roadmap (`PRMPlanner`), and query a path around the wall from `(2, 2)` to `(17, 17)`.

> [!check]- Solution — Ex 1
> ```python
> import numpy as np
> import matplotlib.pyplot as plt
> from roboticstoolbox.mobile import BinaryOccupancyGrid, PRMPlanner
>
> grid = np.zeros((20, 20), dtype=int)
> grid[4:16, 9:11] = 1  # vertical wall with gaps at top & bottom
> occ = BinaryOccupancyGrid(grid=grid)
> prm = PRMPlanner(occ, seed=42)
> prm.plan(npoints=120)
> path, status = prm.query(start=(2, 2), goal=(17, 17))
> print("Path shape:", path.shape, "| waypoints:", len(path))
>
> occ.plot()
> plt.plot(path[:, 0], path[:, 1], "r-o", ms=3, lw=2, label="PRM path")
> plt.legend(); plt.title("MR Ch. 10 — PRM Path Around Wall"); plt.show()
> ```
> **Expected:** Finds a collision-free path curving around the top or bottom gap of the wall (`npoints=120` runs in a blink).

- [ ] **Ex 2 (Ch. 11 — Resolved-Rate Velocity Control with `p_servo`):** Run the exact same resolved-rate feedback loop from the `RTB` README **headless** (no Swift window required) to drive `Panda` to `T0 * SE3.Trans(0.15, -0.1, 0.1)`.

> [!check]- Solution — Ex 2
> ```python
> import numpy as np
> import roboticstoolbox as rtb
> from spatialmath import SE3
>
> panda = rtb.models.Panda()
> q = panda.qr.copy()
> Tep = SE3.Trans(0.15, -0.1, 0.1) * panda.fkine(q)
> dt, arrived = 0.05, False
>
> for step in range(300):
>     Te = panda.fkine(q)
>     v, arrived = rtb.p_servo(Te, Tep, gain=1.0, threshold=1e-3)
>     qd = np.linalg.pinv(panda.jacobe(q)) @ v
>     q += qd * dt
>     if arrived:
>         break
>
> err_mm = np.linalg.norm(panda.fkine(q).t - Tep.t) * 1000
> print(f"Arrived={arrived} in {step + 1} steps ({(step + 1) * dt:.2f}s) | pos err={err_mm:.3f} mm")
> ```
> **Expected:** Exponentially converges to `< 1 mm` error (smooth velocity decay — no overshoot, pure Ch. 11.3 first-order error dynamics!).

- [ ] **Ex 3 (Ch. 12 — Planar Form-Closure Wrench Test):** Given 4 frictionless contact points & inward normals around a unit square (`[-1, 1]²`), build the 3×4 wrench matrix `F = [p×n; n]` and prove (a) `rank(F) == 3` and (b) a strictly positive `k > 0` exists with `F @ k == 0` (meaning the object can't wiggle anywhere!).

> [!check]- Solution — Ex 3
> ```python
> import numpy as np
> from scipy.optimize import linprog
>
> # Offset contacts slightly so normals don't all intersect the origin!
> pts = np.array([[0.5, -1.0], [1.0, 0.5], [-0.5, 1.0], [-1.0, -0.5]])
> normals = np.array([[0.0, 1.0], [-1.0, 0.0], [0.0, -1.0], [1.0, 0.0]])  # inward
>
> # 2D wrench columns: [tau_z = x*ny - y*nx, nx, ny]
> tau = pts[:, 0] * normals[:, 1] - pts[:, 1] * normals[:, 0]
> F = np.vstack([tau, normals[:, 0], normals[:, 1]])
> print("Wrench matrix rank:", np.linalg.matrix_rank(F), "(need 3)")
>
> # Check if F @ k = 0 has a solution with every k_i >= 1
> res = linprog(np.ones(4), A_eq=F, b_eq=np.zeros(3), bounds=(1.0, None))
> print("Form closure:", res.success, "| weights k:", np.round(res.x, 3) if res.success else None)
> ```
> **Expected:** `rank = 3`, `Form closure: True`, `weights k = [1., 1., 1., 1.]` (because the offset torques cancel!). Try setting `0.5 → 0.0` and watch form closure **fail** — pure geometry!

- [ ] **Ex 4 (Ch. 13 — Diff-Drive Kinematics & Odometry Drift):** Simulate a nonholonomic differential-drive robot (`ẋ = v cos θ, ẏ = v sin θ, θ̇ = ω`) driving a square loop with tiny noisy wheel odometry, and plot true path vs drifted estimate (this is why `RTB`'s `EKF` and `SLAM Toolbox` exist!).

> [!check]- Solution — Ex 4
> ```python
> import numpy as np
> import matplotlib.pyplot as plt
>
> def step_diffdrive(state, v, w, dt):
>     x, y, th = state
>     return np.array([x + v * np.cos(th) * dt, y + v * np.sin(th) * dt, th + w * dt])
>
> rng = np.random.default_rng(7)
> dt = 0.05
> x_true, x_odo = np.zeros(3), np.zeros(3)
> hist_t, hist_o = [x_true.copy()], [x_odo.copy()]
>
> for _ in range(4):
>     for _ in range(40):  # straight 2 m
>         v, w = 1.0, 0.0
>         x_true = step_diffdrive(x_true, v, w, dt)
>         x_odo = step_diffdrive(x_odo, v + rng.normal(0, 0.05), w + rng.normal(0, 0.04), dt)
>         hist_t.append(x_true.copy()); hist_o.append(x_odo.copy())
>     for _ in range(31):  # ~90 deg turn
>         v, w = 0.0, np.pi / 2 / (31 * dt)
>         x_true = step_diffdrive(x_true, v, w, dt)
>         x_odo = step_diffdrive(x_odo, v + rng.normal(0, 0.02), w + rng.normal(0, 0.06), dt)
>         hist_t.append(x_true.copy()); hist_o.append(x_odo.copy())
>
> ht, ho = np.array(hist_t), np.array(hist_o)
> print("Final drift (m):", round(float(np.linalg.norm(ht[-1, :2] - ho[-1, :2])), 3))
> plt.plot(ht[:, 0], ht[:, 1], lw=2, label="true pose")
> plt.plot(ho[:, 0], ho[:, 1], "--", lw=2, label="noisy odometry")
> plt.axis("equal"); plt.grid(True); plt.legend(); plt.title("MR Ch. 13 — Why Odometry Needs EKF"); plt.show()
> ```
> **Expected:** True loop closes right back near `(0, 0)` while noisy odometry drifts noticeably — your bridge to [[Probability & Estimation]] and [[SLAM Toolbox & Nav2]]!

---

← [[MR Part 3 — Dynamics & Trajectories (Ch. 8–9 + RTB)]]  |  **Next:** [[PID, LQR & State-Space Control]] · [[PythonRobotics Algorithms]]
