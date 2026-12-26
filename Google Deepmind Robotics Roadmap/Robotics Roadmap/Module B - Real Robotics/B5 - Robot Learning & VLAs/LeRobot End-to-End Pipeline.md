# LeRobot Pipeline (`huggingface/lerobot`)

One PyTorch library to **load public datasets, train ACT / Diffusion / SmolVLA, evaluate in sim, and deploy on SO-101**.

### One Pipeline, Many Policies

ACT, Diffusion Policy, and SmolVLA all share the same `LeRobotDataset` schema (`observation.images.*`, `observation.state`, `action`) for apples-to-apples experiments.

**Read / clone:** [LeRobot (`huggingface/lerobot`)](https://github.com/huggingface/lerobot) · [LeRobot Docs](https://huggingface.co/docs/lerobot/en/index) · [Hugging Face Robotics Course (Free, No Hardware Needed!)](https://huggingface.co/learn/robotics-course/en/unit0/1) · [LeRobot Compute & Hardware Guide](https://huggingface.co/docs/lerobot/en/index)

### Daily milestones

- [ ] **Day 1 (~40 min) — Course Units 0–2 & Dataset:** [HF Robotics Course](https://huggingface.co/learn/robotics-course/en/unit0/1) (Units 0–2), [LeRobot Docs](https://huggingface.co/docs/lerobot/en/index), [huggingface/lerobot](https://github.com/huggingface/lerobot), [Compute Guide](https://huggingface.co/docs/lerobot/en/index). *Focus:* `timestamp`/`episode_index` alignment + VRAM needs. *Done:* **Ex 1** checklist + **Ex 2** ep 0 in Rerun.
- [ ] **Day 2 (~45 min) — ACT & SmolVLA Pipeline:** [AI Robotics at Home](https://www.youtube.com/watch?v=DeBLc2D6bvg), [SO-101 + LeRobot + ACT + SmolVLA](https://www.youtube.com/watch?v=Q4p03s60MQQ) (eval & failure triage). *Focus:* policy swapping, fixed-seed eval, single-hypothesis tests. *Done:* **Ex 3** baseline vs ablation launched.
- [ ] **Day 3 (~25 min) — Ecosystem Check:** [No-Code LeRobot + SO-101](https://www.youtube.com/watch?v=7tGT8hqRSAo), [Introducing LeLab](https://www.youtube.com/watch?v=VqyKUuW9V1g). *Focus:* GUI/teleop recording tools for future SO-101. *Done:* **Ex 3** comparison table saved.

### Try it — Portfolio Stage 4

- [ ] **Ex 1 (Start HF Robotics Course):** Complete Unit 0–2 of Hugging Face's free Robotics Course.

> [!check]- Solution — Ex 1
> - **Unit 0 (Setup):** Repo cloned, `torch.cuda.is_available() == True`, HF Hub accessible.
> - **Unit 1 (Datasets):** `observation.images.*`, `observation.state`, `action`; Parquet + MP4 sharding; `delta_timestamps` for chunks.
> - **Unit 2 (IL):** BC drift, ACT/Diffusion fixes, `pc_success` and avg return eval.

- [ ] **Ex 2 (Inspect a Dataset):** Load a small sim dataset (like `lerobot/pusht` or `aloha_sim`) with `LeRobotDataset` and log 1 episode of camera video + action plots in **Rerun**!

> [!check]- Solution — Ex 2
> ```bash
> pip install "lerobot[pusht]" rerun-sdk
> ```
> ```python
> import numpy as np, rerun as rr
> from lerobot.datasets.lerobot_dataset import LeRobotDataset
>
> ds = LeRobotDataset("lerobot/pusht")
> print(f"Episodes: {ds.num_episodes} | Frames: {ds.num_frames} | FPS: {ds.fps} | Keys: {list(ds[0].keys())}")
> rr.init("lerobot_pusht_ep0", spawn=True)
> for i in range(len(ds)):
>     s = ds[i]
>     if int(s["episode_index"]) != 0:
>         break
>     rr.set_time_sequence("frame", int(s["frame_index"]))
>     img = (s["observation.image"].permute(1, 2, 0).numpy() * 255).clip(0, 255).astype(np.uint8)
>     rr.log("camera/top", rr.Image(img))
>     act, st = s["action"].numpy(), s["observation.state"].numpy()
>     rr.log("action/x", rr.Scalars(float(act[0])))
>     rr.log("action/y", rr.Scalars(float(act[1])))
>     rr.log("state/agent_x", rr.Scalars(float(st[0])))
>     rr.log("state/agent_y", rr.Scalars(float(st[1])))
> print("Logged episode 0 to Rerun!")
> ```
> *Expected:* Rerun displays PushT frames synced with `action/x,y` and `state/agent_x,y`.

- [ ] **Ex 3 (Train & Beat Baseline):** Train **ACT** (local RTX 4060 or Colab), evaluate 20 sim rollouts, record failure videos, and try ONE hypothesis to improve success rate (more demos, longer training, or image augmentation)!

> [!check]- Solution — Ex 3
> ```bash
> lerobot-train --dataset.repo_id=lerobot/pusht --policy.type=act --policy.device=cuda \
>   --steps=20000 --batch_size=32 --output_dir=outputs/act_baseline
> lerobot-eval --policy.path=outputs/act_baseline/checkpoints/last/pretrained_model \
>   --env.type=pusht --eval.n_episodes=20 --output_dir=outputs/eval_baseline
>
> lerobot-train --dataset.repo_id=lerobot/pusht --policy.type=act --policy.device=cuda \
>   --steps=50000 --batch_size=32 --output_dir=outputs/act_50k
> lerobot-eval --policy.path=outputs/act_50k/checkpoints/last/pretrained_model \
>   --env.type=pusht --eval.n_episodes=20 --output_dir=outputs/eval_50k
> ```
> | Run | Change | Success (20 eps) | Avg Return | Top Failure |
> |---|---|---|---|---|
> | `act_baseline` | 20k steps | `_ / 20` | `_` | e.g. T-block overshoot |
> | `act_50k` | 50k steps (same seed/data) | `_ / 20` | `_` | compare! |

---

← [[Open X-Embodiment Dataset]]  |  **Next:** [[Gemini Robotics SDK & Frontier VLAs]] — Close the loop with generalist Vision-Language-Action and embodied reasoning models.
