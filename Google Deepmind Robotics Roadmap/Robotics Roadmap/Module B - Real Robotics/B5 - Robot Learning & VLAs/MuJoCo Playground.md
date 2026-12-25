# MuJoCo Playground (`mujoco_playground`) — Sim-to-Real!

Straight from your X post (#14)! **The exact bridge from your LOQ laptop to real humanoids & SO-101 arms** — GPU-accelerated environments for **Unitree G1**, quadrupeds, dexterous hands, and `SO101PickCube`!

### Train Fast → Play Back → Randomize → Deploy

Notice the repo's own workflow:
1. Train `SO101PickCube` (or `G1JoystickFlatTerrain`) with PPO/RSL-RL across parallel worlds (`nworld=64` on CPU/small GPU, higher on Colab/4060!).
2. Play back the policy in the **MuJoCo Studio viewer**!
3. Export policy weights → deploy identically onto real hardware later!

*(Pro tip from the repo README for RTX 40-series GPUs: set `export JAX_DEFAULT_MATMUL_PRECISION=highest` if using JAX envs for RL stability!)*

**Read / clone:** [MuJoCo Playground (`google-deepmind/mujoco_playground`)](https://github.com/google-deepmind/mujoco_playground)

### Watch & learn

1. **GPU RL Intuition:** Watch Kevin Wood's [Isaac Lab 3.0 Tutorial](https://www.youtube.com/watch?v=bMsU9jtkGeA) and [How Robots Can Backflip with RL — Sim-to-Real, Isaac Lab vs MuJoCo](https://www.youtube.com/watch?v=cWSTqbt5dyg) to understand domain randomization and reward shaping.
2. **Sim-to-Sim Transfer:** Watch [Matching MuJoCo Simulation to Real Hardware](https://www.youtube.com/watch?v=gBeU6EHJLJk) and [Isaac Lab & Newton to MuJoCo Policy Transfer Evaluation](https://www.youtube.com/watch?v=hiiomyYTpEs).

### Try it

- [ ] **Ex 1 (Train `SO101PickCube`!):** Follow the repo README quickstart (`uvx ... playground[rl] train rsl_rl --env=SO101PickCube --overrides='{"nworld": 64}'`) right on your LOQ and view your policy!
- [ ] **Ex 2 (Humanoid Milestone — Portfolio Stage 3!):** Load `G1JoystickFlatTerrain` (or train on **Colab T4/L4 GPU** if VRAM-limited locally), inspect the reward terms in the source code, and document *every single* domain randomization parameter used!
- [ ] **Ex 3 (Push Test):** Modify evaluation to apply sudden sideways velocity pushes to G1 and record recovery success rate.

---

← [[dm_control Suite]]  |  **Next:** [[ALOHA Sim (Bimanual Tasks)]] — Tackle two-arm coordination in bimanual tabletop simulation.
