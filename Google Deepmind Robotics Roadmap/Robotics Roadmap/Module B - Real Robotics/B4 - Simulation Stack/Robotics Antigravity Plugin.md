# Robotics Antigravity Plugin (`robotics-antigravity-plugin`)

Straight from your X post (#20)! Google DeepMind released agentic skills that let your coding agent **build MuJoCo scenes, write controllers, test in sim with NO hardware, and transfer to real arms like SO-101** once you get one!

### Agentic Closed-Loop Engineering

Traditional loop: write MJCF → run → crash → tweak gain → run (slow).
Agentic robotics loop: describe the task → agent drafts scene + controller → **runs physics checks & evaluates metrics in MuJoCo** → iterates until passing → hands you a verified simulation ready for hardware! *(Always keep a physical kill-switch when ever moving to real motors!)*

**Read / clone:** [Robotics Antigravity Plugin (`google-deepmind/robotics-antigravity-plugin`)](https://github.com/google-deepmind/robotics-antigravity-plugin)

### Daily milestones

- [ ] **Day 1 (~30 min) — Simulator State Agents Must Inspect:** Skim [Trossen AI — MuJoCo Tutorial](https://www.youtube.com/watch?v=CfE8tC7p3vs) (MJCF body/joint errors) and [Deep-Dive Into Isaac Lab Workflows](https://www.youtube.com/watch?v=_UHxP0FbOws) (evaluation loops & logging), then clone [Robotics Antigravity Plugin (`google-deepmind/robotics-antigravity-plugin`)](https://github.com/google-deepmind/robotics-antigravity-plugin).
	- **Learn specifically:** What signals verify a simulated controller actually worked (contact forces, final object pose, collision penetrations, joint limit margins) instead of trusting visual screenshots alone.
	- **Done when:** You finish **Ex 1** and can distinguish sim-only MuJoCo skills from hardware-facing arm skills.
- [ ] **Day 2 (~40 min) — Closed-Loop Tabletop Scene & Verification:** Browse the walkthroughs on [Physical AI Hub](https://physicalaihub.in/learn.html) (pick one manipulation or sim-workflow guide) and inspect generated MJCF line by line.
	- **Learn specifically:** How to write automated `assert`-based physics checks (lift height, goal xy error, settle time) so an agent iterates against objective metrics.
	- **Done when:** You finish **Ex 2** and verify the cube lands within `< 2 cm` of the goal marker.

### Try it

- [ ] **Ex 1 (Read Plugin Structure):** Browse the repo README and plugin categories (MuJoCo sim-only vs Robotics Planning & Control for SO-101 / Franka).

> [!check]- Solution — Ex 1
> ```bash
> git clone --depth 1 https://github.com/google-deepmind/robotics-antigravity-plugin.git
> cd robotics-antigravity-plugin
> find . -maxdepth 3 -not -path '*/.*' | sort
> ```
> **What to look for & summarize in your notes:**
> 1. **Sim-only MuJoCo category:** Skills for generating MJCF scenes, inspecting contacts/inertia, running headless physics rollouts, and verifying controllers with zero hardware risk.
> 2. **Planning & Control category (SO-101 / Franka):** Skills covering IK/trajectory planning, gripper sequencing, calibration, and safety checks before deploying commands to physical servos.
> 3. **Key design pattern:** Every skill pairs generation with *executable verification* (unit/physics checks in sim) so bad joint limits, unstable gains, or collisions are caught automatically before real hardware ever powers on.

- [ ] **Ex 2 (Sim-Only Workflow):** Try a simulation-only task (e.g., build a pick-and-place tabletop MuJoCo scene and test a waypoint controller) and inspect the generated MJCF & controller code to understand *why* it works — never treat agent output as a black box!

> [!check]- Solution — Ex 2
> Complete tabletop pick-and-place scene + verified waypoint controller (`tabletop_pnp.py`):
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
>
>     <body name="cube" pos="-0.2 0.0 0.53">
>       <freejoint name="cube_free"/>
>       <geom name="cube_geom" type="box" size="0.03 0.03 0.03" mass="0.1" friction="1.2 0.01 0.001" rgba="0.9 0.25 0.2 1"/>
>     </body>
>
>     <!-- Cartesian gantry gripper (slide x/y/z + symmetric finger slide) -->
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
>
> m = mujoco.MjModel.from_xml_string(XML)
> d = mujoco.MjData(m)
>
> # Waypoints: (duration_s, [gx, gy, gz, finger_close_l, finger_close_r])
> # Gripper home is (-0.2, 0.0, 0.80); cube center is (-0.2, 0.0, 0.53)
> waypoints = [
>     (0.6, [0.00, 0.0, -0.23, 0.000, 0.000]),  # descend over cube
>     (0.5, [0.00, 0.0, -0.23, 0.022, 0.022]),  # close gripper
>     (0.7, [0.00, 0.0,  0.00, 0.022, 0.022]),  # lift
>     (1.0, [0.45, 0.0,  0.00, 0.022, 0.022]),  # carry to goal x=+0.25
>     (0.6, [0.45, 0.0, -0.22, 0.022, 0.022]),  # lower
>     (0.5, [0.45, 0.0, -0.22, 0.000, 0.000]),  # release
>     (0.6, [0.45, 0.0,  0.00, 0.000, 0.000]),  # retreat
> ]
>
> max_cube_z = 0.0
> for dur, ctrl in waypoints:
>     d.ctrl[:] = ctrl
>     for _ in range(int(dur / m.opt.timestep)):
>         mujoco.mj_step(m, d)
>         max_cube_z = max(max_cube_z, d.qpos[2])
>
> cube_xy = d.qpos[:2]
> goal_xy = np.array([0.25, 0.0])
> err = np.linalg.norm(cube_xy - goal_xy)
> print(f"max_cube_z={max_cube_z:.3f} m | final_cube_xy={np.round(cube_xy, 3)} | goal_err={err:.4f} m")
> assert max_cube_z > 0.65, "Cube was not lifted!"
> assert err < 0.02, f"Cube missed goal by {err:.3f} m!"
> print("PASS: Pick-and-place verified in MuJoCo.")
> ```
> **Expected output:** `max_cube_z ≈ 0.76 m`, `final_cube_xy ≈ [0.25, 0.0]`, `goal_err < 0.02 m`, printing `PASS: Pick-and-place verified in MuJoCo.` (Why it works: `friction=1.5` on the fingers prevents slip, `kp/kv` keeps gantry motion critically damped, and automated `assert` checks replace eyeballing!)

---

← [[Isaac Lab (GPU RL)]]  |  **Next:** [[Deep RL Foundations (CS 285)]] — Learn the reinforcement learning math that teaches simulated robots to move.
