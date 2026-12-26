# MuJoCo Core & MJCF (`google-deepmind/mujoco`)

**MuJoCo** is Google DeepMind's fast, exact physics engine — used for humanoids, dexterous hands, `dm_control`, `mujoco_mpc`, `mujoco_playground`, and `aloha_sim`. Learning MJCF XML fluency is one of the highest-ROI skills in robotics today.

### Every Robot in MJCF = Tree of Bodies + Joints + Actuators

```xml
<body name="upper_arm" pos="0 0 0.5">
  <joint name="shoulder" type="hinge" axis="0 1 0" range="-90 90"/>
  <geom type="capsule" size="0.03 0.2" mass="1.0"/>
</body>
```
- **Body:** a coordinate frame carrying mass/inertia.
- **Joint:** how that frame moves relative to its parent (`hinge`, `slide`, `free` for floating humanoid torso!).
- **Actuator:** motor applying force/torque/PD control to that joint.

**Read / clone:** [MuJoCo (`google-deepmind/mujoco`)](https://github.com/google-deepmind/mujoco) · [Comprehensive Intro to MuJoCo (from your canvas!)](https://github.com/HaoxiangYou/MujocoTutorials)

### Daily milestones

- [ ] **Day 1 (~40 min) — MJCF Basics & First Model:** Watch [Trossen AI — MuJoCo Tutorial](https://www.youtube.com/watch?v=CfE8tC7p3vs) (first ~20 min covering MJCF XML structure, bodies, joints, and viewer) and browse the XML examples in [Comprehensive Intro to MuJoCo (from your canvas!)](https://github.com/HaoxiangYou/MujocoTutorials).
	- **Learn specifically:** How parent-child `<body>` nesting defines frames, the difference between `hinge`/`slide`/`free` joints, and how `<compiler angle="degree"/>` affects joint ranges.
	- **Done when:** You finish **Ex 1** and can drag your double pendulum smoothly in `python -m mujoco.viewer`.
- [ ] **Day 2 (~45 min) — Python Stepping & PD Control:** Watch [Build a Warehouse Robot on Your Laptop with MuJoCo](https://www.youtube.com/watch?v=KdyoJIRqdTw) and Kevin Wood's [Simulation to Real-World Deployment (MuJoCo + Gymnasium)](https://www.youtube.com/watch?v=bPtiN8MS-LE) (focus on the Python `mj_step` loop and actuator `ctrl` interface).
	- **Learn specifically:** Reading `data.qpos` / `data.qvel` / `data.qfrc_bias`, why PD alone has gravity droop without feedforward compensation, and timestep stability.
	- **Done when:** Your **Ex 2** script holds the 2-link arm horizontal with `< 2°` steady-state error.
- [ ] **Day 3 (~45 min) — Contact Physics & Sim-to-Real Tuning:** Watch Kevin Wood's [Matching MuJoCo Simulation to Real Hardware](https://www.youtube.com/watch?v=gBeU6EHJLJk) plus the first 2 videos of the [RL with MuJoCo YouTube Playlist](https://www.youtube.com/playlist?list=PLYExBrZNJeQg) (skim the [CoppeliaSim Tutorial Playlist](https://www.youtube.com/playlist?list=PLc7bpbeTIk74RR8V1yCYnF5MT9KH2D98b) for engine comparison) alongside [MuJoCo (`google-deepmind/mujoco`)](https://github.com/google-deepmind/mujoco) contact docs.
	- **Learn specifically:** How `solref="timeconst dampratio"` governs bounce softness and damping, and what the 3 numbers in `friction="slide torsion roll"` control physically.
	- **Done when:** You complete **Ex 3** and can explain why stiff `solref` values require smaller timesteps.

### Try it (Linux LOQ, Fast on CPU)

- [ ] **Ex 1 (Build From Scratch):** Write a `double_pendulum.xml` by hand and drop it into `python -m mujoco.viewer` — poke it with `Ctrl + Right-Click` drag!

> [!check]- Solution — Ex 1
> Save this as `double_pendulum.xml`:
> ```xml
> <mujoco model="double_pendulum">
>   <compiler angle="degree" coordinate="local"/>
>   <option timestep="0.002" gravity="0 0 -9.81" integrator="RK4"/>
>
>   <worldbody>
>     <light pos="0 -2 3" dir="0 1 -1"/>
>     <geom name="floor" type="plane" size="2 2 0.1" rgba="0.85 0.85 0.88 1"/>
>     <site name="pivot" pos="0 0 1.5" size="0.04" rgba="0.2 0.2 0.2 1"/>
>
>     <body name="link1" pos="0 0 1.5">
>       <joint name="j1" type="hinge" axis="0 1 0" damping="0.05"/>
>       <geom name="g1" type="capsule" fromto="0 0 0 0 0 -0.5" size="0.03" mass="1.0" rgba="0.2 0.5 0.9 1"/>
>       <body name="link2" pos="0 0 -0.5">
>         <joint name="j2" type="hinge" axis="0 1 0" damping="0.05"/>
>         <geom name="g2" type="capsule" fromto="0 0 0 0 0 -0.5" size="0.025" mass="0.8" rgba="0.9 0.35 0.2 1"/>
>       </body>
>     </body>
>   </worldbody>
>
>   <actuator>
>     <motor name="m1" joint="j1" gear="1" ctrlrange="-30 30"/>
>     <motor name="m2" joint="j2" gear="1" ctrlrange="-30 30"/>
>   </actuator>
> </mujoco>
> ```
> Run in the interactive viewer (hold `Ctrl` + right-click-drag on `link2` to apply a perturbation):
> ```bash
> python -m mujoco.viewer --mjcf=double_pendulum.xml
> ```
> **Expected result:** Two capsules hang from `z = 1.5 m`; dragging and releasing `link2` produces chaotic swinging that slowly decays due to `damping="0.05"`.

- [ ] **Ex 2 (Control Loop in Python):** Step MuJoCo in Python (`mujoco.mj_step`), read `data.qpos`/`data.qvel`, and apply a PD torque controller `ctrl = kp*(target-q) - kd*dq` to hold a 2-link arm straight out horizontally against gravity!

> [!check]- Solution — Ex 2
> Reusing `double_pendulum.xml` (where `q = [0, 0]` points straight down along `-Z`, so `q = [pi/2, 0]` holds both links horizontal along `+X`):
> ```python
> import numpy as np
> import mujoco
>
> model = mujoco.MjModel.from_xml_path("double_pendulum.xml")
> data = mujoco.MjData(model)
>
> target_q = np.array([np.pi / 2, 0.0])  # horizontal outstretched arm
> kp = np.array([120.0, 80.0])
> kd = np.array([18.0, 12.0])
>
> for step in range(2000):  # 4.0 seconds at dt=0.002s
>     q = data.qpos[:2]
>     dq = data.qvel[:2]
>     # Pure PD + optional gravity comp (data.qfrc_bias[:2])
>     pd_torque = kp * (target_q - q) - kd * dq
>     data.ctrl[:2] = np.clip(pd_torque + data.qfrc_bias[:2], -30.0, 30.0)
>     mujoco.mj_step(model, data)
>     if step % 500 == 0:
>         err_deg = np.rad2deg(target_q - data.qpos[:2])
>         print(f"t={data.time:.2f}s  q_deg={np.round(np.rad2deg(data.qpos[:2]), 2)}  err_deg={np.round(err_deg, 2)}")
>
> print("Final q_deg:", np.round(np.rad2deg(data.qpos[:2]), 3))
> ```
> **Expected output:** By `t=3.00s`, `q_deg` settles at `[90.0, 0.0]` with `err_deg ≈ [0.0, 0.0]`. Try removing `+ data.qfrc_bias[:2]` and you'll immediately see classic PD steady-state gravity droop (~4–8°)!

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
>
> configs = [
>     ("soft_bouncy",   "0.04 0.10", "0.8 0.005 0.0001"),
>     ("stiff_damped",  "0.005 1.0", "0.8 0.005 0.0001"),
>     ("icy_sliding",   "0.02 0.25", "0.02 0.001 0.0001"),
> ]
>
> for name, solref, friction in configs:
>     m = mujoco.MjModel.from_xml_string(XML_TEMPLATE.format(solref=solref, friction=friction))
>     d = mujoco.MjData(m)
>     d.qvel[0] = 1.5  # initial horizontal vx to test sliding friction
>     max_rebound = 0.0
>     bounced = False
>     for _ in range(3000):  # 3.0 s
>         mujoco.mj_step(m, d)
>         if d.qpos[2] < 0.11:
>             bounced = True
>         elif bounced:
>             max_rebound = max(max_rebound, d.qpos[2])
>     print(f"{name:14s} | peak_rebound_z={max_rebound:.3f} m | final_x={d.qpos[0]:.3f} m | final_vx={d.qvel[0]:.3f} m/s")
> ```
> **Expected output:**
> - `soft_bouncy` (`dampratio=0.10`): high rebound (~0.65–0.85 m) because contact damping is low.
> - `stiff_damped` (`dampratio=1.0`): almost zero rebound (~0.10 m, critically damped stick).
> - `icy_sliding` (`friction=0.02`): ball keeps traveling horizontally with minimal slowdown (`final_x` much larger than the `0.8` friction runs).

---

← [[Vision Foundation Models & Depth]]  |  **Next:** [[MuJoCo Menagerie (Unitree G1)]] — Drop straight into curated real-world robots including the Unitree G1 humanoid.
