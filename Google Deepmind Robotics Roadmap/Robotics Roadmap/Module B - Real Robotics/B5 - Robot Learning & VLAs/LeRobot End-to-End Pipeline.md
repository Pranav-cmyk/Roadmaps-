# LeRobot Pipeline (`huggingface/lerobot`)

*1-Week Module · Module B5 (Robot Learning & VLAs) · Goal: Load LeRobotDataset episodes in Rerun, train/eval ACT, and run a clean single-change ablation*

## 1. Introduction

`LeRobot` is a single PyTorch library for **loading public robot datasets, training `ACT` / Diffusion / `SmolVLA`, evaluating in sim, and deploying on a real `SO-101` arm**. Because every policy uses the exact same `LeRobotDataset` format, you can run clean apples-to-apples comparisons instead of rewriting data loaders.

In our **Sim → Humanoid** journey, this is the unified training-and-evaluation backbone that connects public datasets, simulation benchmarks, and future physical arms: **One Pipeline, Many Policies** — `ACT`, `Diffusion Policy`, and `SmolVLA` all share the same `LeRobotDataset` schema (`observation.images.*`, `observation.state`, `action`) for apples-to-apples experiments.

**Read / clone:**
- [LeRobot (`huggingface/lerobot`)](https://github.com/huggingface/lerobot)
- [LeRobot Docs](https://huggingface.co/docs/lerobot/en/index)
- [Hugging Face Robotics Course (Free, No Hardware Needed!)](https://huggingface.co/learn/robotics-course/en/unit0/1)
- [LeRobot Compute & Hardware Guide](https://huggingface.co/docs/lerobot/en/index)

## 2. Quickstart — Jump Straight to What We're Building

Train a baseline **ACT** policy and immediately evaluate it on 20 simulated rollouts using the exact same `LeRobotDataset` CLI:

```bash
lerobot-train --dataset.repo_id=lerobot/pusht --policy.type=act --policy.device=cuda \
  --steps=20000 --batch_size=32 --output_dir=outputs/act_baseline
lerobot-eval --policy.path=outputs/act_baseline/checkpoints/last/pretrained_model \
  --env.type=pusht --eval.n_episodes=20 --output_dir=outputs/eval_baseline
```

**Expected output:** Saves model checkpoint under `outputs/act_baseline/checkpoints/last/pretrained_model` and logs `pc_success` across 20 fixed-seed evaluation episodes.

## 3. Daily Milestones (1-Week Module)

### Day 1 (~40 min) — Course Units 0–2 & Dataset

- [ ] Complete Units 0–2 of [HF Robotics Course](https://huggingface.co/learn/robotics-course/en/unit0/1).
- [ ] Browse [LeRobot Docs](https://huggingface.co/docs/lerobot/en/index), [huggingface/lerobot](https://github.com/huggingface/lerobot), and [Compute Guide](https://huggingface.co/docs/lerobot/en/index).
- [ ] Finish **Ex 1** (checklist) and **Ex 2** (episode 0 visualized in Rerun).

> **Why it matters:** Checking `timestamp` / `episode_index` alignment and `VRAM` limits up front prevents silent off-by-one bugs and out-of-memory crashes before you launch long training runs.

**Try it:**

- [ ] **Ex 1 (Start HF Robotics Course):** Complete Unit 0–2 of Hugging Face's free Robotics Course.

> **Solution (Solution — Ex 1):** [[LeRobot End-to-End Pipeline — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

- [ ] **Ex 2 (Inspect a Dataset):** Load a small sim dataset (like `lerobot/pusht` or `aloha_sim`) with `LeRobotDataset` and log 1 episode of camera video + action plots in **Rerun** (visual timeline viewer)!

> **Solution (Solution — Ex 2):** [[LeRobot End-to-End Pipeline — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

---

### Day 2 (~45 min) — ACT & SmolVLA Pipeline

- [ ] Watch [AI Robotics at Home](https://www.youtube.com/watch?v=DeBLc2D6bvg) (`<= 25 min`).
- [ ] Watch [SO-101 + LeRobot + ACT + SmolVLA](https://www.youtube.com/watch?v=Q4p03s60MQQ) (eval & failure triage, `<= 20 min`).
- [ ] Launch **Ex 3** (baseline vs one-change ablation).

> **Why it matters:** Swapping policies cleanly with fixed-seed evals and single-hypothesis tests is how real ML engineers prove a change genuinely improved success rate instead of getting lucky.

**Try it:**

- [ ] **Ex 3 (Train & Beat Baseline):** Train **ACT** (local RTX 4060 or Colab), evaluate 20 sim rollouts, record failure videos, and try ONE hypothesis to improve success rate (more demos, longer training, or image augmentation)!

> **Solution (Solution — Ex 3):** [[LeRobot End-to-End Pipeline — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

---

### Day 3 (~25 min) — Ecosystem Check

- [ ] Watch [No-Code LeRobot + SO-101](https://www.youtube.com/watch?v=7tGT8hqRSAo) (`<= 15 min`).
- [ ] Watch [Introducing LeLab](https://www.youtube.com/watch?v=VqyKUuW9V1g) (`<= 10 min`).
- [ ] Fill out and save your **Ex 3** comparison table.

> **Why it matters:** Seeing the GUI and teleop recording ecosystem now prepares you to collect clean demonstrations the day your future `SO-101` hardware arrives.

---

### Day 4–7 (~15–20 min/day, Optional Stretch) — Failure Triage

- [ ] **Day 4–7:** Inspect your top failure video from `outputs/eval_baseline` vs `outputs/eval_50k` and write 1 hypothesis for the next run.

> **Why it matters:** Watching real failure videos before tweaking hyperparameters saves hours of blind trial-and-error.

## 4. Key Terms Used

| Term / Symbol | Plain-English meaning |
|---|---|
| `LeRobot` | Hugging Face's open-source PyTorch library unifying robot datasets, policies, evaluation, and hardware control |
| `LeRobotDataset` | Standardized dataset schema storing `observation.images.*`, `observation.state`, and `action` |
| `ACT` / `Diffusion` / `SmolVLA` | Three supported imitation-learning policies: fast CVAE-Transformer (`ACT`), iterative denoising (`Diffusion`), and compact 450M VLA (`SmolVLA`) |
| `SO-101` | Low-cost open-source 3D-printed robot arm commonly paired with LeRobot |
| `Parquet` + `MP4` sharding | Storing numbers in compact columnar `Parquet` files and camera video in `MP4` clips for fast streaming |
| `delta_timestamps` | Relative time offsets used to pull a future chunk of actions (e.g. next 10–50 steps) for each frame |
| `timestamp` / `episode_index` / `frame_index` | Exact time, episode ID, and frame counter keeping camera frames aligned with joint states and actions |
| `IL` / `BC` drift | **Imitation Learning** / **Behavior Cloning** compounding drift when small mistakes push a robot off-path |
| `pc_success` | Percentage of evaluation episodes that successfully completed the task |
| `FPS` | Frames per second recorded by the dataset cameras and control loop |
| `VRAM` | Video memory on your GPU (determines maximum batch size and which models fit) |
| `CUDA` / `HF Hub` | NVIDIA GPU compute backend (`CUDA`) and Hugging Face's cloud model/dataset registry (`HF Hub`) |
| `Rerun` | Interactive visual debugger for plotting synced video, scalars, and 3D robot data |
| `pusht` / `aloha_sim` | Built-in simulation tasks (pushing a T-block / two-arm tabletop manipulation) |
| `Teleop` / `GUI` | **Teleoperation** (human controlling the robot live to record demos) via a graphical interface (`GUI`) |
| `Ablation` / `Baseline` | Your reference run (`baseline`) vs testing **one** isolated change (`ablation`) to prove what helped |
| `Fixed-seed eval` | Using the same random starting conditions across runs so policy comparisons are fair |
| `Checkpoint` | Saved model weights written during training (e.g. `checkpoints/last/pretrained_model`) |

## 5. Next Module

← [[Open X-Embodiment Dataset]]  |  **Next:** [[Gemini Robotics SDK & Frontier VLAs]] — Close the loop with generalist Vision-Language-Action and embodied reasoning models.
