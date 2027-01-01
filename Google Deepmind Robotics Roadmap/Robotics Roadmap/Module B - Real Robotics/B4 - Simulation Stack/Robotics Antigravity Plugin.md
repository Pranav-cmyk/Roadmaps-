# Robotics Antigravity Plugin (`robotics-antigravity-plugin`)

*1-Week Module · Module B4 (Simulation Stack) · Goal: Use closed-loop agentic workflows with physics assertions to verify MuJoCo scenes before touching hardware*

## 1. Introduction

DeepMind's agentic skills let an AI assistant **build MuJoCo scenes, write controllers, verify them in simulation with zero hardware, and transfer to real arms like SO-101** — checking physics automatically at every step.

In our **Sim → Humanoid** workflow, this is **agentic closed-loop engineering**: Task description → agent drafts `MJCF` + controller → **runs physics assertions in MuJoCo** → iterates until passing → ready for hardware *(always keep a physical kill-switch!)*.

**Read / clone:** [Robotics Antigravity Plugin (`google-deepmind/robotics-antigravity-plugin`)](https://github.com/google-deepmind/robotics-antigravity-plugin)

## 2. Quickstart — Jump Straight to What We're Building

Clone the plugin repo and inspect its sim-only vs hardware skill tree in two commands:

```bash
git clone --depth 1 https://github.com/google-deepmind/robotics-antigravity-plugin.git
cd robotics-antigravity-plugin && find . -maxdepth 3 -not -path '*/.*' | sort
```

**Expected output:** Clean folder listing separating sim-only MuJoCo verification skills from `SO-101` / `Franka` planning & control skills.

## 3. Daily Milestones (1-Week Module)

### Day 1 (~30 min) — State Inspection

- [ ] Watch [Trossen AI MuJoCo Tutorial](https://www.youtube.com/watch?v=CfE8tC7p3vs) (`MJCF` errors, `<= 15 min`) and [Isaac Lab Workflows](https://www.youtube.com/watch?v=_UHxP0FbOws) (eval loops, `<= 15 min`), then clone [robotics-antigravity-plugin](https://github.com/google-deepmind/robotics-antigravity-plugin).
- [ ] Focus on objective signals the agent reads: contacts, poses, penetrations (shapes clipping), and joint margins (room before limits).
- [ ] Done when **Ex 1** maps sim-only skills vs real-hardware skills.

> **Why it matters:** AI agents can hallucinate gains or geometry — pairing them with objective simulator checks catches dangerous mistakes before a real motor ever powers on.

**Try it:**

- [ ] **Ex 1 (Read Plugin Structure):** Browse the repo README and plugin categories (MuJoCo sim-only vs Robotics Planning & Control for `SO-101` / `Franka`).

> [!check]- Solution — Ex 1
> ```bash
> git clone --depth 1 https://github.com/google-deepmind/robotics-antigravity-plugin.git
> cd robotics-antigravity-plugin && find . -maxdepth 3 -not -path '*/.*' | sort
> ```
> 1. **Sim-only MuJoCo:** MJCF generation, contact/inertia inspection, headless rollouts, zero-risk verification.
> 2. **Planning & Control (SO-101 / Franka):** IK/trajectories, gripper sequencing, calibration, servo safety checks.
> 3. **Pattern:** Generation paired with *executable physics checks* catches bad limits, gains, and collisions pre-hardware.

---

### Day 2 (~40 min) — Verified Tabletop Scene

- [ ] Read 1 simulation/manipulation guide on [Physical AI Hub](https://physicalaihub.in/learn.html) and inspect your `MJCF` line by line.
- [ ] Focus on `assert`-based physics checks (lift height, goal xy error).
- [ ] Done when **Ex 2** drops the cube `< 2 cm` from the goal and prints `PASS`.

> **Why it matters:** A single `assert` turns "looks okay" into an automated pass/fail test — the exact foundation behind reliable agent-assisted robotics engineering.

**Try it:**

- [ ] **Ex 2 (Sim-Only Workflow):** Try a simulation-only task (e.g., build a pick-and-place tabletop MuJoCo scene and test a **waypoint controller**, moving through step-by-step target spots) and inspect the generated `MJCF` & controller code to understand *why* it works — never treat agent output as a black box!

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

### Day 3–7 (~15–20 min/day, Optional Stretch) — Add One More Safety Assertion

- [ ] **Day 3–5:** Add a joint-margin assertion in **Ex 2** checking that no gantry slide joint hits its `range` limit.
- [ ] **Day 6–7:** Lower finger `friction` from `1.5` to `0.2` and watch your `assert` catch the slip automatically.

> **Why it matters:** Writing failure-catching assertions lets you safely scale up to real `SO-101` hardware and complex humanoid tasks without crossing your fingers.

## 4. Key Terms Used

| Term / Symbol | Plain-English meaning |
|---|---|
| `Agentic workflow` | An AI assistant plans, writes code, runs tests, sees errors, and fixes them in a loop |
| `Closed-loop engineering` | Never guessing — every generated change is checked against real physics output |
| `Plugin skill` | Reusable instruction playbook telling the AI agent how to use robotics tools safely |
| `MCP` | **Model Context Protocol** *(common agent-tool bridge)* — standard way an AI agent calls external simulators/tools |
| `MJCF` / `MuJoCo` | Plain-text XML robot/scene format (`MJCF`) and DeepMind's fast physics simulator (`MuJoCo`) |
| `Headless rollout` | Running a simulated task in code with **no 3D viewer window** to test fast |
| `assert` (physics check) | Code line that crashes with a clear message if a rule fails (e.g., cube wasn't lifted high enough) |
| `Penetration` | Simulation bug where two solid shapes pass inside each other |
| `Joint margin` | How close a joint is to slamming into its physical min/max limit |
| `IK` | **Inverse Kinematics** — math converting a target hand `(x, y, z)` position into joint angles |
| `Waypoint` | Target position/gripper state along a step-by-step path (hover → lower → close → lift → place) |
| `Gantry` | Simple XYZ sliding rail robot (like a 3D printer head) used for quick pick-and-place tests |
| `kp` / `kv` | Position-servo gains: `kp` pulls toward target, `kv` damps wobbling (*critically damped* = settles fast with no bounce) |
| `PnP` | **Pick-and-place** — grabbing an object, lifting it, moving it, and setting it down at a goal |
| `SO-101` / `Franka` | Popular low-cost (`SO-101`) and research-grade (`Franka`) robot arms |
| `Kill-switch` | Physical emergency stop button/power cut you always keep within reach on real hardware |

## 5. Next Module

← [[Isaac Lab (GPU RL)]]  |  **Next:** [[Deep RL Foundations (CS 285)]] — Learn the reinforcement learning math that teaches simulated robots to move.
