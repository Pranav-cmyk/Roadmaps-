# MuJoCo Core & MJCF (`google-deepmind/mujoco`)

*1-Week Module · Module B4 (Simulation Stack) · Goal: Write MJCF robots by hand, run PD control with gravity compensation, and tune contact physics*

## 1. Introduction

**MuJoCo** is DeepMind's fast, exact physics engine behind `dm_control`, `mujoco_mpc`, `mujoco_playground`, and `aloha_sim`. Learning **MJCF** (its plain-text XML robot format) is one of the highest-return skills in all of robotics.

In our **Sim → Humanoid** path, this is the foundation under every physics simulator we touch — from tabletop arms to the Unitree G1 humanoid. Every MJCF file is just a **Tree of Bodies + Joints + Actuators**:

```xml
<body name="upper_arm" pos="0 0 0.5">
  <joint name="shoulder" type="hinge" axis="0 1 0" range="-90 90"/>
  <geom type="capsule" size="0.03 0.2" mass="1.0"/>
</body>
```

- **Body:** coordinate frame with mass/inertia.
- **Joint:** motion relative to parent (`hinge`, `slide`, `free`).
- **Actuator:** applies force/torque/PD control (spring-damper motor command).

**Read / clone:** [MuJoCo (`google-deepmind/mujoco`)](https://github.com/google-deepmind/mujoco) · [Comprehensive Intro to MuJoCo (from your canvas!)](https://github.com/HaoxiangYou/MujocoTutorials)

## 2. Quickstart — Jump Straight to What We're Building

By the end of the week you'll drop a hand-written MJCF robot straight into MuJoCo's interactive 3D viewer and poke it live:

```bash
python -m mujoco.viewer --mjcf=double_pendulum.xml
```

**Expected output:** Hanging capsules at `z = 1.5 m`; hold `Ctrl` + right-drag to swing them chaotically and watch damping decay.

## 3. Daily Milestones (1-Week Module)

### Day 1 (~40 min) — MJCF Basics

- [ ] Watch [Trossen AI MuJoCo Tutorial](https://www.youtube.com/watch?v=CfE8tC7p3vs) (first ~20 min) and browse [MujocoTutorials](https://github.com/HaoxiangYou/MujocoTutorials) XML examples.
- [ ] Focus on `<body>` nesting, `hinge`/`slide`/`free` joints, and `<compiler angle="degree"/>`.
- [ ] Done when **Ex 1** double pendulum drags smoothly in `mujoco.viewer`.

> **Why it matters:** Being able to read and tweak `MJCF` by hand lets you build quick test rigs in minutes instead of fighting giant CAD exports.

**Try it:**

- [ ] **Ex 1 (Build From Scratch):** Write a `double_pendulum.xml` (`MJCF` file) by hand and drop it into `python -m mujoco.viewer` — poke it with `Ctrl + Right-Click` drag!

> [!check]- Solution — Ex 1
> Save as `double_pendulum.xml`:
> ```xml
> <mujoco model="double_pendulum">
>   <compiler angle="degree" coordinate="local"/>
>   <option timestep="0.002" gravity="0 0 -9.81" integrator="RK4"/>
>   <worldbody>
>     <light pos="0 -2 3" dir="0 1 -1"/>
>     <geom name="floor" type="plane" size="2 2 0.1" rgba="0.85 0.85 0.88 1"/>
>     <site name="pivot" pos="0 0 1.5" size="0.04" rgba="0.2 0.2 0.2 1"/>
>     <body name="link1" pos="0 0 1.5">
>       <joint name="j1" type="hinge" axis="0 1 0" damping="0.05"/>
>       <geom name="g1" type="capsule" fromto="0 0 0 0 0 -0.5" size="0.03" mass="1.0" rgba="0.2 0.5 0.9 1"/>
>       <body name="link2" pos="0 0 -0.5">
>         <joint name="j2" type="hinge" axis="0 1 0" damping="0.05"/>
>         <geom name="g2" type="capsule" fromto="0 0 0 0 0 -0.5" size="0.025" mass="0.8" rgba="0.9 0.35 0.2 1"/>
>       </body>
>     </body>
>   </worldbody>
>   <actuator>
>     <motor name="m1" joint="j1" gear="1" ctrlrange="-30 30"/>
>     <motor name="m2" joint="j2" gear="1" ctrlrange="-30 30"/>
>   </actuator>
> </mujoco>
> ```
> ```bash
> python -m mujoco.viewer --mjcf=double_pendulum.xml
> ```
> *Expected:* Hanging capsules at `z = 1.5 m`; `Ctrl`+right-drag swings chaotically and decays.

---

### Day 2 (~45 min) — Stepping & PD Control

- [ ] Watch [Warehouse Robot in MuJoCo](https://www.youtube.com/watch?v=KdyoJIRqdTw) (`<= 25 min`) and [Sim-to-Real Deployment](https://www.youtube.com/watch?v=bPtiN8MS-LE) (`<= 20 min`, `mj_step` + `ctrl`).
- [ ] Focus on `qpos` (positions), `qvel` (velocities), `qfrc_bias` (gravity torque), gravity droop without feedforward, and timestep stability.
- [ ] Done when **Ex 2** holds horizontal with `< 2°` error.

> **Why it matters:** Nearly every real robot arm runs a `PD` loop plus gravity compensation under the hood. Seeing gravity droop disappear when you add `qfrc_bias` makes control theory click forever.

**Try it:**

- [ ] **Ex 2 (Control Loop in Python):** Step MuJoCo in Python (`mujoco.mj_step`), read `data.qpos`/`data.qvel` (joint positions & velocities), and apply a `PD` torque controller `ctrl = kp*(target-q) - kd*dq` (spring pull minus damping) to hold a 2-link arm straight out horizontally against gravity!

> [!check]- Solution — Ex 2
> ```python
> import numpy as np
> import mujoco
>
> model = mujoco.MjModel.from_xml_path("double_pendulum.xml")
> data = mujoco.MjData(model)
> target_q = np.array([np.pi / 2, 0.0])
> kp, kd = np.array([120.0, 80.0]), np.array([18.0, 12.0])
>
> for step in range(2000):
>     pd = kp * (target_q - data.qpos[:2]) - kd * data.qvel[:2]
>     data.ctrl[:2] = np.clip(pd + data.qfrc_bias[:2], -30.0, 30.0)
>     mujoco.mj_step(model, data)
>     if step % 500 == 0:
>         err = np.rad2deg(target_q - data.qpos[:2])
>         print(f"t={data.time:.2f}s q={np.round(np.rad2deg(data.qpos[:2]), 2)} err={np.round(err, 2)}")
> print("Final q_deg:", np.round(np.rad2deg(data.qpos[:2]), 3))
> ```
> *Expected:* Settles at `[90.0, 0.0]` (`err ≈ 0°`). Remove `+ data.qfrc_bias[:2]` to see ~4–8° gravity droop.

---

### Day 3 (~45 min) — Contacts & Sim-to-Real

- [ ] Watch [Matching MuJoCo to Real Hardware](https://www.youtube.com/watch?v=gBeU6EHJLJk) (`<= 25 min`), [RL with MuJoCo Playlist](https://www.youtube.com/playlist?list=PLYExBrZNJeQg) (ep. 1–2, `<= 20 min`), skim [CoppeliaSim Playlist](https://www.youtube.com/playlist?list=PLc7bpbeTIk74RR8V1yCYnF5MT9KH2D98b), and bookmark [MuJoCo Docs](https://github.com/google-deepmind/mujoco).
- [ ] Focus on `solref="timeconst dampratio"` (contact softness/bounciness) and `friction="slide torsion roll"`.
- [ ] Done when **Ex 3** completes and you note the stiff `solref` vs timestep trade-off.

> **Why it matters:** Bad contact parameters cause jitter, objects sinking into tables, or robots slipping on air — tuning `solref` and `friction` is what keeps sim-to-real honest.

**Try it:**

- [ ] **Ex 3 (Contact Physics):** Drop a bouncy ball onto a floor plane; tweak `solref` (contact softness/damping) / `friction` attributes and see how contact softness changes bounce height and sliding.

> [!check]- Solution — Ex 3
> ```python
> import mujoco
>
> XML_TEMPLATE = """
> <mujoco model="bouncy_ball">
>   <option timestep="0.001" gravity="0 0 -9.81"/>
>   <worldbody>
>     <geom name="floor" type="plane" size="5 5 0.1" solref="{solref}" friction="{friction}"/>
>     <body name="ball" pos="0 0 1.0">
>       <freejoint/>
>       <geom type="sphere" size="0.1" mass="0.5" solref="{solref}" friction="{friction}"/>
>     </body>
>   </worldbody>
> </mujoco>
> """
> configs = [
>     ("soft_bouncy",  "0.04 0.10", "0.8 0.005 0.0001"),
>     ("stiff_damped", "0.005 1.0", "0.8 0.005 0.0001"),
>     ("icy_sliding",  "0.02 0.25", "0.02 0.001 0.0001"),
> ]
> for name, solref, friction in configs:
>     m = mujoco.MjModel.from_xml_string(XML_TEMPLATE.format(solref=solref, friction=friction))
>     d = mujoco.MjData(m)
>     d.qvel[0] = 1.5
>     max_rebound, bounced = 0.0, False
>     for _ in range(3000):
>         mujoco.mj_step(m, d)
>         if d.qpos[2] < 0.11:
>             bounced = True
>         elif bounced:
>             max_rebound = max(max_rebound, d.qpos[2])
>     print(f"{name:14s} | peak_z={max_rebound:.3f} m | final_x={d.qpos[0]:.3f} m | vx={d.qvel[0]:.3f} m/s")
> ```
> *Expected:* `soft_bouncy` rebounds ~0.65–0.85 m; `stiff_damped` sticks (~0.10 m); `icy_sliding` slides farthest.

---

### Day 4–7 (~15–30 min/day, Optional Stretch) — Tweak & Review

- [ ] **Day 4–5:** Remove `+ data.qfrc_bias[:2]` in **Ex 2** and measure the exact steady-state droop in degrees.
- [ ] **Day 6–7:** Add a 3rd link to `double_pendulum.xml` or test a smaller `timestep` (`0.0005`) on `stiff_damped`.

> **Why it matters:** Hands-on experiments with droop and timestep stability turn MJCF from scary XML into a tool you can debug in seconds.

## 4. Key Terms Used

| Term / Symbol | Plain-English meaning |
|---|---|
| `MuJoCo` | **Multi-Joint dynamics with Contact** — fast physics simulator built for robots and contacts |
| `MJCF` | MuJoCo's **XML** file format describing bodies, joints, shapes, gravity, and motors |
| `dm_control`, `mujoco_mpc`, `mujoco_playground`, `aloha_sim` | DeepMind / open-source robotics toolkits built on top of MuJoCo |
| `ROI` | Return on Investment — huge payoff for the time spent learning it |
| `<body>` | Rigid part of a robot (like upper arm or wheel) carrying a coordinate frame, mass, and inertia |
| `<geom>` | Solid shape attached to a body (capsule, box, sphere, floor plane) used for collisions and drawing |
| `<site>` | Invisible marker point attached to a body (handy for pivots, grippers, or targets) |
| `hinge` / `slide` / `free` (`freejoint`) | Joint types: spinning door (`hinge`), linear rail (`slide`), or floating freely in 3D (`free`) |
| `actuator` / `gear` / `ctrlrange` | Motor entry applying force/torque, scaling multiplier (`gear`), and min/max command limit (`ctrlrange`) |
| `timestep` / `integrator="RK4"` | Time gap per physics update (e.g., `0.002 s`) and the math stepper (`RK4` = 4th-order Runge-Kutta, extra accurate) |
| `mj_step` | Function that advances the physics simulation by one `timestep` |
| `qpos` / `qvel` / `ctrl` | Arrays for joint **positions**, joint **velocities**, and **motor commands** |
| `PD control` (`kp`, `kd`) | **Proportional-Derivative** spring-damper controller: `kp` pulls toward target, `kd` slows overshoot |
| `qfrc_bias` | Forces already acting on joints (gravity + spin effects) — adding it cancels gravity droop |
| `Feedforward` | Pre-computing and adding gravity torque *before* waiting for position error to build up |
| `solref="timeconst dampratio"` | MuJoCo contact softness tuning: `timeconst` = stiffness/bounce speed, `dampratio` = bounce damping (`1.0` = no bounce) |
| `friction="slide torsion roll"` | Surface grip values for sliding, twisting in place, and rolling |
| `Sim-to-real` | Making a controller tuned in simulation behave like real physical hardware |
| `RL` | **Reinforcement Learning** — training controllers through trial and error |
| `CPU` | Regular laptop processor — plenty fast for single-robot MuJoCo! |

## 5. Next Module

← [[Vision Foundation Models & Depth]]  |  **Next:** [[MuJoCo Menagerie (Unitree G1)]] — Drop straight into curated real-world robots including the Unitree G1 humanoid.
