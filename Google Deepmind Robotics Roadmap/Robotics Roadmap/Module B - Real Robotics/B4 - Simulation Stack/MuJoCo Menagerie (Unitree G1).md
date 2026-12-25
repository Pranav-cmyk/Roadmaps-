# MuJoCo Menagerie — 73 Ready Robots (`mujoco_menagerie`)

You want to build a humanoid eventually — **dissect a real humanoid model for free right now!** Menagerie gives you curated, physics-tuned MJCF models of **Unitree G1**, **Spot**, **ALOHA**, **Franka Panda**, **SO-101**, and dozens more.

### Anatomy of a Humanoid Model

Open `unitree_g1/g1.xml` and count:
- **Floating base (`freejoint`)**: 6 DOF (`x, y, z, qw, qx, qy, qz`) — pelvis has *no* actuator!
- **Legs:** 6 DOF each (hip yaw/roll/pitch, knee, ankle pitch/roll)
- **Waist + Arms:** upper-body balance + manipulation
- Notice how actuators have **realistic torque limits (`ctrlrange`)** and **gear ratios** — *never* train on infinite-torque fake joints!

**Read / clone:** [MuJoCo Menagerie (`google-deepmind/mujoco_menagerie`)](https://github.com/google-deepmind/mujoco_menagerie)

### Watch & learn

1. **Load & Simulate Real Humanoids:** Pair [Trossen AI — MuJoCo Tutorial](https://www.youtube.com/watch?v=CfE8tC7p3vs) with [Isaac Lab & Newton to MuJoCo Policy Transfer Evaluation](https://www.youtube.com/watch?v=hiiomyYTpEs) to understand how Menagerie robots (like Unitree G1) serve as sim-to-sim verification targets.
2. **Verify Frames First:** If joint limits or contact frames confuse you, review [Modern Robotics, Ch. 2.2: DOF of a Robot](https://www.youtube.com/watch?v=PCeP30q795g).

### Try it

- [ ] **Ex 1 (Load Unitree G1):** Clone `mujoco_menagerie` and open `unitree_g1/scene.xml` in MuJoCo viewer. Inspect every joint name, DOF count, mass, and actuator torque limit in Python!
- [ ] **Ex 2 (Make It Squat):** Write a small script sending sinusoidal PD targets to G1's hip pitch, knee, and ankle pitch joints simultaneously — watch its CoM move up/down and notice how quickly it tips when ankles aren't balanced!
- [ ] **Ex 3 (Compare 3 Morphologies):** Open **Unitree G1** (humanoid), **Franka Panda** (7-DOF arm), and **SO-ARM100** (low-cost arm) — write down a 5-line comparison of actuators, joint ranges, and total mass.

---

← [[MuJoCo Core & MJCF]]  |  **Next:** [[MuJoCo Warp (GPU Parallel Sim)]] — Parallelize those worlds across thousands of GPU environments at once.
