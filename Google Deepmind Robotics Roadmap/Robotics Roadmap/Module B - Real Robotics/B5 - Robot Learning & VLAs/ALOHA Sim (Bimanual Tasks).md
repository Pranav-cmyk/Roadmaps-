# ALOHA Sim — Bimanual Tabletop Tasks (`aloha_sim`)

*1-Week Module · Module B5 (Robot Learning & VLAs) · Goal: Run 14-D two-arm MuJoCo tasks headless and build a multi-seed evaluation harness*

## 1. Introduction

`aloha_sim` gives you free MuJoCo **bimanual (two-arm) tabletop tasks**—like folding, handoffs, and peg insertion—with zero hardware cost. It lets you practice coordinating 14 simultaneous motor commands in simulation before ever touching a real dual-arm rig.

In our **Sim → Humanoid** progression, this bridges single-arm control to coordinated two-hand manipulation. Why are two arms 10× harder? A `1 cm` timing or pose error during a handoff makes the right arm smash the left. **Action Chunking** (predicting `k` future actions together) gives smooth, coordinated trajectories instead of jittering step by step.

**Read / clone:**
- [ALOHA Sim (`google-deepmind/aloha_sim`)](https://github.com/google-deepmind/aloha_sim)
- [ALOHA & ACT Project Page](https://tonyzhaozh.github.io/aloha/)
- [ACT / ALOHA Paper (arXiv:2304.13705)](https://arxiv.org/abs/2304.13705)

## 2. Quickstart — Jump Straight to What We're Building

Install `aloha_sim` headless with `uv` so you can render your first two-arm rollout straight to an MP4:

```bash
export MUJOCO_GL=egl
uv venv .venv-aloha && source .venv-aloha/bin/activate
git clone --depth 1 https://github.com/google-deepmind/aloha_sim.git
uv pip install -e aloha_sim imageio imageio-ffmpeg
```

**Expected output:** Clean headless environment ready to step 14-D dual-arm actions and write `aloha_demo.mp4` (`480×640×3 uint8` frames).

## 3. Daily Milestones (1-Week Module)

### Day 1 (~35 min) — Bimanual Framing

- [ ] Watch [MIT 6.4210 Lecture 1](https://www.youtube.com/watch?v=QlrRb7X4JvA) (Part 1: `0:00–25:00`, `<= 55 min`).
- [ ] Browse [ALOHA / ACT Page](https://tonyzhaozh.github.io/aloha/) and [aloha_sim](https://github.com/google-deepmind/aloha_sim).
- [ ] Complete **Ex 1** (save MP4) and **Ex 2** (print observation/action schema).

> **Why it matters:** Dual-arm tasks require 14-D synchronization across left and right joints plus multi-view tabletop cameras—inspecting exact shapes and bounds first prevents silent indexing bugs.

**Try it:**

- [ ] **Ex 1 (Run `aloha_sim`):** Install `aloha_sim` with `uv` (fast Python env manager), list all tabletop tasks, and step a scripted/keyboard demo while saving frames to video.

> **Solution (Solution — Ex 1):** [[ALOHA Sim (Bimanual Tasks) — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

- [ ] **Ex 2 (Inspect Observations):** Print camera keys, image resolution, and the **14-D joint action vector** (6 joints + 1 gripper × 2 arms!).

> **Solution (Solution — Ex 2):** [[ALOHA Sim (Bimanual Tasks) — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

---

### Day 2 (~40 min) — ACT & Eval Harness

- [ ] Watch [ACT for SO-101 with LeRobot](https://www.youtube.com/watch?v=-tkEMLOLEwo) (`<= 25 min` segment).
- [ ] Skim [ACT Paper (arXiv:2304.13705)](https://arxiv.org/abs/2304.13705) (method overview).
- [ ] Complete **Ex 3** (10-rollout benchmark + saved failure videos).

> **Why it matters:** Multi-seed metrics and saved failure MP4s turn "it feels better" into measurable progress and let you immediately see *where* and *why* a handoff failed.

**Try it:**

- [ ] **Ex 3 (Benchmark Script):** Write a clean evaluation loop that runs 10 rollouts (full test episodes), logs per-step stats + success rate, and saves failed rollout MP4s for inspection.

> **Solution (Solution — Ex 3):** [[ALOHA Sim (Bimanual Tasks) — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

---

### Day 3–7 (~15–30 min/day, Optional Stretch) — Reusable Eval Check

- [ ] **Day 3–5:** Run `MIT 6.4210 Lecture 1` Part 2 (`25:00–55:00` max) to round out the manipulation overview.
- [ ] **Day 6–7:** Swap `"peg_insertion"` for a second task in `task_suite` and verify your `benchmark_policy` harness runs cleanly.

> **Why it matters:** A reusable eval harness with saved failure MP4s is the exact tool you'll plug your trained **ACT** and **VLA** policies into next.

## 4. Key Terms Used

| Term / Symbol | Plain-English meaning |
|---|---|
| `MuJoCo` | Fast physics simulator for articulated robots, contacts, and cameras |
| `Bimanual` | Using two robot arms working together on the same task |
| `Action Chunking` (`k`) | Predicting a smooth sequence of `k` future actions at once instead of one jittery step at a time |
| `14-D` action vector | 14 numbers controlling both arms at once: `(6 joints + 1 gripper) × 2 arms` |
| `RGB` / `480×640×3 uint8` | Color camera image: 480 pixels tall, 640 wide, 3 color channels (Red/Green/Blue), 0–255 integers |
| `MUJOCO_GL=egl` | Headless GPU rendering mode so MuJoCo can render camera frames without opening a window |
| `uv` | Fast Python package and virtual environment manager |
| `ts` (`TimeStep`) | Environment step result holding `observation`, `reward`, and `ts.last()` (episode ended flag) |
| `action_spec()` | Metadata describing the action array's shape, data type, and safe `[minimum, maximum]` bounds |
| `Rollout` | Running a policy in the simulator from `reset()` until the task succeeds, fails, or times out |
| `Multi-seed` | Evaluating across several random starting seeds so luck doesn't skew your success rate |
| `Eval harness` | Reusable benchmark script that runs many rollouts, logs stats, and saves failure videos |
| `Hz` / `fps` | Frequency in cycles per second (`Hz`) or video frames per second (`fps`) |
| `ACT` | **Action Chunking with Transformers**: imitation-learning policy designed for ALOHA two-arm tasks |
| `MP4` | Compressed video file saved from rendered frames so you can inspect failures visually |
| `arXiv` | Open-access preprint server hosting research papers (e.g. `2304.13705`) |

## 5. Next Module

← [[MuJoCo Playground]]  |  **Next:** [[ACT & Diffusion Policy]] — Bootstrap complex manipulation from demonstrations instead of brittle rewards.
