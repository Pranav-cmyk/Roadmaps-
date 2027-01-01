# PID, LQR & State-Space Control

*1-Week Module · Module B2 · Goal: Tune rock-solid PID loops (with anti-windup) and compute optimal LQR gains (`u = -Kx`) to balance a cart-pole*

## 1. Introduction

Frontier robots pair fast, low-level classical loops (**PID** and **LQR**) with learned high-level AI policies for rock-solid balance and tracking.

- **PID:** Hand-tuned `Kp, Ki, Kd` gains applied to each separate error channel.
- **LQR:** Minimizes $\sum x^\top Q x + u^\top R u$ given `(A, B, Q, R)` → returns the optimal gain matrix `K` (`u = -Kx`).

**How this builds toward Sim → Humanoid:** Even RL-trained humanoids run low-level PD/PID torque loops on every joint at 500–1000 Hz, and LQR's `Q`/`R` cost tradeoff is the exact mental ancestor of MPC and RL reward shaping.

**Read / clone:** [PythonRobotics (PID, LQR, MPC demos)](https://github.com/AtsushiSakai/PythonRobotics) · [MIT Underactuated Robotics — Linear Control & LQR](https://underactuated.csail.mit.edu/)

---

## 2. Quickstart — Jump Straight to What We're Building

Compute an optimal LQR feedback gain matrix `K` for a cart-pole and verify all 4 closed-loop poles are stable in 8 lines:

```python
import numpy as np
from scipy.linalg import solve_continuous_are
M, m, l, g = 1.0, 0.2, 0.5, 9.81
A = np.array([[0, 1, 0, 0], [0, 0, -m*g/M, 0], [0, 0, 0, 1], [0, 0, (M+m)*g/(M*l), 0]])
B = np.array([[0], [1/M], [0], [-1/(M*l)]])
K = np.linalg.inv([[0.1]]) @ B.T @ solve_continuous_are(A, B, np.diag([1, 0.5, 20, 2]), [[0.1]])
print("K:", np.round(K, 2), "| stable:", np.all(np.real(np.linalg.eigvals(A - B @ K)) < 0))
```
**Expected output:** Prints 4 optimal gain numbers and `stable: True`.

---

## 3. Daily Milestones (1-Week Module)

### Day 1 (~40 min) — PID Intuition & Gravity Droop

- [ ] Watch [Brian Douglas PID](https://www.youtube.com/watch?v=UR0hOmjaHp0) + [PID Examples](https://www.youtube.com/watch?v=XfAt6hNV8XM).
- [ ] **Focus:** P oscillation, PD droop `mg/Kp`, and derivative-on-measurement (`-Kd*v`).
- [ ] **Done:** **Ex 1** reproduces `4.019 m` PD droop and `5.000 m` PID convergence.

> **Why it matters:** Almost every real drone or robot joint fails first from derivative kick or steady-state droop — not missing math.

**Try it:**

- [ ] **Ex 1 (Tune PID From Scratch):** Write a 1D drone-altitude **PID** (Proportional-Integral-Derivative) simulator (`m = 1 kg`, gravity `g = 9.81`). Step target `0 → 5 m`: observe pure P (oscillates forever), PD (steady-state droop under gravity!), and PID (zero steady-state error!).

> [!check]- Solution — Ex 1
> ```python
> import numpy as np
> import matplotlib.pyplot as plt
>
> def sim_drone(kp, ki, kd, target=5.0, T=15.0, dt=0.01):
>     m, g, n = 1.0, 9.81, int(T / dt)
>     t = np.arange(n) * dt
>     z = v = integ = 0.0
>     hist_z = np.zeros(n)
>     for i in range(n):
>         e = target - z
>         integ += e * dt
>         u = max(0.0, kp * e + ki * integ - kd * v)  # derivative-on-measurement
>         v += ((u - m * g) / m) * dt
>         z += v * dt
>         hist_z[i] = z
>     return t, hist_z
>
> t, z_p = sim_drone(4.0, 0.0, 0.0)
> _, z_pd = sim_drone(10.0, 0.0, 6.0)
> _, z_pid = sim_drone(10.0, 4.0, 6.0)
> print(f"P   final={z_p[-1]:.3f}  peak={z_p.max():.3f}")
> print(f"PD  final={z_pd[-1]:.3f}  peak={z_pd.max():.3f}  (droop = mg/kp = 0.981 m)")
> print(f"PID final={z_pid[-1]:.3f}  peak={z_pid.max():.3f}")
>
> plt.plot(t, z_p, label="P"); plt.plot(t, z_pd, label="PD"); plt.plot(t, z_pid, label="PID")
> plt.axhline(5.0, ls="--", color="k", alpha=0.5, label="target 5 m")
> plt.xlabel("time (s)"); plt.ylabel("altitude (m)"); plt.grid(True); plt.legend()
> plt.title("1D Drone Altitude: P vs PD vs PID"); plt.show()
> ```
> **Expected:** `P` oscillates (peak `5.097 m`), `PD` droops to `4.019 m`, `PID` hits `5.000 m` (peak `5.243 m`).

### Day 2 (~30 min) — Actuator Saturation & Anti-Windup

- [ ] Watch [Anti-Windup](https://www.youtube.com/watch?v=2L4p18-PaUo).
- [ ] **Focus:** conditional integral clamping when thrust hits `u_max = 15 N`.
- [ ] **Done:** **Ex 2** drops peak overshoot from `6.484 m` → `5.202 m`.

> **Why it matters:** Real motors always saturate—unclamped integral terms store huge invisible overshoot that slams joints or flips drones.

**Try it:**

- [ ] **Ex 2 (Anti-Windup Trap):** Clamp max thrust to `15 N` and watch the `I` (integral) term wind up and cause huge overshoot — then add integral clamping!

> [!check]- Solution — Ex 2
> ```python
> import numpy as np
> import matplotlib.pyplot as plt
>
> def sim_clamped(kp=10.0, ki=6.0, kd=6.0, u_max=15.0, anti_windup=False):
>     m, g, target, dt, n = 1.0, 9.81, 5.0, 0.01, 1500
>     t = np.arange(n) * dt
>     z = v = integ = 0.0
>     hist_z, hist_i = np.zeros(n), np.zeros(n)
>     for i in range(n):
>         e = target - z
>         cand_i = integ + e * dt
>         u_raw = kp * e + ki * cand_i - kd * v
>         u = float(np.clip(u_raw, 0.0, u_max))
>         if (not anti_windup) or (u == u_raw) or (e * (u_raw - u) < 0.0):
>             integ = cand_i
>         v += ((u - m * g) / m) * dt
>         z += v * dt
>         hist_z[i], hist_i[i] = z, integ
>     return t, hist_z, hist_i
>
> t, z_bad, i_bad = sim_clamped(anti_windup=False)
> _, z_ok, i_ok = sim_clamped(anti_windup=True)
> print(f"No AW | peak={z_bad.max():.3f} m  final={z_bad[-1]:.3f} m")
> print(f"AW    | peak={z_ok.max():.3f} m  final={z_ok[-1]:.3f} m")
>
> fig, (ax1, ax2) = plt.subplots(2, 1, sharex=True)
> ax1.plot(t, z_bad, label="no AW"); ax1.plot(t, z_ok, label="clamped")
> ax1.axhline(5.0, ls="--", color="k", alpha=0.5); ax1.set_ylabel("z (m)"); ax1.legend(); ax1.grid(True)
> ax2.plot(t, i_bad, label="I wound up"); ax2.plot(t, i_ok, label="I clamped")
> ax2.set_ylabel("integral"); ax2.set_xlabel("time (s)"); ax2.legend(); ax2.grid(True)
> plt.show()
> ```
> **Expected:** Peak drops from `6.484 m` → `5.202 m` (for `ki=4.0`: `5.800 m` → `5.000 m`).

### Day 3 (~45 min) — State-Space & Observability

- [ ] Watch Brunton [Laplace & Transfer Functions](https://www.youtube.com/watch?v=0mnTByVKqLM) + [Observability](https://www.youtube.com/watch?v=iRZmJBcg1ZA) + [LQR for the Inverted Pendulum](https://www.youtube.com/watch?v=1_UobILf3cc).
- [ ] **Focus:** `ẋ = Ax + Bu`, **LHP** (left-half-plane) poles, and linearizing `sin(θ) ≈ θ, cos(θ) ≈ 1` near upright.
- [ ] **Done:** derive cart-pole `(A, B)` & confirm `Re(eig(A-BK)) < 0`.

> **Why it matters:** State-space equations let one matrix law (`u = -Kx`) balance coupled joints simultaneously instead of hand-tuning competing PID loops.

### Day 4 (~40 min) — Robustness & LQR Tuning

- [ ] Watch Brunton [Sensitivity & Robustness](https://www.youtube.com/watch?v=7lzH-HnUFZg) + [Loop Shaping](https://www.youtube.com/watch?v=sfNwLmgK5sE).
- [ ] **Focus:** `Q` (tracking error penalty) vs `R` (actuator effort/noise penalty).
- [ ] **Done:** **Ex 3** max surviving impulse push logged.

> **Why it matters:** Learning how `Q`/`R` tradeoffs shape stiffness directly prepares you for tuning **MPC** costs and **RL** reward functions later.

**Try it:**

- [ ] **Ex 3 (LQR Cart-Pole):** Linearize the cart-pole around $\theta = 0$ (straight upright), compute `K` (optimal gain matrix) with `scipy.linalg.solve_continuous_are`, and kick the pole with an impulse disturbance. How big a push can **LQR** survive?

> [!check]- Solution — Ex 3
> ```python
> import numpy as np
> import matplotlib.pyplot as plt
> from scipy.linalg import solve_continuous_are
>
> M, m, l, g = 1.0, 0.2, 0.5, 9.81
> A = np.array([
>     [0.0, 1.0, 0.0, 0.0],
>     [0.0, 0.0, -m * g / M, 0.0],
>     [0.0, 0.0, 0.0, 1.0],
>     [0.0, 0.0, (M + m) * g / (M * l), 0.0],
> ])
> B = np.array([[0.0], [1.0 / M], [0.0], [-1.0 / (M * l)]])
> Q = np.diag([1.0, 0.5, 20.0, 2.0])
> R = np.array([[0.1]])
> K = np.linalg.inv(R) @ B.T @ solve_continuous_are(A, B, Q, R)
> print("K:", np.round(K, 3), "| poles:", np.round(np.linalg.eigvals(A - B @ K), 3))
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
>         thdd = ((M + m) * g * s - c * (u + m * l * thd**2 * s)) / (l * (M + m * s * s))
>         pdd = (u + m * l * (thd**2 * s - thdd * c)) / (M + m)
>         xm = x + 0.5 * dt * np.array([pd, pdd, thd, thdd])
>         sm, cm = np.sin(xm[2]), np.cos(xm[2])
>         thddm = ((M + m) * g * sm - cm * (u + m * l * xm[3]**2 * sm)) / (l * (M + m * sm * sm))
>         pddm = (u + m * l * (xm[3]**2 * sm - thddm * cm)) / (M + m)
>         x = x + dt * np.array([xm[1], pddm, xm[3], thddm])
>     ok = np.max(np.abs(hist[:, 2])) < np.deg2rad(60) and abs(hist[-1, 2]) < 0.05
>     return np.arange(steps) * dt, hist, ok
>
> max_kick = 0.0
> for kick in np.arange(0.5, 8.0, 0.25):
>     if sim_nonlinear(kick)[2]:
>         max_kick = kick
>     else:
>         print(f"Fails at {kick:.2f} rad/s"); break
> print(f"Max surviving kick (±30 N): {max_kick:.2f} rad/s")
>
> t, hist, _ = sim_nonlinear(max_kick)
> plt.plot(t, np.rad2deg(hist[:, 2]), label="pole (deg)")
> plt.plot(t, hist[:, 0], label="cart (m)")
> plt.xlabel("time (s)"); plt.grid(True); plt.legend()
> plt.title(f"Cart-Pole LQR Recovery (kick={max_kick:.2f} rad/s)"); plt.show()
> ```
> **Expected:** All 4 closed-loop poles have negative real parts; past ~60°, linearization fails (motivates swing-up/MPC).

### Day 5 (~20 min) — `Q`/`R` Tradeoff Experiment

- [ ] Re-run **Ex 3** once with `R = [[5.0]]` (lazy, cheap control) and once with `Q = diag([1, 0.5, 100, 2])` (stiff pole tracking).
- [ ] Optional bridge to MPC: watch [Steve Brunton — Model Predictive Control](https://www.youtube.com/watch?v=YwodGM2eoy4).
- [ ] **Focus:** noting how pole locations and max surviving kick shift.
- [ ] **Done:** Ready to animate planning, localization, and MPC in PythonRobotics!

> **Why it matters:** Watching `Q` and `R` directly bend physical behavior builds intuition you'll reuse in every MPC and RL project ahead.

---

## 4. Key Terms Used

| Term / Symbol | Plain-English meaning |
|---|---|
| `PID` | Proportional-Integral-Derivative — classic feedback loop reacting to present, past, and changing error |
| `P` / `PD` | Proportional-only (oscillates) / Proportional-Derivative (no integral term, so it sags under gravity) |
| `Kp` / `Ki` / `Kd` | PID tuning gains: `Kp` pushes on current error, `Ki` removes steady offset, `Kd` damps overshoot |
| `LQR` | Linear Quadratic Regulator — optimal controller solving for feedback gains mathematically |
| `x` / `u` | System state vector (positions, velocities, angles) and control command (force or torque) |
| `xᵀ Q x + uᵀ R u` | Quadratic cost balancing tracking error (`x`) against actuator effort (`u`) |
| `Q` / `R` | Weight matrices: higher `Q` demands tighter tracking; higher `R` favors gentler, cheaper control |
| `A` / `B` | Linearized dynamics matrices in `ẋ = Ax + Bu`: natural drift (`A`) and control effect (`B`) |
| `ẋ` | Time derivative of state `x` (rate of change of every state variable) |
| `K` | Optimal feedback gain matrix used in `u = -Kx` |
| `LHP` / `Re(eig(A-BK)) < 0` | Left-Half Plane — eigenvalues (poles) with negative real parts mean errors decay safely to zero |
| `ARE` (`solve_continuous_are`) | Algebraic Riccati Equation — matrix equation SciPy solves to compute LQR's optimal `K` |
| `droop` (`mg/Kp`) | Steady-state height sag under gravity when a PD controller lacks an integral (`I`) term |
| `derivative-on-measurement` | Using `-Kd*v` (measured speed) instead of error derivative to avoid spikes when targets jump |
| `Anti-windup` (`AW`) | Pausing integral buildup when thrust/torque is maxed out, preventing huge overshoot |
| `u_max` / `u_limit` | Maximum allowed actuator force or thrust (saturation limit) |
| `m` / `M` / `l` / `g` | Drone or pole mass (`m`), cart mass (`M`), pole length (`l`), gravity (`9.81 m/s²`) |
| `θ` (`th`) / `θ̇` (`thd`) | Pole angle from straight up (`rad`, `0` = upright) and angular velocity (`rad/s`) |
| `p` / `pd` / `pdd` | Cart position (`m`), velocity (`m/s`), and acceleration (`m/s²`) |
| `MPC` | Model Predictive Control — repeatedly optimizing over a future horizon when linear rules break down |
| `Laplace` / `Transfer Function` | Frequency-domain math turning differential equations into simple input/output ratios |
| `Observability` | Whether hidden internal states can be inferred from sensor measurements |
| `Loop Shaping` | Tuning gain across frequencies to balance speed, stability margin, and noise rejection |

---

## 5. Next Module

← [[MR Part 4 — Planning, Control, Grasping & Mobile (Ch. 10–13 + RTB)]] · [[Modern Robotics (Kinematics & Dynamics)]]  |  **Next:** [[PythonRobotics Algorithms]] — See localization, mapping, planning, and control come alive in plain Python.
