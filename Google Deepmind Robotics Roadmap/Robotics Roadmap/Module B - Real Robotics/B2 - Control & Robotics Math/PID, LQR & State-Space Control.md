# PID, LQR & State-Space Control

Before training a deep RL policy to balance a humanoid, understand **classical optimal control (PID & LQR)**. Many frontier robots *combine* classical feedback loops inside low-level actuators with learned policies on top!

### PID vs LQR on a Cart-Pole

- **PID** fixes *one* error at a time (`angle`). You hand-tune `Kp, Ki, Kd` by trial and error.
- **LQR** minimizes a **weighted cost**: *"keep pole upright + cart near center + don't waste motor power"* ($\sum x^\top Q x + u^\top R u$). Hand it `A, B, Q, R` and math hands you the **exact mathematically optimal** gain matrix `K`!

**Read / clone:** [PythonRobotics (PID, LQR, MPC demos)](https://github.com/AtsushiSakai/PythonRobotics) · [MIT Underactuated Robotics — Linear Control & LQR](https://underactuated.csail.mit.edu/)

### Daily milestones

- [ ] **Day 1 (~40 min) — PID Intuition & Real-World Pitfalls:** Watch [Brian Douglas — PID Control: A Brief Introduction](https://www.youtube.com/watch?v=UR0hOmjaHp0), [Simple Examples of PID Control](https://www.youtube.com/watch?v=XfAt6hNV8XM), and [MATLAB — Anti-Windup & Real PID Pitfalls](https://www.youtube.com/watch?v=2L4p18-PaUo).
	- **Learn specifically:** Why pure P oscillates forever on a double integrator (`z'' = u/m - g`), why PD leaves steady-state droop `mg/Kp`, why derivative-on-measurement (`-Kd * v`) prevents step kicks, and how conditional clamping stops integral windup.
	- **Done when:** You finish **Ex 1** and **Ex 2** and verify exact droop (`4.019 m`) and windup overshoot reduction.
- [ ] **Day 2 (~45 min) — State-Space, Observability & Robustness:** Watch Steve Brunton's [Laplace & Transfer Functions](https://www.youtube.com/watch?v=0mnTByVKqLM) and [Observability](https://www.youtube.com/watch?v=iRZmJBcg1ZA) (focus on `ẋ = Ax + Bu`, poles in the left-half plane, and why unmeasured states still matter).
	- **Learn specifically:** How linearizing `sin(θ) ≈ θ, cos(θ) ≈ 1` turns the nonlinear cart-pole into `(A, B)` matrices for `solve_continuous_are`.
	- **Done when:** You derive the 4×4 `A` and 4×1 `B` matrices for **Ex 3** and confirm all eigenvalues of `A - BK` have strictly negative real parts.
- [ ] **Day 3 (~40 min) — Sensitivity, Robustness & LQR Tuning:** Watch Steve Brunton's [Sensitivity & Robustness](https://www.youtube.com/watch?v=7lzH-HnUFZg) and [Loop Shaping](https://www.youtube.com/watch?v=sfNwLmgK5sE).
	- **Learn specifically:** Tradeoff between `Q` (tight tracking, aggressive poles) and `R` (motor torque budget / robustness to sensor noise).
	- **Done when:** You complete **Ex 3** and log the maximum impulse push your LQR cart-pole survives.

### Try it

- [ ] **Ex 1 (Tune PID From Scratch):** Write a 1D drone-altitude PID simulator (`m = 1 kg`, gravity `g = 9.81`). Step target `0 → 5 m`: observe pure P (oscillates forever), PD (steady-state droop under gravity!), and PID (zero steady-state error!).

> [!check]- Solution — Ex 1
> ```python
> import numpy as np
> import matplotlib.pyplot as plt
>
> def sim_drone(kp, ki, kd, target=5.0, T=15.0, dt=0.01):
>     m, g = 1.0, 9.81
>     n = int(T / dt)
>     t = np.arange(n) * dt
>     z = v = integ = 0.0
>     hist_z = np.zeros(n)
>     for i in range(n):
>         e = target - z
>         integ += e * dt
>         # Derivative-on-measurement (-kd * v) avoids step-change derivative kick!
>         u = max(0.0, kp * e + ki * integ - kd * v)
>         a = (u - m * g) / m
>         v += a * dt
>         z += v * dt
>         hist_z[i] = z
>     return t, hist_z
>
> t, z_p   = sim_drone(4.0,  0.0, 0.0)
> _, z_pd  = sim_drone(10.0, 0.0, 6.0)
> _, z_pid = sim_drone(10.0, 4.0, 6.0)
>
> print(f"P   | final={z_p[-1]:.3f} m  peak={z_p.max():.3f} m   (oscillates forever)")
> print(f"PD  | final={z_pd[-1]:.3f} m  peak={z_pd.max():.3f} m   (exact droop = 5 - 9.81/10 = 4.019 m)")
> print(f"PID | final={z_pid[-1]:.3f} m  peak={z_pid.max():.3f} m  (zero steady-state error!)")
>
> plt.plot(t, z_p, label="P (kp=4)")
> plt.plot(t, z_pd, label="PD (kp=10, kd=6)")
> plt.plot(t, z_pid, label="PID (kp=10, ki=4, kd=6)")
> plt.axhline(5.0, ls="--", color="k", alpha=0.5, label="target 5 m")
> plt.xlabel("time (s)"); plt.ylabel("altitude (m)"); plt.grid(True); plt.legend()
> plt.title("1D Drone Altitude: P vs PD vs PID"); plt.show()
> ```
> **Verified output:** `PD` settles at exactly `4.019 m` (droop `= mg / kp = 0.981 m`), `P` oscillates continuously up to `5.097 m`, and `PID` hits `5.000 m` (peak `5.243 m`).

- [ ] **Ex 2 (Anti-Windup Trap):** Clamp max thrust to `15 N` and watch the `I` term wind up and cause huge overshoot — then add integral clamping!

> [!check]- Solution — Ex 2
> ```python
> import numpy as np
> import matplotlib.pyplot as plt
>
> def sim_clamped(kp=10.0, ki=6.0, kd=6.0, u_max=15.0, anti_windup=False):
>     m, g, target, dt = 1.0, 9.81, 5.0, 0.01
>     n = 1500
>     t = np.arange(n) * dt
>     z = v = integ = 0.0
>     hist_z, hist_i = np.zeros(n), np.zeros(n)
>     for i in range(n):
>         e = target - z
>         cand_i = integ + e * dt
>         u_raw = kp * e + ki * cand_i - kd * v
>         u = float(np.clip(u_raw, 0.0, u_max))
>         # Conditional integration: freeze I while saturated in the same direction as error
>         if (not anti_windup) or (u == u_raw) or (e * (u_raw - u) < 0.0):
>             integ = cand_i
>         a = (u - m * g) / m
>         v += a * dt
>         z += v * dt
>         hist_z[i], hist_i[i] = z, integ
>     return t, hist_z, hist_i
>
> t, z_bad, i_bad = sim_clamped(anti_windup=False)
> _, z_ok,  i_ok  = sim_clamped(anti_windup=True)
> print(f"No anti-windup | peak={z_bad.max():.3f} m  final={z_bad[-1]:.3f} m")
> print(f"With clamping  | peak={z_ok.max():.3f} m  final={z_ok[-1]:.3f} m")
>
> fig, (ax1, ax2) = plt.subplots(2, 1, sharex=True)
> ax1.plot(t, z_bad, label="no anti-windup"); ax1.plot(t, z_ok, label="conditional clamping")
> ax1.axhline(5.0, ls="--", color="k", alpha=0.5); ax1.set_ylabel("altitude (m)"); ax1.legend(); ax1.grid(True)
> ax2.plot(t, i_bad, label="I term (wound up)"); ax2.plot(t, i_ok, label="I term (clamped)")
> ax2.set_ylabel("integral"); ax2.set_xlabel("time (s)"); ax2.legend(); ax2.grid(True)
> plt.show()
> ```
> **Verified output:**
> - `No anti-windup`: peak overshoots to **`6.484 m`** (+`1.484 m` overshoot!).
> - `With clamping`: peak drops sharply to **`5.202 m`** (and for `ki=4.0`, `5.000 m` with zero overshoot vs `5.800 m` without clamping!).

- [ ] **Ex 3 (LQR Cart-Pole):** Linearize the cart-pole around $\theta = 0$, compute `K` with `scipy.linalg.solve_continuous_are`, and kick the pole with an impulse disturbance. How big a push can LQR survive?

> [!check]- Solution — Ex 3
> ```python
> import numpy as np
> import matplotlib.pyplot as plt
> from scipy.linalg import solve_continuous_are
>
> M, m, l, g = 1.0, 0.2, 0.5, 9.81  # cart mass, pole mass, pole half-length (point mass)
>
> # State x = [p, p_dot, theta, theta_dot], linearized about upright theta = 0
> A = np.array([
>     [0.0, 1.0, 0.0, 0.0],
>     [0.0, 0.0, -m * g / M, 0.0],
>     [0.0, 0.0, 0.0, 1.0],
>     [0.0, 0.0, (M + m) * g / (M * l), 0.0],
> ])
> B = np.array([[0.0], [1.0 / M], [0.0], [-1.0 / (M * l)]])
>
> Q = np.diag([1.0, 0.5, 20.0, 2.0])  # prioritize keeping pole upright
> R = np.array([[0.1]])               # control effort penalty
> P = solve_continuous_are(A, B, Q, R)
> K = np.linalg.inv(R) @ B.T @ P
> print("Optimal LQR gain K:", np.round(K, 3))
> print("Closed-loop poles:", np.round(np.linalg.eigvals(A - B @ K), 3))
>
> def sim_nonlinear(theta_dot_kick, u_limit=30.0, dt=0.005, T=5.0):
>     x = np.array([0.0, 0.0, 0.0, theta_dot_kick])
>     steps = int(T / dt)
>     hist = np.zeros((steps, 4))
>     for i in range(steps):
>         hist[i] = x
>         u = float(np.clip((-K @ x).item(), -u_limit, u_limit))
>         p, pd, th, thd = x
>         s, c = np.sin(th), np.cos(th)
>         denom = M + m * s * s
>         thdd = ((M + m) * g * s - c * (u + m * l * thd**2 * s)) / (l * denom)
>         pdd = (u + m * l * (thd**2 * s - thdd * c)) / (M + m)
>         # RK2 midpoint step for stability
>         x_mid = x + 0.5 * dt * np.array([pd, pdd, thd, thdd])
>         _, _, thm, thdm = x_mid
>         sm, cm = np.sin(thm), np.cos(thm)
>         dm = M + m * sm * sm
>         thddm = ((M + m) * g * sm - cm * (u + m * l * thdm**2 * sm)) / (l * dm)
>         pddm = (u + m * l * (thdm**2 * sm - thddm * cm)) / (M + m)
>         x = x + dt * np.array([x_mid[1], pddm, thdm, thddm])
>     survived = np.max(np.abs(hist[:, 2])) < np.deg2rad(60) and abs(hist[-1, 2]) < 0.05
>     return np.arange(steps) * dt, hist, survived
>
> max_kick = 0.0
> for kick in np.arange(0.5, 8.0, 0.25):
>     _, _, ok = sim_nonlinear(kick)
>     if ok:
>         max_kick = kick
>     else:
>         print(f"Fails at theta_dot impulse = {kick:.2f} rad/s")
>         break
> print(f"Max surviving angular impulse (with ±30 N limit): {max_kick:.2f} rad/s")
>
> t, hist, _ = sim_nonlinear(max_kick)
> plt.plot(t, np.rad2deg(hist[:, 2]), label="pole angle (deg)")
> plt.plot(t, hist[:, 0], label="cart pos (m)")
> plt.xlabel("time (s)"); plt.grid(True); plt.legend()
> plt.title(f"Nonlinear Cart-Pole LQR Recovery (kick = {max_kick:.2f} rad/s)")
> plt.show()
> ```
> **Expected result:** All 4 closed-loop poles have strictly negative real parts (stable!). With a `±30 N` motor limit, LQR cleanly recovers from strong angular kicks before hitting actuator saturation; raise `u_limit` or increase `Q[2,2]` to widen the basin of attraction — and notice that past ~60°, linearization breaks down and you need swing-up / MPC (next notes!).

---

← [[Modern Robotics (Kinematics & Dynamics)]]  |  **Next:** [[PythonRobotics Algorithms]] — See localization, mapping, planning, and control come alive in plain Python.
