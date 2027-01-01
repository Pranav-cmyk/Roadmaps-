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

> [!check]- Solution — Ex 1
> ```bash
> export MUJOCO_GL=egl
> uv venv .venv-aloha && source .venv-aloha/bin/activate
> git clone --depth 1 https://github.com/google-deepmind/aloha_sim.git
> uv pip install -e aloha_sim imageio imageio-ffmpeg
> ```
> ```python
> import imageio, numpy as np
> import aloha_sim
> from aloha_sim import task_suite
>
> print("Tasks:", list(task_suite.TASKS.keys()) if hasattr(task_suite, "TASKS") else dir(task_suite))
> env = task_suite.load_env("peg_insertion") if hasattr(task_suite, "load_env") else aloha_sim.load_env("peg_insertion")
> ts = env.reset()
> frames = []
> for step in range(150):
>     a = np.zeros(14, dtype=np.float32)
>     a[0] = 0.25 * np.sin(0.05 * step)
>     a[7] = -0.25 * np.sin(0.05 * step)
>     ts = env.step(a)
>     frames.append(next(v for _, v in ts.observation.items() if isinstance(v, np.ndarray) and v.ndim == 3))
> imageio.mimsave("aloha_demo.mp4", frames, fps=25)
> print(f"Saved aloha_demo.mp4 ({len(frames)} frames, shape={frames[0].shape})")
> ```
> *Expected:* Lists tasks and writes `aloha_demo.mp4` showing symmetric arm sweeps.

- [ ] **Ex 2 (Inspect Observations):** Print camera keys, image resolution, and the **14-D joint action vector** (6 joints + 1 gripper × 2 arms!).

> [!check]- Solution — Ex 2
> ```python
> import numpy as np
>
> ts = env.reset()
> for k, v in ts.observation.items():
>     if isinstance(v, dict):
>         for sk, sv in v.items():
>             print(f"  {k}/{sk:20s}: shape={np.shape(sv)} dtype={np.asarray(sv).dtype}")
>     else:
>         print(f"  {k:24s}: shape={np.shape(v)} dtype={np.asarray(v).dtype}")
>
> act_spec = env.action_spec()
> print("Action:", act_spec.shape, act_spec.dtype, "min:", np.round(act_spec.minimum, 3), "max:", np.round(act_spec.maximum, 3))
> labels = [
>     "L_waist", "L_shoulder", "L_elbow", "L_forearm_roll", "L_wrist_angle", "L_wrist_rotate", "L_gripper",
>     "R_waist", "R_shoulder", "R_elbow", "R_forearm_roll", "R_wrist_angle", "R_wrist_rotate", "R_gripper",
> ]
> for i, name in enumerate(labels):
>     print(f"  [{i:2d}] {name:16s} [{act_spec.minimum[i]:6.2f}, {act_spec.maximum[i]:6.2f}]")
> ```
> *Expected:* Multi-view RGB (typically `480×640×3 uint8`) + 14-D action split `[0..6]` left / `[7..13]` right.

---

### Day 2 (~40 min) — ACT & Eval Harness

- [ ] Watch [ACT for SO-101 with LeRobot](https://www.youtube.com/watch?v=-tkEMLOLEwo) (`<= 25 min` segment).
- [ ] Skim [ACT Paper (arXiv:2304.13705)](https://arxiv.org/abs/2304.13705) (method overview).
- [ ] Complete **Ex 3** (10-rollout benchmark + saved failure videos).

> **Why it matters:** Multi-seed metrics and saved failure MP4s turn "it feels better" into measurable progress and let you immediately see *where* and *why* a handoff failed.

**Try it:**

- [ ] **Ex 3 (Benchmark Script):** Write a clean evaluation loop that runs 10 rollouts (full test episodes), logs per-step stats + success rate, and saves failed rollout MP4s for inspection.

> [!check]- Solution — Ex 3
> ```python
> import os, time
> import imageio, numpy as np
>
> def benchmark_policy(env, policy_fn, n_episodes=10, max_steps=400, fail_dir="failed_rollouts"):
>     os.makedirs(fail_dir, exist_ok=True)
>     successes, total_rewards, step_ms_all = 0, [], []
>     for ep in range(n_episodes):
>         ts = env.reset()
>         frames, ep_ret, ep_success = [], 0.0, False
>         for step in range(max_steps):
>             t0 = time.perf_counter()
>             ts = env.step(policy_fn(ts.observation, step))
>             step_ms_all.append((time.perf_counter() - t0) * 1000.0)
>             ep_ret += float(ts.reward or 0.0)
>             if ts.reward is not None and ts.reward >= 1.0:
>                 ep_success = True
>             frames.append(next(v for _, v in ts.observation.items() if isinstance(v, np.ndarray) and v.ndim == 3))
>             if ts.last():
>                 break
>         successes += int(ep_success)
>         total_rewards.append(ep_ret)
>         print(f"ep={ep:2d} | {'PASS' if ep_success else 'FAIL'} | steps={len(frames):3d} | return={ep_ret:6.2f}")
>         if not ep_success:
>             out = os.path.join(fail_dir, f"fail_ep{ep:02d}.mp4")
>             imageio.mimsave(out, frames, fps=25)
>     mean_ms = np.mean(step_ms_all)
>     print(f"Success: {successes}/{n_episodes} ({100.0 * successes / n_episodes:.1f}%) | Return: {np.mean(total_rewards):.2f} ± {np.std(total_rewards):.2f} | Step: {mean_ms:.2f} ms ({1000.0 / mean_ms:.1f} Hz)")
>
> benchmark_policy(env, lambda obs, s: np.zeros(14, dtype=np.float32))
> ```
> *Expected:* Logs 10 rollouts, summary stats, and writes `failed_rollouts/fail_epXX.mp4` for failures.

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
