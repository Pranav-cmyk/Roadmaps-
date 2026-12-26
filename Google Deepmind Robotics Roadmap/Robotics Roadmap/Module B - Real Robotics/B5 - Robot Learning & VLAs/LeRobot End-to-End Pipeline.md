# LeRobot Pipeline (`huggingface/lerobot`)

Straight from your X post (#18)! **LeRobot** is the Hugging Face of robotics — one clean PyTorch library to **load public datasets, train ACT / Diffusion / SmolVLA policies, evaluate in sim, and deploy on SO-101** once you buy hardware!

### One Pipeline, Many Policies

In LeRobot, swapping from **ACT** to **Diffusion Policy** to **SmolVLA** uses the *exact same* `LeRobotDataset` format (`observation.images.*`, `observation.state`, `action`) — letting you run fair apples-to-apples science experiments!

**Read / clone:** [LeRobot (`huggingface/lerobot`)](https://github.com/huggingface/lerobot) · [LeRobot Docs](https://huggingface.co/docs/lerobot/en/index) · [Hugging Face Robotics Course (Free, No Hardware Needed!)](https://huggingface.co/learn/robotics-course/en/unit0/1) · [LeRobot Compute & Hardware Guide](https://huggingface.co/docs/lerobot/en/index)

### Daily milestones

- [ ] **Day 1 (~40 min) — Course Units 0–2 & Dataset Format:** Work through Units 0–2 of the [Hugging Face Robotics Course](https://huggingface.co/learn/robotics-course/en/unit0/1) alongside the [LeRobot Docs](https://huggingface.co/docs/lerobot/en/index) and [LeRobot (`huggingface/lerobot`)](https://github.com/huggingface/lerobot).
	- **Learn specifically:** How `LeRobotDataset` aligns video frames, `observation.state`, and `action` tensors by `timestamp` and `episode_index`, plus VRAM expectations in the [LeRobot Compute & Hardware Guide](https://huggingface.co/docs/lerobot/en/index).
	- **Done when:** You finish **Ex 1** and log 1 episode into Rerun in **Ex 2**.
- [ ] **Day 2 (~45 min) — End-to-End ACT & SmolVLA Pipeline:** Watch [Running AI Robotics Experiments at Home with LeRobot](https://www.youtube.com/watch?v=DeBLc2D6bvg) and [SO-101 + LeRobot + ACT + SmolVLA Full Pipeline](https://www.youtube.com/watch?v=Q4p03s60MQQ) (focus on eval metrics & failure triage).
	- **Learn specifically:** Swapping policies without touching data loaders, running fixed-seed sim evaluation rollouts, and changing *one* hypothesis per experiment.
	- **Done when:** You launch your **Ex 3** baseline vs single-change ablation experiment.
- [ ] **Day 3 (~25 min) — No-Code & Lab Ecosystem Check:** Skim [No-Code LeRobot + SO-101](https://www.youtube.com/watch?v=7tGT8hqRSAo) and [Introducing LeLab](https://www.youtube.com/watch?v=VqyKUuW9V1g).
	- **Learn specifically:** What GUI/teleop tools exist once you later add an SO-101 arm so you don't reinvent recording scripts from scratch.
	- **Done when:** Your **Ex 3** comparison table (baseline vs ablation success rate + failure notes) is saved in your portfolio repo.

### Try it — Portfolio Stage 4

- [ ] **Ex 1 (Start HF Robotics Course):** Complete Unit 0–2 of Hugging Face's free Robotics Course.

> [!check]- Solution — Ex 1
> Quick completion checklist for Units 0–2 (check off each concept once you can explain it in 1–2 sentences):
> - **Unit 0 (Setup & Overview):** LeRobot repo cloned, Python/PyTorch/CUDA environment verified (`torch.cuda.is_available() == True` on LOQ/Colab), and Hugging Face Hub access working.
> - **Unit 1 (Dataset Fundamentals):** Can explain the 3 core keys (`observation.images.*`, `observation.state`, `action`), Parquet metadata + MP4 video sharding, and how `delta_timestamps` loads action chunks.
> - **Unit 2 (Imitation Learning):** Understand why BC suffers compounding drift, how ACT/Diffusion mitigate it, and how sim evaluation measures `pc_success` and average return.

- [ ] **Ex 2 (Inspect a Dataset):** Load a small sim dataset (like `lerobot/pusht` or `aloha_sim`) with `LeRobotDataset` and log 1 episode of camera video + action plots in **Rerun**!

> [!check]- Solution — Ex 2
> ```bash
> pip install "lerobot[pusht]" rerun-sdk
> ```
> ```python
> import numpy as np
> import rerun as rr
> from lerobot.datasets.lerobot_dataset import LeRobotDataset
>
> ds = LeRobotDataset("lerobot/pusht")
> print(f"Episodes: {ds.num_episodes} | Frames: {ds.num_frames} | FPS: {ds.fps}")
> print("Keys:", list(ds[0].keys()))
>
> rr.init("lerobot_pusht_ep0", spawn=True)
> for i in range(len(ds)):
>     sample = ds[i]
>     if int(sample["episode_index"]) != 0:
>         break
>     rr.set_time_sequence("frame", int(sample["frame_index"]))
>     # Convert CHW float [0,1] -> HWC uint8 [0,255]
>     img = (sample["observation.image"].permute(1, 2, 0).numpy() * 255).clip(0, 255).astype(np.uint8)
>     rr.log("camera/top", rr.Image(img))
>     act = sample["action"].numpy()
>     st = sample["observation.state"].numpy()
>     rr.log("action/x", rr.Scalars(float(act[0])))
>     rr.log("action/y", rr.Scalars(float(act[1])))
>     rr.log("state/agent_x", rr.Scalars(float(st[0])))
>     rr.log("state/agent_y", rr.Scalars(float(st[1])))
> print("Logged episode 0 to Rerun!")
> ```
> **Expected output:** Rerun viewer opens with synchronized PushT video frames alongside `action/x, y` and `state/agent_x, y` curves so you can scrub frame-by-frame through contact events.

- [ ] **Ex 3 (Train & Beat Baseline):** Train **ACT** (local RTX 4060 or Colab), evaluate 20 sim rollouts, record failure videos, and try ONE hypothesis to improve success rate (more demos, longer training, or image augmentation)!

> [!check]- Solution — Ex 3
> ```bash
> # 1) Baseline ACT training (20k steps)
> lerobot-train \
>   --dataset.repo_id=lerobot/pusht \
>   --policy.type=act \
>   --policy.device=cuda \
>   --steps=20000 \
>   --batch_size=32 \
>   --output_dir=outputs/act_baseline
>
> # 2) Evaluate 20 rollouts & save videos of failures/rollouts
> lerobot-eval \
>   --policy.path=outputs/act_baseline/checkpoints/last/pretrained_model \
>   --env.type=pusht \
>   --eval.n_episodes=20 \
>   --output_dir=outputs/eval_baseline
>
> # 3) Single-variable hypothesis test (e.g., 2.5x longer training = 50k steps)
> lerobot-train \
>   --dataset.repo_id=lerobot/pusht \
>   --policy.type=act \
>   --policy.device=cuda \
>   --steps=50000 \
>   --batch_size=32 \
>   --output_dir=outputs/act_50k
>
> lerobot-eval \
>   --policy.path=outputs/act_50k/checkpoints/last/pretrained_model \
>   --env.type=pusht \
>   --eval.n_episodes=20 \
>   --output_dir=outputs/eval_50k
> ```
> **Portfolio tracking table (fill from `eval_info.json`):**
>
> | Run | Change vs Baseline | Success Rate (20 eps) | Avg Sum Reward | Top Failure Mode |
> |---|---|---|---|---|
> | `act_baseline` | 20k steps, default config | `_ / 20` | `_` | e.g., T-block overshoot |
> | `act_50k` | 50k steps (same seed/data) | `_ / 20` | `_` | compare against baseline! |

---

← [[Open X-Embodiment Dataset]]  |  **Next:** [[Gemini Robotics SDK & Frontier VLAs]] — Close the loop with generalist Vision-Language-Action and embodied reasoning models.
