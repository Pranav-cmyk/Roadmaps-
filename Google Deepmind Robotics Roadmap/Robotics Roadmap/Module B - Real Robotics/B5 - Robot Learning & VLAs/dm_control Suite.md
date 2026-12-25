# `dm_control` Suite (`google-deepmind/dm_control`)

Straight from your X post (#12)! **Google DeepMind's classic physics-based RL benchmark suite** — cartpole swing-up, walker, cheetah, quadruped, and humanoid tasks with crisp Python bindings and Colab tutorials.

### Observation → Policy → Action → Reward

Every `dm_control` task hands your policy a clean dictionary of physics observations (`joint_angles`, `joint_velocities`, `torso_height`), takes normalized actions in `[-1, +1]`, and returns a shaped **smooth reward in `[0, 1]`** (shaped with `tolerance()` — much easier to learn than sparse 0/1!).

**Read / clone:** [`dm_control` (`google-deepmind/dm_control`)](https://github.com/google-deepmind/dm_control) · [Official `dm_control` Tutorial Notebook](https://github.com/google-deepmind/dm_control/blob/main/dm_control/mujoco/tutorial.ipynb)

### Watch & learn

1. **MuJoCo RL Companion:** Start with Kevin Wood's [RL for Robotics (MuJoCo + Gymnasium)](https://www.youtube.com/watch?v=bPtiN8MS-LE), then work through [Build a Warehouse Robot on Your Laptop with MuJoCo](https://www.youtube.com/watch?v=KdyoJIRqdTw) and the [RL with MuJoCo Playlist](https://www.youtube.com/playlist?list=PLYExBrZNJeQg).
2. **Policy Gradient Theory:** Pair your `dm_control` PPO/SAC runs with [David Silver RL — Lecture 7 (Policy Gradients)](https://www.youtube.com/watch?v=KHZVXao4qXs).

### Try it

- [ ] **Ex 1 (Run Tutorial Notebook):** Run `tutorial.ipynb` locally on Linux (set `MUJOCO_GL=egl` or `glfw`) or on Colab. Inspect `time_step.observation` and `action_spec()`.
- [ ] **Ex 2 (Hand-Crafted Baseline):** Beat a random policy on `cartpole.balance` or `pendulum.swingup` using a 3-line heuristic controller before training RL.
- [ ] **Ex 3 (Train PPO on Walker):** Train a PPO agent on `walker.walk` (or `humanoid.stand` on GPU/Colab) and render an MP4 rollout!

---

← [[Deep RL Foundations (CS 285)]]  |  **Next:** [[MuJoCo Playground]] — Move up to GPU-accelerated sim-to-real environments for SO-101 and G1.
