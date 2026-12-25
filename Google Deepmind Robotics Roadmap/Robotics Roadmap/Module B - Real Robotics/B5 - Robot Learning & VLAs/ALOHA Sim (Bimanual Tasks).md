# ALOHA Sim — Bimanual Tabletop Tasks (`aloha_sim`)

Straight from your X post (#16)! Real-world manipulation (folding clothes, opening bottles, assembling parts) takes **two arms coordinating together** — `aloha_sim` gives you free MuJoCo bimanual tabletop tasks with zero hardware cost!

### Why Two Arms Are 10× Harder

With one arm picking a cube, you just move to `(x, y, z)`. With **two arms handing off a peg**, a `1 cm` timing or position error makes the right hand smash the left hand! **Action Chunking** solves this by predicting a smooth *sequence* of the next `k` actions instead of jittering one step at a time.

**Read / clone:** [ALOHA Sim (`google-deepmind/aloha_sim`)](https://github.com/google-deepmind/aloha_sim) · [ALOHA & ACT Project Page](https://tonyzhaozh.github.io/aloha/) · [ACT / ALOHA Paper (arXiv:2304.13705)](https://arxiv.org/abs/2304.13705)

### Watch & learn

1. **See Action Chunking Live:** Watch [Train an ACT Policy for SO-101 with LeRobot](https://www.youtube.com/watch?v=-tkEMLOLEwo) — the exact same ACT algorithm runs on `aloha_sim` in simulation at ₹0!
2. **Manipulation Context:** Watch [MIT 6.4210/6.4212 Robotic Manipulation — Lecture 1 (Russ Tedrake)](https://www.youtube.com/watch?v=QlrRb7X4JvA) for bimanual contact intuition.

### Try it

- [ ] **Ex 1 (Run `aloha_sim`):** Install `aloha_sim` with `uv`, list all tabletop tasks, and step a scripted/keyboard demo while saving frames to video.
- [ ] **Ex 2 (Inspect Observations):** Print camera keys, image resolution, and the **14-D joint action vector** (6 joints + 1 gripper × 2 arms!).
- [ ] **Ex 3 (Benchmark Script):** Write a clean evaluation loop that runs 10 rollouts, logs per-step stats + success rate, and saves failed rollout MP4s for inspection.

---

← [[MuJoCo Playground]]  |  **Next:** [[ACT & Diffusion Policy]] — Bootstrap complex manipulation from demonstrations instead of brittle rewards.
