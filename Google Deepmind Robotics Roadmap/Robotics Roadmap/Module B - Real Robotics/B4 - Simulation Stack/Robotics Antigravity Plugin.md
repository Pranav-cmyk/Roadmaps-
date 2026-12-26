# Robotics Antigravity Plugin (`robotics-antigravity-plugin`)

DeepMind's agentic skills to **build MuJoCo scenes, write controllers, verify in sim with zero hardware, and transfer to arms like SO-101**.

### Agentic Closed-Loop Engineering

Task description → agent drafts MJCF + controller → **runs physics assertions in MuJoCo** → iterates until passing → ready for hardware *(always keep a physical kill-switch!)*.

**Read / clone:** [Robotics Antigravity Plugin (`google-deepmind/robotics-antigravity-plugin`)](https://github.com/google-deepmind/robotics-antigravity-plugin)

### Daily milestones

- [ ] **Day 1 (~30 min) — State Inspection:** [Trossen AI MuJoCo Tutorial](https://www.youtube.com/watch?v=CfE8tC7p3vs) (MJCF errors), [Isaac Lab Workflows](https://www.youtube.com/watch?v=_UHxP0FbOws) (eval loops), clone [robotics-antigravity-plugin](https://github.com/google-deepmind/robotics-antigravity-plugin). *Focus:* objective signals (contacts, poses, penetrations, joint margins). *Done:* **Ex 1** maps sim-only vs hardware skills.
- [ ] **Day 2 (~40 min) — Verified Tabletop Scene:** [Physical AI Hub](https://physicalaihub.in/learn.html) (1 sim/manipulation guide) + inspect MJCF line by line. *Focus:* `assert`-based physics checks (lift height, goal xy error). *Done:* **Ex 2** cube lands `< 2 cm` from goal.

### Try it

- [ ] **Ex 1 (Read Plugin Structure):** Browse the repo README and plugin categories (MuJoCo sim-only vs Robotics Planning & Control for SO-101 / Franka).

> [!check]- Solution — Ex 1
> ```bash
> git clone --depth 1 https://github.com/google-deepmind/robotics-antigravity-plugin.git
> cd robotics-antigravity-plugin && find . -maxdepth 3 -not -path '*/.*' | sort
> ```
> 1. **Sim-only MuJoCo:** MJCF generation, contact/inertia inspection, headless rollouts, zero-risk verification.
> 2. **Planning & Control (SO-101 / Franka):** IK/trajectories, gripper sequencing, calibration, servo safety checks.
> 3. **Pattern:** Generation paired with *executable physics checks* catches bad limits, gains, and collisions pre-hardware.

- [ ] **Ex 2 (Sim-Only Workflow):** Try a simulation-only task (e.g., build a pick-and-place tabletop MuJoCo scene and test a waypoint controller) and inspect the generated MJCF & controller code to understand *why* it works — never treat agent output as a black box!

> [!check]- Solution — Ex 2
> ```python
> import numpy as np
> import mujoco
>
> XML = """
> <mujoco model="tabletop_pnp">
>   <option timestep="0.002" gravity="0 0 -9.81"/>
>   <worldbody>
>     <light pos="0 -1.5 2.5" dir="0 0.5 -1"/>
>     <geom name="floor" type="plane" size="2 2 0.1" rgba="0.9 0.9 0.92 1"/>
>     <geom name="table" type="box" pos="0 0 0.25" size="0.6 0.4 0.25" rgba="0.72 0.60 0.48 1"/>
>     <site name="goal" pos="0.25 0.0 0.502" size="0.04 0.04 0.002" type="box" rgba="0.1 0.8 0.2 0.6"/>
>     <body name="cube" pos="-0.2 0.0 0.53">
>       <freejoint name="cube_free"/>
>       <geom name="cube_geom" type="box" size="0.03 0.03 0.03" mass="0.1" friction="1.2 0.01 0.001" rgba="0.9 0.25 0.2 1"/>
>     </body>
>     <body name="gripper" pos="-0.2 0.0 0.80">
>       <joint name="gx" type="slide" axis="1 0 0" range="-0.5 0.5"/>
>       <joint name="gy" type="slide" axis="0 1 0" range="-0.3 0.3"/>
>       <joint name="gz" type="slide" axis="0 0 1" range="-0.3 0.3"/>
>       <geom name="palm" type="box" size="0.05 0.04 0.02" mass="0.3" rgba="0.25 0.25 0.3 1"/>
>       <body name="finger_l" pos="0 -0.045 -0.04">
>         <joint name="fl" type="slide" axis="0 1 0" range="0 0.03"/>
>         <geom type="box" size="0.025 0.008 0.035" mass="0.05" friction="1.5 0.01 0.001" rgba="0.15 0.45 0.85 1"/>
>       </body>
>       <body name="finger_r" pos="0 0.045 -0.04">
>         <joint name="fr" type="slide" axis="0 -1 0" range="0 0.03"/>
>         <geom type="box" size="0.025 0.008 0.035" mass="0.05" friction="1.5 0.01 0.001" rgba="0.15 0.45 0.85 1"/>
>       </body>
>     </body>
>   </worldbody>
>   <actuator>
>     <position name="ax" joint="gx" kp="150" kv="25"/>
>     <position name="ay" joint="gy" kp="150" kv="25"/>
>     <position name="az" joint="gz" kp="200" kv="30"/>
>     <position name="afl" joint="fl" kp="120" kv="15" ctrlrange="0 0.03"/>
>     <position name="afr" joint="fr" kp="120" kv="15" ctrlrange="0 0.03"/>
>   </actuator>
> </mujoco>
> """
> m = mujoco.MjModel.from_xml_string(XML)
> d = mujoco.MjData(m)
> waypoints = [
>     (0.6, [0.00, 0.0, -0.23, 0.000, 0.000]),
>     (0.5, [0.00, 0.0, -0.23, 0.022, 0.022]),
>     (0.7, [0.00, 0.0,  0.00, 0.022, 0.022]),
>     (1.0, [0.45, 0.0,  0.00, 0.022, 0.022]),
>     (0.6, [0.45, 0.0, -0.22, 0.022, 0.022]),
>     (0.5, [0.45, 0.0, -0.22, 0.000, 0.000]),
>     (0.6, [0.45, 0.0,  0.00, 0.000, 0.000]),
> ]
> max_cube_z = 0.0
> for dur, ctrl in waypoints:
>     d.ctrl[:] = ctrl
>     for _ in range(int(dur / m.opt.timestep)):
>         mujoco.mj_step(m, d)
>         max_cube_z = max(max_cube_z, d.qpos[2])
> err = np.linalg.norm(d.qpos[:2] - np.array([0.25, 0.0]))
> print(f"max_cube_z={max_cube_z:.3f} m | final_xy={np.round(d.qpos[:2], 3)} | goal_err={err:.4f} m")
> assert max_cube_z > 0.65, "Cube was not lifted!"
> assert err < 0.02, f"Cube missed goal by {err:.3f} m!"
> print("PASS: Pick-and-place verified in MuJoCo.")
> ```
> *Expected:* `max_cube_z ≈ 0.76 m`, `goal_err < 0.02 m`, `PASS` (`friction=1.5` prevents slip, `kp/kv` critically damps gantry).

---

← [[Isaac Lab (GPU RL)]]  |  **Next:** [[Deep RL Foundations (CS 285)]] — Learn the reinforcement learning math that teaches simulated robots to move.
