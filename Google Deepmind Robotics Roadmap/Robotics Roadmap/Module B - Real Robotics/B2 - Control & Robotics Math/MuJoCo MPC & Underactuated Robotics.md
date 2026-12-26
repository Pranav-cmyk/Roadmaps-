# MuJoCo MPC & Underactuated Robotics

**Humanoids are underactuated** (you can't directly apply torque to your pelvis floating in mid-air — you only move via ground contacts!). **MuJoCo MPC (MJPC)** synthesizes real-time humanoid walking, cart-pole swing-up, and hand manipulation by dreaming ahead dozens of steps every frame!

### Driving a Car = Model Predictive Control (MPC)

When you drive, you **mentally simulate** steering choices over the next 2 seconds, pick the best path, turn the wheel for **0.05 seconds**, look at the road *again*, and **re-plan from scratch**. That receding-horizon loop is **MPC**!

**Read / clone:** [MuJoCo MPC / MJPC (`google-deepmind/mujoco_mpc`)](https://github.com/google-deepmind/mujoco_mpc) · [MIT 6.832 Underactuated Robotics (Russ Tedrake — Free Book + Code)](https://underactuated.csail.mit.edu/) · [MIT 6.4210 Robotic Manipulation (Russ Tedrake — Free Book)](https://manipulation.csail.mit.edu/)

### Daily milestones

- [ ] **Day 1 (~50 min) — Underactuated Intuition & Phase Portraits:** Watch Russ Tedrake's MIT 6.832 [Lecture 1 (Spring 2019)](https://www.youtube.com/watch?v=VeEqtTgDXFc) (or [Spring 2009](https://www.youtube.com/watch?v=Z8oMbOj9IWM)) and [Lecture 2: The Simple Pendulum](https://www.youtube.com/watch?v=-RRYZ-b9NpI), alongside Ch. 1–2 of [underactuated.csail.mit.edu](https://underactuated.csail.mit.edu/).
	- **Learn specifically:** What separates fully actuated vs underactuated systems (e.g., Acrobot, humanoids), fixed points & stability in phase space $(\theta, \dot{\theta})$, and why energy shaping beats brute-force torque limits.
	- **Done when:** You finish **Ex 3** and can sketch the energy-shaping swing-up control law for a torque-limited pendulum from memory.
- [ ] **Day 2 (~45 min) — Trajectory Optimization & MuJoCo Basics:** Watch [Lecture 7: Trajectory Optimization / Underactuated Systems](https://www.youtube.com/watch?v=O_z6su44sIQ) + [Trossen AI — MuJoCo Tutorial](https://www.youtube.com/watch?v=CfE8tC7p3vs) and skim Kevin Wood's [RL for Robotics (MuJoCo + Gymnasium)](https://www.youtube.com/watch?v=bPtiN8MS-LE).
	- **Learn specifically:** Difference between offline trajectory optimization (solve once) vs receding-horizon MPC (re-solve every frame with live sensor feedback), and how MuJoCo's fast contacts make sampling/derivative MPC real-time.
	- **Done when:** You build and launch the **MJPC GUI** (**Ex 1**).
- [ ] **Day 3 (~35 min) — Live Cost Shaping in MJPC:** Experiment with task cost terms inside MJPC on Humanoid / Quadruped (**Ex 2**).
	- **Learn specifically:** How quadratic/norm cost weights (`upright`, `velocity`, `control`) shape gait style instantaneously with zero RL training loop.
	- **Done when:** You finish **Ex 2** and can demonstrate 2 visibly different gaits just by dragging cost sliders.

### Try it

- [ ] **Ex 1 (Build & Run MJPC):** Build `mujoco_mpc` on your dual-boot Linux LOQ (follow its CMake/Ninja README) and launch the interactive GUI.

> [!check]- Solution — Ex 1
> ```bash
> sudo apt update && sudo apt install -y \
>   cmake ninja-build git libgl1-mesa-dev libxinerama-dev \
>   libxcursor-dev libxi-dev libxrandr-dev libxxf86vm-dev
>
> git clone https://github.com/google-deepmind/mujoco_mpc
> cd mujoco_mpc
> mkdir -p build && cd build
> cmake .. -G Ninja -DCMAKE_BUILD_TYPE=Release
> cmake --build . --target mjpc -j$(nproc)
>
> # Launch the interactive real-time MPC visualizer (pick Cartpole, Quadruped, or Humanoid!)
> ./bin/mjpc
> ```
> **Note:** On first configure, CMake automatically fetches MuJoCo and Abseil/gtest via `FetchContent` (requires internet; takes ~3–8 min on an LOQ).
> **Expected result:** The MJPC GUI opens showing the simulated robot optimizing trajectories live in real time — press `Space` to start/pause, hold `Ctrl + Right-click` on a body to **shove it with a disturbance force**, and watch MPC instantly re-plan recovery footsteps!

- [ ] **Ex 2 (Play With Cost Weights):** Open the **Humanoid** or **Quadruped** task in MJPC — drag the goal target live and tweak cost weights (e.g., upright torso vs energy) to feel reward shaping *instantly* with zero RL training time!

> [!check]- Solution — Ex 2
> Launch `./bin/mjpc --task="Quadruped Flat"` (or `"Humanoid Walk"`), then open the **Task / Residuals** panel on the right sidebar and run these 3 controlled experiments:
> 1. **High `Upright` weight (e.g., 5× default), low `Control` weight:** Torso locks stiff and level, limbs stomp aggressively, high motor torque spikes visible in the **Controls** plot.
> 2. **Raise `Control` / energy weight (5× default):** Motion becomes noticeably softer and lazier — robot takes smaller steps and bends more under disturbances to save power.
> 3. **Zero out `Position` / goal weight, keep `Upright` + `Balance`:** Robot stops chasing the red goal marker and simply balances in place (try poking it with `Ctrl + Right-click`!).
>
> **Switch planner algorithm live:** In the **Agent** panel, compare **`Predictive Sampling`** (simple, derivative-free, noisy) vs **`iLQG`** (smooth gradient-based optimization, much crisper balancing on Cartpole/Acrobot!). That side-by-side intuition translates directly to writing RL reward functions later.

- [ ] **Ex 3 (MIT Ch. 1–3):** Read MIT *Underactuated Robotics* Ch. 1–3 (Pendulum & Acrobot) to understand why *swinging up* uses energy shaping instead of fighting gravity directly.

> [!check]- Solution — Ex 3
> Runnable Python proof of **energy-shaping swing-up + LQR catch** on a torque-limited simple pendulum (`|u| ≤ 0.35·mgl`, too weak to lift straight up statically!):
> ```python
> import numpy as np
> import matplotlib.pyplot as plt
>
> m, l, g, b = 1.0, 1.0, 9.81, 0.05
> u_max = 0.35 * m * g * l  # intentionally < 1.0*m*g*l (cannot overpower gravity directly!)
> E_des = m * g * l         # total energy at upright equilibrium (theta = pi, dtheta = 0)
>
> def wrap_pi(a):
>     return (a + np.pi) % (2.0 * np.pi) - np.pi
>
> th, thd = 0.1, 0.0  # start hanging near bottom (theta = 0)
> dt, T = 0.01, 10.0
> t = np.arange(0, T, dt)
> hist_th, hist_u, hist_mode = [], [], []
>
> for _ in t:
>     err_top = wrap_pi(th - np.pi)
>     if abs(err_top) < 0.35 and abs(thd) < 2.0:
>         # Switch to stabilizing PD/LQR near the upright point!
>         u = -25.0 * err_top - 8.0 * thd
>         mode = "catch"
>     else:
>         # Energy shaping: pump energy when E < E_des, bleed energy when E > E_des
>         E = 0.5 * m * (l * thd)**2 - m * g * l * np.cos(th)
>         u = 1.5 * (E_des - E) * thd
>         mode = "swing-up"
>     u = float(np.clip(u, -u_max, u_max))
>     thdd = (u - b * thd - m * g * l * np.sin(th)) / (m * l**2)
>     thd += thdd * dt
>     th += thd * dt
>     hist_th.append(th); hist_u.append(u); hist_mode.append(mode)
>
> final_err = np.rad2deg(wrap_pi(hist_th[-1] - np.pi))
> print(f"Max torque ratio |u|/mgl = {np.max(np.abs(hist_u))/(m*g*l):.2f}  |  Final upright error = {final_err:.2f}°")
>
> fig, (a1, a2) = plt.subplots(2, 1, sharex=True)
> a1.plot(t, np.rad2deg(hist_th)); a1.axhline(180, ls="--", color="k", alpha=0.5)
> a1.set_ylabel("angle (deg)"); a1.grid(True)
> a2.plot(t, hist_u); a2.axhline(u_max, ls=":", color="r"); a2.axhline(-u_max, ls=":", color="r")
> a2.set_ylabel("torque (N·m)"); a2.set_xlabel("time (s)"); a2.grid(True)
> plt.suptitle("Torque-Limited Pendulum: Energy-Shaping Swing-Up + Upright Catch")
> plt.show()
> ```
> **Key takeaway:** Using only **35%** of the static gravity torque, the pendulum pumps energy back and forth like a kid on a swing (`u ∝ (E_des - E)·θ̇`) until it nears `180°`, then hands off to a local LQR/PD controller to lock straight upright!

---

← [[PythonRobotics Algorithms]]  |  **Next:** [[OpenCV & Camera Calibration]] — Give your robot eyes using your laptop webcam and camera geometry.
