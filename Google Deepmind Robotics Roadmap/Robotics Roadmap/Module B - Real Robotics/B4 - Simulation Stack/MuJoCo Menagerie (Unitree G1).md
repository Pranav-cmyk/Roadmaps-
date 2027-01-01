# MuJoCo Menagerie — 73 Ready Robots (`mujoco_menagerie`)

*1-Week Module · Module B4 (Simulation Stack) · Goal: Load the Unitree G1 humanoid in MuJoCo, inspect its floating base, and run a squat test*

## 1. Introduction

**MuJoCo Menagerie** is DeepMind's library of ready-made, physics-tuned **MJCF** models of real robots — including **Unitree G1**, **Spot**, **ALOHA**, **Franka Panda**, and **SO-101** — so you don't have to build them from scratch.

This is the exact moment our **Sim → Humanoid** roadmap loads a real bipedal humanoid (`unitree_g1/g1.xml`):
- **Floating base (`freejoint`):** 6 `DOF` (`nq=7` with quaternion orientation, `nv=6`) — unactuated pelvis.
- **Legs:** 6 `DOF` each (hip yaw/roll/pitch, knee, ankle pitch/roll).
- **Waist + Arms:** balance + manipulation. Actuators carry real `ctrlrange` torque limits and gear ratios.

**Read / clone:** [MuJoCo Menagerie (`google-deepmind/mujoco_menagerie`)](https://github.com/google-deepmind/mujoco_menagerie)

## 2. Quickstart — Jump Straight to What We're Building

Clone the library and open a real 35 kg humanoid straight in MuJoCo's viewer in two commands:

```bash
git clone --depth 1 https://github.com/google-deepmind/mujoco_menagerie.git
python -m mujoco.viewer --mjcf=mujoco_menagerie/unitree_g1/scene.xml
```

**Expected output:** Unitree G1 loads upright in the interactive viewer with its unactuated `floating_base_joint` (`nq=7, nv=6`).

## 3. Daily Milestones (1-Week Module)

### Day 1 (~35 min) — Humanoid Anatomy

- [ ] Watch [Modern Robotics Ch. 2.2](https://www.youtube.com/watch?v=PCeP30q795g) (`<= 20 min`) and [Trossen AI MuJoCo Tutorial](https://www.youtube.com/watch?v=CfE8tC7p3vs) (scene loading, `<= 15 min`), and clone [mujoco_menagerie](https://github.com/google-deepmind/mujoco_menagerie).
- [ ] Focus on `freejoint` (`nq=7` position entries with quaternion, `nv=6` velocity DOFs) and real `ctrlrange` torque limits.
- [ ] Done when **Ex 1** prints G1's joints, total mass, and torque limits.

> **Why it matters:** Seeing `nq > nv` and real `Nm` motor limits in a real humanoid model instantly explains why bipedal robots need different controllers than bolted-down arms.

**Try it:**

- [ ] **Ex 1 (Load Unitree G1):** Clone `mujoco_menagerie` and open `unitree_g1/scene.xml` in MuJoCo viewer. Inspect every joint name, `DOF` count (degrees of freedom), mass, and actuator torque limit in Python!

> **Solution (Solution — Ex 1):** [[MuJoCo Menagerie (Unitree G1) — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

---

### Day 2 (~45 min) — Sim-to-Sim Control

- [ ] Watch [Isaac Lab to MuJoCo Transfer](https://www.youtube.com/watch?v=hiiomyYTpEs) (`<= 20 min`) and inspect `unitree_g1/g1.xml`.
- [ ] Focus on hip/knee/ankle coupling that keeps `subtree_com` (Center of Mass) directly over the feet.
- [ ] Done when **Ex 2** runs the squat demo and **Ex 3** completes the 3-morphology comparison table.

> **Why it matters:** Even a simple squat falls over in one second if ankle pitch isn't balanced. Watching G1 tip teaches the core intuition behind humanoid locomotion control.

**Try it:**

- [ ] **Ex 2 (Make It Squat):** Write a small script sending sinusoidal `PD` targets (spring-damper angle targets) to G1's hip pitch, knee, and ankle pitch joints simultaneously — watch its `CoM` (Center of Mass) move up/down and notice how quickly it tips when ankles aren't balanced!

> **Solution (Solution — Ex 2):** [[MuJoCo Menagerie (Unitree G1) — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

- [ ] **Ex 3 (Compare 3 Morphologies):** Open **Unitree G1** (humanoid), **Franka Panda** (7-`DOF` arm), and **SO-ARM100** (low-cost arm) — write down a 5-line comparison of actuators, joint ranges, and total mass.

> **Solution (Solution — Ex 3):** [[MuJoCo Menagerie (Unitree G1) — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

---

### Day 3–7 (~15–30 min/day, Optional Stretch) — Explore More Robots

- [ ] **Day 3–4:** Disable `ankle_pitch` compensation in **Ex 2** to watch G1 tip backward, then re-enable it.
- [ ] **Day 5–7:** Open one more Menagerie robot (e.g., `Spot` or `ALOHA`) and compare its `nq`, `nv`, and `nu`.

> **Why it matters:** Fluency with real Menagerie models means you can drop any robot morphology into your simulation and RL pipelines on day one.

## 4. Key Terms Used

| Term / Symbol | Plain-English meaning |
|---|---|
| `MJCF` | MuJoCo's plain-text XML file format defining a robot's parts, joints, masses, and motors |
| `DOF` | **Degrees of Freedom** — number of independent directions a joint or robot can move |
| `Floating base` / `freejoint` | Unbolted robot root (like a humanoid's pelvis) that moves and tilts freely in 3D with **no motor directly attached** |
| `Fixed-base` | Robot bolted down to a table or floor (like Franka Panda or SO-ARM100) |
| `Quaternion` | 4-number way to represent 3D rotation without getting stuck at extreme angles (why `freejoint` adds `4` to `nq`, giving `3 + 4 = 7`) |
| `nq` | Length of position array `qpos` (bigger than `nv` when quaternions are present) |
| `nv` | Length of velocity array `qvel` (total mechanical DOFs) |
| `njnt` | Total number of joints in the model |
| `nu` | Total number of motors / actuators |
| `ctrlrange` | Min and max allowed motor command (real torque or angle limits) |
| `Gear ratio` | Multiplier turning small motor spin into stronger, slower joint torque |
| `Yaw` / `roll` / `pitch` | Turn left-right (`yaw`), tilt sideways (`roll`), nod forward-back (`pitch`) |
| `CoM` / `subtree_com` | **Center of Mass** — average balance point of the robot's weight (`subtree_com[0]` = whole robot) |
| `PD control` | Spring-damper torque formula pulling each joint toward a target angle |
| `Underactuated` | Fewer motors than DOFs — a walking humanoid has 6 unpowered floating-base DOFs, so it must balance using legs/ankles |
| `Tendon` | Virtual cable coupling two gripper fingers together in MuJoCo |
| `Nm` / `rad` | Newton-meters (torque/twisting force) and radians (`π rad = 180°`) |
| `Sim-to-sim` | Testing a policy trained in one simulator (e.g., Isaac Lab) inside a second simulator (e.g., MuJoCo) |

## 5. Next Module

← [[MuJoCo Core & MJCF]]  |  **Next:** [[MuJoCo Warp (GPU Parallel Sim)]] — Parallelize those worlds across thousands of GPU environments at once.
