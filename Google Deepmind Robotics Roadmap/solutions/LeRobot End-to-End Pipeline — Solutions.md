# LeRobot End-to-End Pipeline — Solutions
*Back to note: [[LeRobot End-to-End Pipeline]] · Rule: spend 30 min first, then close this file and rewrite from memory.*

## Solution — Ex 1

> [!check]- Solution — Ex 1
> - **Unit 0 (Setup):** Repo cloned, `torch.cuda.is_available() == True`, HF Hub accessible.
> - **Unit 1 (Datasets):** `observation.images.*`, `observation.state`, `action`; Parquet + MP4 sharding; `delta_timestamps` for chunks.
> - **Unit 2 (IL):** BC drift, ACT/Diffusion fixes, `pc_success` and avg return eval.


## Solution — Ex 2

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


## Solution — Ex 3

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

