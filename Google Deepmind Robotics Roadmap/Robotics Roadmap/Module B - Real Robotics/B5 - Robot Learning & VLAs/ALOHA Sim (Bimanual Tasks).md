# ALOHA Sim — Bimanual Tabletop Tasks (`aloha_sim`)

Straight from your X post (#16)! Real-world manipulation (folding clothes, opening bottles, assembling parts) takes **two arms coordinating together** — `aloha_sim` gives you free MuJoCo bimanual tabletop tasks with zero hardware cost!

### Why Two Arms Are 10× Harder

With one arm picking a cube, you just move to `(x, y, z)`. With **two arms handing off a peg**, a `1 cm` timing or position error makes the right hand smash the left hand! **Action Chunking** solves this by predicting a smooth *sequence* of the next `k` actions instead of jittering one step at a time.

**Read / clone:** [ALOHA Sim (`google-deepmind/aloha_sim`)](https://github.com/google-deepmind/aloha_sim) · [ALOHA & ACT Project Page](https://tonyzhaozh.github.io/aloha/) · [ACT / ALOHA Paper (arXiv:2304.13705)](https://arxiv.org/abs/2304.13705)

### Daily milestones

- [ ] **Day 1 (~35 min) — Bimanual Coordination & Action Chunking:** Watch [MIT 6.4210/6.4212 Robotic Manipulation — Lecture 1 (Russ Tedrake)](https://www.youtube.com/watch?v=QlrRb7X4JvA) (first 25 min on manipulation framing & contact) and skim the [ALOHA & ACT Project Page](https://tonyzhaozh.github.io/aloha/) + [ALOHA Sim (`google-deepmind/aloha_sim`)](https://github.com/google-deepmind/aloha_sim).
	- **Learn specifically:** Why 14-D bimanual control amplifies synchronization errors and what cameras/observations are exposed on the tabletop rig.
	- **Done when:** You finish **Ex 1** (saved MP4 rollout) and **Ex 2** (printed camera/state/action schema).
- [ ] **Day 2 (~40 min) — ACT Algorithm & Eval Harness:** Watch [Train an ACT Policy for SO-101 with LeRobot](https://www.youtube.com/watch?v=-tkEMLOLEwo) (focus on observation formatting, action chunks, and success evaluation) and skim the method overview in [ACT / ALOHA Paper (arXiv:2304.13705)](https://arxiv.org/abs/2304.13705).
	- **Learn specifically:** Logging per-step metrics cleanly across multiple seeds and saving *failed* rollout videos to diagnose grasp misses vs handoff collisions.
	- **Done when:** You finish **Ex 3** (10-rollout benchmark script producing a summary + failure MP4s).

### Try it

- [ ] **Ex 1 (Run `aloha_sim`):** Install `aloha_sim` with `uv`, list all tabletop tasks, and step a scripted/keyboard demo while saving frames to video.

> [!check]- Solution — Ex 1
> ```bash
> export MUJOCO_GL=egl
> uv venv .venv-aloha && source .venv-aloha/bin/activate
> git clone --depth 1 https://github.com/google-deepmind/aloha_sim.git
> uv pip install -e aloha_sim imageio imageio-ffmpeg
> ```
> List tasks and record a short rollout video:
> ```python
> import imageio
> import numpy as np
> import aloha_sim
> from aloha_sim import task_suite
>
> print("Available tasks:", list(task_suite.TASKS.keys()) if hasattr(task_suite, "TASKS") else dir(task_suite))
>
> # Create a default bimanual tabletop task (adjust name if your clone lists a specific variant)
> env = task_suite.load_env("peg_insertion") if hasattr(task_suite, "load_env") else aloha_sim.load_env("peg_insertion")
> ts = env.reset()
> frames = []
>
> for step in range(150):
>     # Smooth sinusoidal test motion on left/right arms (14-D action)
>     a = np.zeros(14, dtype=np.float32)
>     a[0] = 0.25 * np.sin(0.05 * step)   # left waist
>     a[7] = -0.25 * np.sin(0.05 * step)  # right waist
>     ts = env.step(a)
>     # Grab the overhead RGB camera frame
>     img = next(v for k, v in ts.observation.items() if isinstance(v, np.ndarray) and v.ndim == 3)
>     frames.append(img)
>
> imageio.mimsave("aloha_demo.mp4", frames, fps=25)
> print(f"Saved aloha_demo.mp4 ({len(frames)} frames, frame shape={frames[0].shape})")
> ```
> **Expected output:** Prints the task list, runs 150 steps cleanly, and writes `aloha_demo.mp4` showing both arms sweeping symmetrically across the tabletop.

- [ ] **Ex 2 (Inspect Observations):** Print camera keys, image resolution, and the **14-D joint action vector** (6 joints + 1 gripper × 2 arms!).

> [!check]- Solution — Ex 2
> ```python
> import numpy as np
>
> ts = env.reset()
> print("=== OBSERVATION KEYS ===")
> for k, v in ts.observation.items():
>     if isinstance(v, dict):
>         for sk, sv in v.items():
>             print(f"  {k}/{sk:20s}: shape={np.shape(sv)} dtype={np.asarray(sv).dtype}")
>     else:
>         print(f"  {k:24s}: shape={np.shape(v)} dtype={np.asarray(v).dtype}")
>
> act_spec = env.action_spec()
> print("\n=== 14-D ACTION SPEC ===")
> print("Shape:", act_spec.shape, "dtype:", act_spec.dtype)
> print("Min:  ", np.round(act_spec.minimum, 3))
> print("Max:  ", np.round(act_spec.maximum, 3))
> labels = [
>     "L_waist", "L_shoulder", "L_elbow", "L_forearm_roll", "L_wrist_angle", "L_wrist_rotate", "L_gripper",
>     "R_waist", "R_shoulder", "R_elbow", "R_forearm_roll", "R_wrist_angle", "R_wrist_rotate", "R_gripper",
> ]
> for i, name in enumerate(labels):
>     print(f"  [{i:2d}] {name:16s} range=[{act_spec.minimum[i]:6.2f}, {act_spec.maximum[i]:6.2f}]")
> ```
> **Expected output:** Multi-view RGB images (typically `480×640×3 uint8` for overhead + left/right wrist cameras) and the exact 14-D action vector split cleanly into indices `[0..6]` (left arm + gripper) and `[7..13]` (right arm + gripper).

- [ ] **Ex 3 (Benchmark Script):** Write a clean evaluation loop that runs 10 rollouts, logs per-step stats + success rate, and saves failed rollout MP4s for inspection.

> [!check]- Solution — Ex 3
> ```python
> import os, time
> import imageio
> import numpy as np
>
> def benchmark_policy(env, policy_fn, n_episodes=10, max_steps=400, fail_dir="failed_rollouts"):
>     os.makedirs(fail_dir, exist_ok=True)
>     successes, total_rewards, step_ms_all = 0, [], []
>
>     for ep in range(n_episodes):
>         ts = env.reset()
>         frames, ep_ret = [], 0.0
>         ep_success = False
>         for step in range(max_steps):
>             t0 = time.perf_counter()
>             action = policy_fn(ts.observation, step)
>             ts = env.step(action)
>             step_ms_all.append((time.perf_counter() - t0) * 1000.0)
>             ep_ret += float(ts.reward or 0.0)
>             if ts.reward is not None and ts.reward >= 1.0:
>                 ep_success = True
>             img = next(v for k, v in ts.observation.items() if isinstance(v, np.ndarray) and v.ndim == 3)
>             frames.append(img)
>             if ts.last():
>                 break
>
>         successes += int(ep_success)
>         total_rewards.append(ep_ret)
>         status = "PASS" if ep_success else "FAIL"
>         print(f"ep={ep:2d} | {status} | steps={len(frames):3d} | return={ep_ret:6.2f}")
>         if not ep_success:
>             out = os.path.join(fail_dir, f"fail_ep{ep:02d}.mp4")
>             imageio.mimsave(out, frames, fps=25)
>             print(f"   ↳ saved failure video: {out}")
>
>     print("\n=== BENCHMARK SUMMARY ===")
>     print(f"Success rate:  {successes}/{n_episodes} ({100.0 * successes / n_episodes:.1f}%)")
>     print(f"Mean return:   {np.mean(total_rewards):.2f} ± {np.std(total_rewards):.2f}")
>     print(f"Mean step ms:  {np.mean(step_ms_all):.2f} ms ({1000.0 / np.mean(step_ms_all):.1f} Hz)")
>
> # Baseline smoke test with zero-action policy (swap in your ACT policy!)
> benchmark_policy(env, lambda obs, s: np.zeros(14, dtype=np.float32))
> ```
> **Expected output:** Logs all 10 rollouts, prints success rate / mean return / step Hz, and writes `failed_rollouts/fail_epXX.mp4` for every unsuccessful episode so you can visually triage failures fast.

---

← [[MuJoCo Playground]]  |  **Next:** [[ACT & Diffusion Policy]] — Bootstrap complex manipulation from demonstrations instead of brittle rewards.
