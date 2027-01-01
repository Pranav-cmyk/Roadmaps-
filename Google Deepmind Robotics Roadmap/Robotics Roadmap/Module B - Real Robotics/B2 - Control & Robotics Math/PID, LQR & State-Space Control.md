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

> **Solution (Solution — Ex 1):** [[PID, LQR & State-Space Control — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

### Day 2 (~30 min) — Actuator Saturation & Anti-Windup

- [ ] Watch [Anti-Windup](https://www.youtube.com/watch?v=2L4p18-PaUo).
- [ ] **Focus:** conditional integral clamping when thrust hits `u_max = 15 N`.
- [ ] **Done:** **Ex 2** drops peak overshoot from `6.484 m` → `5.202 m`.

> **Why it matters:** Real motors always saturate—unclamped integral terms store huge invisible overshoot that slams joints or flips drones.

**Try it:**

- [ ] **Ex 2 (Anti-Windup Trap):** Clamp max thrust to `15 N` and watch the `I` (integral) term wind up and cause huge overshoot — then add integral clamping!

> **Solution (Solution — Ex 2):** [[PID, LQR & State-Space Control — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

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

> **Solution (Solution — Ex 3):** [[PID, LQR & State-Space Control — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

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
