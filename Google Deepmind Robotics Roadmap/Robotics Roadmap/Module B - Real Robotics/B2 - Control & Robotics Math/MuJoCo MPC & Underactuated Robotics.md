# MuJoCo MPC & Underactuated Robotics

*1-Week Module · Module B2 · Goal: Understand underactuated energy shaping and tune live receding-horizon MPC on humanoids & quadrupeds in MJPC*

## 1. Introduction

Humanoids are **underactuated** (they have no motor bolted directly to a floating pelvis — motion comes from ground contacts). **MuJoCo MPC (MJPC)** plans real-time walking and manipulation by simulating ahead over fast contact physics.

Think of driving a car: simulate steering ahead ~2 s, execute only the first `0.05 s`, re-observe where you ended up, and **re-plan** — that sliding receding-horizon loop is **MPC**.

**How this builds toward Sim → Humanoid:** This note bridges classical control straight into DeepMind's live physics stack. Playing with MJPC cost weights teaches reward shaping and contact recovery in seconds—no hours-long RL training required.

**Read / clone:** [MuJoCo MPC / MJPC (`google-deepmind/mujoco_mpc`)](https://github.com/google-deepmind/mujoco_mpc) · [MIT 6.832 Underactuated Robotics (Russ Tedrake — Free Book + Code)](https://underactuated.csail.mit.edu/) · [MIT 6.4210 Robotic Manipulation (Russ Tedrake — Free Book)](https://manipulation.csail.mit.edu/)

---

## 2. Quickstart — Jump Straight to What We're Building

Swing a weak pendulum (`|u| ≤ 35%` of gravity torque) straight upright using energy shaping in 10 lines:

```python
import numpy as np
m, l, g, b, th, thd, dt = 1.0, 1.0, 9.81, 0.05, 0.1, 0.0, 0.01
for _ in range(1000):
    err = (th - np.pi + np.pi) % (2 * np.pi) - np.pi
    u = (-25 * err - 8 * thd) if (abs(err) < 0.35 and abs(thd) < 2) else 1.5 * (m*g*l - (0.5*m*(l*thd)**2 - m*g*l*np.cos(th))) * thd
    u = np.clip(u, -0.35*m*g*l, 0.35*m*g*l)
    thd += ((u - b*thd - m*g*l*np.sin(th)) / (m*l**2)) * dt; th += thd * dt
print(f"Final angle from upright: {np.rad2deg((th - np.pi + np.pi) % (2*np.pi) - np.pi):.2f}°")
```
**Expected output:** `Final angle from upright: 0.00°` (pumps energy cleanly and catches at the top!).

---

## 3. Daily Milestones (1-Week Module)

### Day 1 (~45 min) — Underactuation & Intro Lecture (Part 1)

- [ ] Watch MIT 6.832 [Lec 1 (2019)](https://www.youtube.com/watch?v=VeEqtTgDXFc) *(Part 1: 0:00–0:40)* (or [2009](https://www.youtube.com/watch?v=Z8oMbOj9IWM), *first 40 min*).
- [ ] **Focus:** what makes a robot **underactuated** (floating-base humanoids, Acrobot) vs fully actuated.
- [ ] **Done:** you can explain why a humanoid can't just use naive inverse dynamics everywhere.

> **Why it matters:** Real actuators are weak and humanoids float freely — learning to work *with* natural physics beats trying to overpower gravity.

### Day 2 (~50 min) — Phase Portraits & Energy Shaping

- [ ] Watch [Lec 2 Simple Pendulum](https://www.youtube.com/watch?v=-RRYZ-b9NpI) *(first 40 min)* & read Ch. 1–2 of [underactuated.csail.mit.edu](https://underactuated.csail.mit.edu/).
- [ ] **Focus:** $(\theta, \dot{\theta})$ fixed points, phase portraits, and energy shaping.
- [ ] **Done:** **Ex 3** energy-shaping law sketched & run.

> **Why it matters:** Energy shaping shows how a tiny 35%-strength actuator can still swing up and balance a heavy limb.

**Try it:**

- [ ] **Ex 3 (MIT Ch. 1–3):** Read MIT *Underactuated Robotics* Ch. 1–3 (Pendulum & **Acrobot**, 2-link underactuated arm) to understand why *swinging up* uses energy shaping instead of fighting gravity directly.

> **Solution (Solution — Ex 3):** [[MuJoCo MPC & Underactuated Robotics — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

### Day 3 (~45 min) — Trajectory Optimization (Part 1)

- [ ] Watch [Lec 7 Traj Opt](https://www.youtube.com/watch?v=O_z6su44sIQ) *(first 40 min)* & skim [RL for Robotics](https://www.youtube.com/watch?v=bPtiN8MS-LE) *(first 20 min)*.
- [ ] **Focus:** offline **Traj Opt** (trajectory optimization) vs live receding-horizon **MPC**.
- [ ] **Done:** you can list 1 strength and 1 weakness of offline traj opt vs online MPC.

> **Why it matters:** Offline plans break on the first unexpected shove — MJPC shows how fast real-time re-planning recovers instantly.

### Day 4 (~50 min) — Build & Launch MuJoCo MPC (MJPC)

- [ ] Watch [Trossen MuJoCo Tutorial](https://www.youtube.com/watch?v=CfE8tC7p3vs) *(first 30 min)*.
- [ ] **Focus:** CMake/Ninja build, `Space` pause/play, and `Ctrl + Right-click` perturbations.
- [ ] **Done:** **Ex 1** **MJPC** GUI builds & runs.

> **Why it matters:** Shoving a simulated quadruped or humanoid in real time builds instant gut feel for contact physics and balance recovery.

**Try it:**

- [ ] **Ex 1 (Build & Run MJPC):** Build `mujoco_mpc` on your dual-boot Linux LOQ (follow its **CMake/Ninja** build README) and launch the interactive GUI.

> **Solution (Solution — Ex 1):** [[MuJoCo MPC & Underactuated Robotics — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

### Day 5 (~35 min) — Live Cost Shaping & Planner Comparison

- [ ] Tune task cost weights on Humanoid or Quadruped (**Ex 2**).
- [ ] **Focus:** `upright`, `velocity`, and `control` weight tradeoffs; **`Predictive Sampling`** vs **`iLQG`**.
- [ ] **Done:** 2 visibly distinct gaits produced live via sliders.

> **Why it matters:** Developing intuition for how cost weights bend behavior pays off immediately when designing RL rewards later in the roadmap.

**Try it:**

- [ ] **Ex 2 (Play With Cost Weights):** Open the **Humanoid** or **Quadruped** task in **MJPC** — drag the goal target live and tweak cost weights (e.g., upright torso vs energy) to feel reward shaping *instantly* with zero **RL** (reinforcement learning) training time!

> **Solution (Solution — Ex 2):** [[MuJoCo MPC & Underactuated Robotics — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

---

## 4. Key Terms Used

| Term / Symbol | Plain-English meaning |
|---|---|
| `Underactuated` | Fewer independent motors than degrees of freedom (e.g., floating-base humanoids) |
| `MPC` | Model Predictive Control — simulate ahead, run the first tiny step, re-observe, and re-plan |
| `MJPC` (`mujoco_mpc`) | Google DeepMind's real-time interactive MuJoCo MPC app |
| `Receding-horizon` | Sliding lookahead window (e.g., always planning the next ~2 s forward) |
| `Traj Opt` | Trajectory Optimization — solving an entire motion plan mathematically (often offline) |
| `Phase portrait` | Plot of angle `θ` vs angular velocity `θ̇` showing how motion flows toward or away from balance |
| `θ` (`th`) / `θ̇` (`thd`) | Pendulum angle (`rad`; `π` = `180°` upright) and angular velocity (`rad/s`) |
| `Fixed point` | Equilibrium state where the system stays still if left alone (bottom = stable, top = unstable) |
| `Energy shaping` | Pumping energy in to match the upright energy level instead of fighting gravity head-on |
| `E` / `E_des` | Current mechanical energy (kinetic + potential) and desired upright energy (`mgl`) |
| `m` / `l` / `g` / `b` | Mass, pendulum length, gravity (`9.81 m/s²`), and joint damping/friction |
| `u` / `u_max` | Motor torque (`N·m`) and torque limit (`0.35·mgl`, just 35% of static gravity torque) |
| `wrap_pi` | Helper wrapping any angle into `[-π, π]` so errors across `±180°` never jump |
| `PD` / `LQR` | Proportional-Derivative / Linear Quadratic Regulator — local controllers catching near upright |
| `Cost weights` / `Residuals` | Tunable penalties (`Upright`, `Balance`, `Control`, `Position`) steering MJPC's behavior |
| `RL` | Reinforcement Learning — trial-and-error policy training (slower than live MJPC tuning) |
| `Predictive Sampling` | Derivative-free MJPC planner testing noisy action samples and picking the lowest cost |
| `iLQG` | Iterative Linear Quadratic Gaussian — gradient-based planner producing smoother trajectories |
| `CMake` / `Ninja` / `-j$(nproc)` | Build generator, fast parallel builder, and flag using all CPU cores |
| `Acrobot` | Classic 2-link underactuated pendulum with a motor only at the elbow |

---

## 5. Next Module

← [[PythonRobotics Algorithms]]  |  **Next:** [[OpenCV & Camera Calibration]] — Give your robot eyes using your laptop webcam and camera geometry.
