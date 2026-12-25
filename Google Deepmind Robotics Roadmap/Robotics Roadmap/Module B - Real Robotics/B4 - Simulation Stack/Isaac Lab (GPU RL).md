# Isaac Lab — GPU RL on Isaac Sim

**Isaac Lab** is the standard open-source RL framework for training **quadruped and humanoid locomotion policies** (like Unitree G1 / H1 / ANYmal) with massive parallelization and sim-to-real domain randomization.

### Sim-to-Real Gap = Lies Your Simulator Tells

If your sim floor has exact friction `0.8`, exact motor lag `0 ms`, and zero sensor noise, your RL policy learns fragile tricks that instantly face-plant in the real world. **Domain randomization** randomizes friction (`0.3–1.2`), mass (`±20%`), motor delay, and pushes *every episode* — forcing the policy to adapt like a real athlete!

**Read / clone:** [NVIDIA Isaac Lab / Learning Path](https://www.nvidia.com/en-us/learn/learning-path/robotics/)

### Watch & learn

1. **Fastest Start (Kevin Wood):** Watch [Isaac Lab 3.0 Tutorial: Robot Policy Training Made Easy](https://www.youtube.com/watch?v=bMsU9jtkGeA) first to see task categories and parallel policy training end to end.
2. **Clean Install & Workflows:** Follow [Isaac Lab 3.0 + Isaac Sim Setup Using UV](https://www.youtube.com/watch?v=sKH-3jV8YaM), then dive into [Deep-Dive Into Isaac Lab Workflows](https://www.youtube.com/watch?v=_UHxP0FbOws).
3. **Sim-to-Real & Policy Transfer:** Watch [How Robots Can Backflip with RL (Isaac Lab vs MuJoCo)](https://www.youtube.com/watch?v=cWSTqbt5dyg) and [Isaac Lab & Newton to MuJoCo Policy Transfer Evaluation](https://www.youtube.com/watch?v=hiiomyYTpEs).

### Try it — Tune `--num_envs` For Your RTX 4060 VRAM

- [ ] **Ex 1 (Cartpole / Ant RL):** Train a built-in starter RL environment in Isaac Lab with a small env count (e.g. `num_envs=256` or `512` to stay safely inside VRAM) and watch the reward curve climb.
- [ ] **Ex 2 (Play Back Policy):** Run the trained checkpoint in evaluation mode and perturb it with external forces.
- [ ] **Ex 3 (Compare Workflow):** Write a 5-line note comparing **Isaac Lab** vs **MuJoCo Playground** for speed, VRAM use, and ease of debugging on your Lenovo LOQ.

---

← [[Isaac Sim & OpenUSD]]  |  **Next:** [[Robotics Antigravity Plugin]] — Automate scene setup and controller testing through agentic workflows.
