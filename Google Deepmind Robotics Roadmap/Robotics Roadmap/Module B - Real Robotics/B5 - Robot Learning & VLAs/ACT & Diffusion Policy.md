# ACT & Diffusion Policy (Imitation Learning)

*1-Week Module · Module B5 (Robot Learning & VLAs) · Goal: Fix Behavior Cloning drift with action-chunking policies (ACT & Diffusion Policy) and train one on PushT*

## 1. Introduction

**Imitation Learning (learning by copying human demos, also called Behavior Cloning)** teaches a robot dexterous manipulation without months of trial-and-error reward engineering. This note explains why naive single-step copying drifts off course and how **ACT** and **Diffusion Policy** fix it by predicting multi-step *chunks* of future actions.

In our **Sim → Humanoid** journey, dexterous upper-body manipulation builds on this exact trick. A driver who only sees center-lane demos drifts `10 cm`, enters unseen states, makes a small error → `20 cm` → spins out (**covariate shift**, or compounding drift). **ACT** (CVAE, a style-capturing encoder + Transformer + action chunking + temporal ensembling, which blends overlapping chunks) and **Diffusion Policy** (iterative denoising over action chunks) suppress compounding drift.

**Read / clone:**
- [ALOHA / ACT Project Page](https://tonyzhaozh.github.io/aloha/)
- [Diffusion Policy Project Page](https://diffusion-policy.cs.columbia.edu/)
- [LeRobot Policies Docs (ACT, SmolVLA, π₀)](https://huggingface.co/docs/lerobot/en/index)

## 2. Quickstart — Jump Straight to What We're Building

Here is the exact 4-line command that trains an **ACT** action-chunking policy on a public LeRobot simulation task (`pusht`):

```bash
pip install "lerobot[pusht]"
lerobot-train --dataset.repo_id=lerobot/pusht --policy.type=act \
  --policy.chunk_size=10 --policy.n_action_steps=10 --steps=10000 \
  --batch_size=32 --env.type=pusht --eval.n_episodes=10 --output_dir=outputs/act_k10
```

**Expected output:** Training loss drops and evaluation logs `eval/avg_sum_reward` and `eval/pc_success` across 10 simulated rollouts.

## 3. Daily Milestones (1-Week Module)

### Day 1 (~40 min) — ACT & Action Chunking

- [ ] Watch [ACT for SO-101 with LeRobot](https://www.youtube.com/watch?v=-tkEMLOLEwo) (Part 1: `0:00–25:00`, `<= 55 min`).
- [ ] Review [ALOHA / ACT Project Page](https://tonyzhaozh.github.io/aloha/) (architecture figure).
- [ ] Complete **Ex 1** (ACT diagram) and **Ex 2** (toy simulation).

> **Why it matters:** The CVAE latent variable `z` captures multimodal human styles (different valid ways to do the same task), and temporal ensembling blends overlapping chunks so the arm moves smoothly without stalling.

**Try it:**

- [ ] **Ex 1 (Read Both Papers):** Read key architecture figures in **ACT (arXiv:2304.13705)** and **Diffusion Policy (arXiv:2303.04137)** — draw both input→output block diagrams in your own words. *(Both are action-chunking imitation learning policies; contrast single-pass CVAE vs iterative denoising.)*

> **Solution (Solution — Ex 1):** [[ACT & Diffusion Policy — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

- [ ] **Ex 2 (Compare Action Chunking):** On a toy 1-step vs `k=16` chunk prediction task, explain *why* predicting chunks handles brief hesitations/pauses in human demos much better than single-step prediction! *(`k=16` means predicting 16 future steps at once.)*

> **Solution (Solution — Ex 2):** [[ACT & Diffusion Policy — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

---

### Day 2 (~45 min) — Diffusion Policy & Training

- [ ] Watch [Diffusion Models From Scratch](https://www.youtube.com/watch?v=B4oHJpEJBAA) (Part 1: `0:00–25:00`, `<= 55 min`).
- [ ] Watch [VLA Models Explained](https://www.youtube.com/watch?v=jnCog3oMxzM) (`<= 20 min`).
- [ ] Read [Diffusion Policy Project Page](https://diffusion-policy.cs.columbia.edu/) and [LeRobot Policies Docs](https://huggingface.co/docs/lerobot/en/index).
- [ ] Complete **Ex 1** (both diagrams) and launch **Ex 3** (`k=10` vs `k=50` run).

> **Why it matters:** Denoising over an action chunk `T_p` captures sharp multimodal paths (left *or* right around an obstacle) that plain MSE regression blurs together into an invalid average.

**Try it:**

- [ ] **Ex 3 (Train One Policy):** Train **ACT** on a public LeRobot sim dataset (e.g., `pusht` or `aloha_sim` via Colab/RTX 4060) and test chunk sizes `k=10` vs `k=50`. *(Compare smoothness, stalls, and success rate.)*

> **Solution (Solution — Ex 3):** [[ACT & Diffusion Policy — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

---

### Day 3–7 (~15–30 min/day, Optional Stretch) — Chunking Trade-offs

- [ ] **Day 3–4:** Finish watching Part 2 of [Diffusion Models From Scratch](https://www.youtube.com/watch?v=B4oHJpEJBAA) (`25:00–55:00` max per session) if you want deeper denoising math.
- [ ] **Day 5–7:** Compare `eval/pc_success` between `outputs/act_k10` and `outputs/act_k50` and note where each stalls or reacts slowly.

> **Why it matters:** Measuring chunk-size trade-offs yourself prepares you for tuning `SmolVLA` and `π0` action horizons later in Module B5.

## 4. Key Terms Used

| Term / Symbol | Plain-English meaning |
|---|---|
| `IL` / `BC` | **Imitation Learning** / **Behavior Cloning**: training a model to copy human demonstration actions from camera and joint inputs |
| `Covariate shift` | Compounding drift: a tiny mistake pushes the robot into a state never seen in demos, causing bigger mistakes until failure |
| `ACT` | **Action Chunking with Transformers**: a fast single-pass policy that predicts `k` future actions at once (~5–15 ms) |
| `CVAE` | **Conditional Variational Autoencoder**: a network module that captures different valid human styles for the same task via a hidden variable `z` |
| `z ~ N(μ, σ)` | Latent style variable sampled from a bell curve (Gaussian) during training; set to `z = 0` at evaluation for deterministic output |
| `Transformer` | Sequence neural network using self-attention to combine camera patches, joint angles, and queries into future action chunks |
| `Action chunking` (`k`, `a_{t:t+k}`) | Predicting the next `k` timesteps of actions in one go instead of only 1 step ahead |
| `Temporal ensembling` (`exp(-m*i)`) | Exponentially weighted average of overlapping predicted chunks so consecutive motions stay smooth |
| `RGB` / `ResNet-18` / `patch tokens` | Color camera image fed into a compact vision backbone (`ResNet-18`) and split into feature tokens |
| `q_t` (`joint_pos`) / `D` | Current robot joint positions at time `t`, and `D` = number of action dimensions (joints + gripper) |
| `Diffusion Policy` | Policy that turns random noise into a smooth action chunk by iteratively removing noise (denoising) |
| `T_o`, `T_p`, `T_a` | **Observation horizon** (`T_o` recent frames fed in), **prediction horizon** (`T_p` actions denoised), and **execution horizon** (`T_a` steps actually run before replanning) |
| `c`, `x_K → x_0`, `eps_theta` | Conditioning features `c`, noisy chunk `x_K` refined to clean chunk `x_0`, and noise-prediction network `eps_theta(x_k, c, k)` |
| `DDPM` / `DDIM` | Standard and faster step-skipping diffusion denoising samplers |
| `MSE` | **Mean Squared Error**: averaging loss that blends two valid paths (e.g. go left vs go right) into a bad middle path |
| `Multimodality` | When more than one distinct action sequence is equally valid (e.g. going around an obstacle left *or* right) |
| `Markov ambiguity` | A pause where the current state alone doesn't tell a 1-step policy whether to keep waiting or start moving |
| `VLA` | **Vision-Language-Action** model: combines vision, language instructions, and robot actions in one model |
| `SO-101` / `LeRobot` | Affordable open-source robot arm (`SO-101`) and Hugging Face's unified PyTorch robot learning library (`LeRobot`) |
| `pusht` / `aloha_sim` | Built-in simulation benchmarks (pushing a T-block / two-arm tabletop manipulation) |
| `eval/avg_sum_reward` / `eval/pc_success` | Average total score per episode and percentage of episodes that succeeded |
| `CUDA` / `GPU` / `Colab` | NVIDIA GPU acceleration (`CUDA`) on a local PC or cloud notebook (`Google Colab`) |
| `arXiv` | Open-access preprint server hosting research papers (referenced by ID, e.g. `2304.13705`) |

## 5. Next Module

← [[ALOHA Sim (Bimanual Tasks)]]  |  **Next:** [[Open X-Embodiment Dataset]] — Scale beyond single tasks with cross-embodiment real-robot data.
