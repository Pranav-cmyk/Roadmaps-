# MuJoCo MPC & Underactuated Robotics

Humanoids are **underactuated** (they have no motor bolted directly to a floating pelvis — motion comes from ground contacts). **MuJoCo MPC (MJPC)** plans real-time walking and manipulation by simulating ahead over fast contact physics.

### Terms used here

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

### Driving a Car = Model Predictive Control (MPC)

Simulate steering ahead ~2 s, execute only the first `0.05 s`, re-observe where you ended up, and **re-plan** — that sliding receding-horizon loop is **MPC**.

**Read / clone:** [MuJoCo MPC / MJPC (`google-deepmind/mujoco_mpc`)](https://github.com/google-deepmind/mujoco_mpc) · [MIT 6.832 Underactuated Robotics (Russ Tedrake — Free Book + Code)](https://underactuated.csail.mit.edu/) · [MIT 6.4210 Robotic Manipulation (Russ Tedrake — Free Book)](https://manipulation.csail.mit.edu/)

---

### Daily milestones

#### Day 1 (~50 min) — Underactuated & Phase Portraits

- [ ] Watch MIT 6.832 [Lec 1 (2019)](https://www.youtube.com/watch?v=VeEqtTgDXFc) (or [2009](https://www.youtube.com/watch?v=Z8oMbOj9IWM)), [Lec 2 Simple Pendulum](https://www.youtube.com/watch?v=-RRYZ-b9NpI) & read Ch. 1–2 of [underactuated.csail.mit.edu](https://underactuated.csail.mit.edu/).
- [ ] **Focus:** underactuation, $(\theta, \dot{\theta})$ fixed points, and energy shaping.
- [ ] **Done:** **Ex 3** energy-shaping law sketched from memory.

> **Why it matters:** Real actuators are weak and humanoids float freely — learning to work *with* natural physics beats trying to overpower gravity.

**Try it:**

- [ ] **Ex 3 (MIT Ch. 1–3):** Read MIT *Underactuated Robotics* Ch. 1–3 (Pendulum & **Acrobot**, 2-link underactuated arm) to understand why *swinging up* uses energy shaping instead of fighting gravity directly.

> [!check]- Solution — Ex 3
> Energy-shaping swing-up + upright PD/LQR catch with `|u| ≤ 0.35·mgl`:
> ```python
> import numpy as np
> import matplotlib.pyplot as plt
>
> m, l, g, b = 1.0, 1.0, 9.81, 0.05
> u_max, E_des = 0.35 * m * g * l, m * g * l
> wrap_pi = lambda a: (a + np.pi) % (2.0 * np.pi) - np.pi
> th, thd, dt = 0.1, 0.0, 0.01
> t = np.arange(0, 10.0, dt)
> hist_th, hist_u = [], []
> for _ in t:
>     err_top = wrap_pi(th - np.pi)
>     if abs(err_top) < 0.35 and abs(thd) < 2.0:
>         u = -25.0 * err_top - 8.0 * thd
>     else:
>         E = 0.5 * m * (l * thd)**2 - m * g * l * np.cos(th)
>         u = 1.5 * (E_des - E) * thd
>     u = float(np.clip(u, -u_max, u_max))
>     thd += ((u - b * thd - m * g * l * np.sin(th)) / (m * l**2)) * dt
>     th += thd * dt
>     hist_th.append(th); hist_u.append(u)
> print(f"|u|/mgl={np.max(np.abs(hist_u))/(m*g*l):.2f}  final_err={np.rad2deg(wrap_pi(hist_th[-1]-np.pi)):.2f}°")
>
> fig, (a1, a2) = plt.subplots(2, 1, sharex=True)
> a1.plot(t, np.rad2deg(hist_th)); a1.axhline(180, ls="--", color="k", alpha=0.5); a1.set_ylabel("deg"); a1.grid(True)
> a2.plot(t, hist_u); a2.axhline(u_max, ls=":", color="r"); a2.axhline(-u_max, ls=":", color="r")
> a2.set_ylabel("N·m"); a2.set_xlabel("time (s)"); a2.grid(True)
> plt.suptitle("Energy-Shaping Swing-Up + Upright Catch"); plt.show()
> ```
> **Takeaway:** With only 35% of static gravity torque, $u \propto (E_{\text{des}} - E)\dot{\theta}$ pumps up to `180°` and hands off to local stabilization.

#### Day 2 (~45 min) — Traj Opt & MuJoCo

- [ ] Watch [Lec 7 Traj Opt](https://www.youtube.com/watch?v=O_z6su44sIQ) + [Trossen MuJoCo Tutorial](https://www.youtube.com/watch?v=CfE8tC7p3vs), skim [RL for Robotics](https://www.youtube.com/watch?v=bPtiN8MS-LE).
- [ ] **Focus:** offline **Traj Opt** (trajectory optimization) vs live receding-horizon **MPC**.
- [ ] **Done:** **Ex 1** **MJPC** GUI builds & runs.

> **Why it matters:** Offline plans break on the first unexpected shove — MJPC shows how fast real-time re-planning recovers instantly.

**Try it:**

- [ ] **Ex 1 (Build & Run MJPC):** Build `mujoco_mpc` on your dual-boot Linux LOQ (follow its **CMake/Ninja** build README) and launch the interactive GUI.

> [!check]- Solution — Ex 1
> ```bash
> sudo apt update && sudo apt install -y \
>   cmake ninja-build git libgl1-mesa-dev libxinerama-dev \
>   libxcursor-dev libxi-dev libxrandr-dev libxxf86vm-dev
> git clone https://github.com/google-deepmind/mujoco_mpc && cd mujoco_mpc
> mkdir -p build && cd build
> cmake .. -G Ninja -DCMAKE_BUILD_TYPE=Release && cmake --build . --target mjpc -j$(nproc)
> ./bin/mjpc
> ```
> **Expected:** First build fetches deps (~3–8 min). Press `Space` to start/pause; `Ctrl + Right-click` drags/shoves bodies to watch live MPC recovery.

#### Day 3 (~35 min) — Live Cost Shaping

- [ ] Tune task cost weights on Humanoid or Quadruped (**Ex 2**).
- [ ] **Focus:** `upright`, `velocity`, and `control` weight tradeoffs.
- [ ] **Done:** 2 visibly distinct gaits produced live via sliders.

> **Why it matters:** Developing intuition for how cost weights bend behavior pays off immediately when designing RL rewards later in the roadmap.

**Try it:**

- [ ] **Ex 2 (Play With Cost Weights):** Open the **Humanoid** or **Quadruped** task in **MJPC** — drag the goal target live and tweak cost weights (e.g., upright torso vs energy) to feel reward shaping *instantly* with zero **RL** (reinforcement learning) training time!

> [!check]- Solution — Ex 2
> Run `./bin/mjpc --task="Quadruped Flat"` (or `"Humanoid Walk"`), open **Task / Residuals**:
> 1. **5× `Upright`, low `Control`:** Stiff level torso, aggressive stomping, high torque spikes.
> 2. **5× `Control`:** Softer, lower-power steps; yields more under pushes.
> 3. **Zero `Position`, keep `Upright` + `Balance`:** Balances in place (test with `Ctrl + Right-click`).
>
> In **Agent**, compare **`Predictive Sampling`** (derivative-free, noisy) vs **`iLQG`** (smooth gradient-based, crisper balancing).

---

← [[PythonRobotics Algorithms]]  |  **Next:** [[OpenCV & Camera Calibration]] — Give your robot eyes using your laptop webcam and camera geometry.
