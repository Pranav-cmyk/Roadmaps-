# MuJoCo MPC & Underactuated Robotics

Humanoids are **underactuated** (no direct torque on a floating pelvis — motion comes from ground contacts). **MuJoCo MPC (MJPC)** plans real-time receding-horizon walking and manipulation over fast contact physics.

### Driving a Car = Model Predictive Control (MPC)

Simulate steering ahead ~2 s, execute the first `0.05 s`, re-observe, and **re-plan** — that receding-horizon loop is **MPC**.

**Read / clone:** [MuJoCo MPC / MJPC (`google-deepmind/mujoco_mpc`)](https://github.com/google-deepmind/mujoco_mpc) · [MIT 6.832 Underactuated Robotics (Russ Tedrake — Free Book + Code)](https://underactuated.csail.mit.edu/) · [MIT 6.4210 Robotic Manipulation (Russ Tedrake — Free Book)](https://manipulation.csail.mit.edu/)

### Daily milestones

- [ ] **Day 1 (~50 min) — Underactuated & Phase Portraits:** MIT 6.832 [Lec 1 (2019)](https://www.youtube.com/watch?v=VeEqtTgDXFc) (or [2009](https://www.youtube.com/watch?v=Z8oMbOj9IWM)), [Lec 2 Simple Pendulum](https://www.youtube.com/watch?v=-RRYZ-b9NpI) & Ch. 1–2 of [underactuated.csail.mit.edu](https://underactuated.csail.mit.edu/). *Focus:* underactuation, $(\theta, \dot{\theta})$ fixed points, energy shaping. *Done:* **Ex 3** energy-shaping law sketched from memory.
- [ ] **Day 2 (~45 min) — Traj Opt & MuJoCo:** [Lec 7 Traj Opt](https://www.youtube.com/watch?v=O_z6su44sIQ) + [Trossen MuJoCo Tutorial](https://www.youtube.com/watch?v=CfE8tC7p3vs), skim [RL for Robotics](https://www.youtube.com/watch?v=bPtiN8MS-LE). *Focus:* offline traj opt vs receding-horizon MPC. *Done:* **Ex 1** MJPC GUI builds & runs.
- [ ] **Day 3 (~35 min) — Live Cost Shaping:** Tune task costs on Humanoid/Quadruped (**Ex 2**). *Focus:* `upright`, `velocity`, `control` weight tradeoffs. *Done:* 2 visibly distinct gaits via sliders.

### Try it

- [ ] **Ex 1 (Build & Run MJPC):** Build `mujoco_mpc` on your dual-boot Linux LOQ (follow its CMake/Ninja README) and launch the interactive GUI.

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

- [ ] **Ex 2 (Play With Cost Weights):** Open the **Humanoid** or **Quadruped** task in MJPC — drag the goal target live and tweak cost weights (e.g., upright torso vs energy) to feel reward shaping *instantly* with zero RL training time!

> [!check]- Solution — Ex 2
> Run `./bin/mjpc --task="Quadruped Flat"` (or `"Humanoid Walk"`), open **Task / Residuals**:
> 1. **5× `Upright`, low `Control`:** Stiff level torso, aggressive stomping, high torque spikes.
> 2. **5× `Control`:** Softer, lower-power steps; yields more under pushes.
> 3. **Zero `Position`, keep `Upright` + `Balance`:** Balances in place (test with `Ctrl + Right-click`).
>
> In **Agent**, compare **`Predictive Sampling`** (derivative-free, noisy) vs **`iLQG`** (smooth gradient-based, crisper balancing).

- [ ] **Ex 3 (MIT Ch. 1–3):** Read MIT *Underactuated Robotics* Ch. 1–3 (Pendulum & Acrobot) to understand why *swinging up* uses energy shaping instead of fighting gravity directly.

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

---

← [[PythonRobotics Algorithms]]  |  **Next:** [[OpenCV & Camera Calibration]] — Give your robot eyes using your laptop webcam and camera geometry.
