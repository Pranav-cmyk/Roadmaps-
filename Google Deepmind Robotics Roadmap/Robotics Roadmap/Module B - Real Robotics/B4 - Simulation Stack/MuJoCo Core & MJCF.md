# MuJoCo Core & MJCF (`google-deepmind/mujoco`)

DeepMind's fast, exact physics engine powering `dm_control`, `mujoco_mpc`, `mujoco_playground`, and `aloha_sim`. MJCF XML fluency is high-ROI across all of robotics.

### MJCF = Tree of Bodies + Joints + Actuators

```xml
<body name="upper_arm" pos="0 0 0.5">
  <joint name="shoulder" type="hinge" axis="0 1 0" range="-90 90"/>
  <geom type="capsule" size="0.03 0.2" mass="1.0"/>
</body>
```
- **Body:** coordinate frame with mass/inertia. **Joint:** motion relative to parent (`hinge`, `slide`, `free`). **Actuator:** applies force/torque/PD control.

**Read / clone:** [MuJoCo (`google-deepmind/mujoco`)](https://github.com/google-deepmind/mujoco) · [Comprehensive Intro to MuJoCo (from your canvas!)](https://github.com/HaoxiangYou/MujocoTutorials)

### Daily milestones

- [ ] **Day 1 (~40 min) — MJCF Basics:** [Trossen AI MuJoCo Tutorial](https://www.youtube.com/watch?v=CfE8tC7p3vs) (first ~20 min), [MujocoTutorials](https://github.com/HaoxiangYou/MujocoTutorials) (XML examples). *Focus:* `<body>` nesting, `hinge`/`slide`/`free`, `<compiler angle="degree"/>`. *Done:* **Ex 1** double pendulum drags smoothly in `mujoco.viewer`.
- [ ] **Day 2 (~45 min) — Stepping & PD Control:** [Warehouse Robot in MuJoCo](https://www.youtube.com/watch?v=KdyoJIRqdTw), [Sim-to-Real Deployment](https://www.youtube.com/watch?v=bPtiN8MS-LE) (`mj_step` + `ctrl`). *Focus:* `qpos`/`qvel`/`qfrc_bias`, gravity droop without feedforward, timestep stability. *Done:* **Ex 2** holds horizontal with `< 2°` error.
- [ ] **Day 3 (~45 min) — Contacts & Sim-to-Real:** [Matching MuJoCo to Real Hardware](https://www.youtube.com/watch?v=gBeU6EHJLJk), [RL with MuJoCo Playlist](https://www.youtube.com/playlist?list=PLYExBrZNJeQg) (ep. 1–2), skim [CoppeliaSim Playlist](https://www.youtube.com/playlist?list=PLc7bpbeTIk74RR8V1yCYnF5MT9KH2D98b), [MuJoCo Docs](https://github.com/google-deepmind/mujoco). *Focus:* `solref="timeconst dampratio"` and `friction="slide torsion roll"`. *Done:* **Ex 3** complete + stiff `solref` timestep trade-off noted.

### Try it (Linux LOQ, Fast on CPU)

- [ ] **Ex 1 (Build From Scratch):** Write a `double_pendulum.xml` by hand and drop it into `python -m mujoco.viewer` — poke it with `Ctrl + Right-Click` drag!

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

- [ ] **Ex 2 (Control Loop in Python):** Step MuJoCo in Python (`mujoco.mj_step`), read `data.qpos`/`data.qvel`, and apply a PD torque controller `ctrl = kp*(target-q) - kd*dq` to hold a 2-link arm straight out horizontally against gravity!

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

- [ ] **Ex 3 (Contact Physics):** Drop a bouncy ball onto a floor plane; tweak `solref` / `friction` attributes and see how contact softness changes bounce height and sliding.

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

← [[Vision Foundation Models & Depth]]  |  **Next:** [[MuJoCo Menagerie (Unitree G1)]] — Drop straight into curated real-world robots including the Unitree G1 humanoid.
