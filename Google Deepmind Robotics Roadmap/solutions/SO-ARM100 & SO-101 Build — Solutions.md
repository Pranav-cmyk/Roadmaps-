# SO-ARM100 & SO-101 Build — Solutions
*Back to note: [[SO-ARM100 & SO-101 Build]] · Rule: spend 30 min first, then close this file and rewrite from memory.*

## Solution — Ex 1

> [!check]- Solution — Ex 1
> **1. Ports & permissions (plug one USB at a time):**
> ```bash
> lerobot-find-port # e.g. follower=/dev/ttyACM0, leader=/dev/ttyACM1
> sudo chmod 666 /dev/ttyACM0 /dev/ttyACM1
> # Permanent: sudo usermod -aG dialout $USER (re-login)
> ```
> **2. Motor IDs & baudrates (skip if pre-configured; plug 1 servo at a time):**
> ```bash
> lerobot-setup-motors --robot.type=so101_follower --robot.port=/dev/ttyACM0
> lerobot-setup-motors --teleop.type=so101_leader  --teleop.port=/dev/ttyACM1
> ```
> **3. Calibrate mid-range + hard limits (saves JSON to `~/.cache/huggingface/lerobot/calibration/`; reuse exact `--robot.id`/`--teleop.id`):**
> ```bash
> lerobot-calibrate --robot.type=so101_follower --robot.port=/dev/ttyACM0 --robot.id=my_so101_follower
> lerobot-calibrate --teleop.type=so101_leader  --teleop.port=/dev/ttyACM1 --teleop.id=my_so101_leader
> ```
> **4. Verify teleop (no cameras):**
> ```bash
> lerobot-teleoperate \
>   --robot.type=so101_follower --robot.port=/dev/ttyACM0 --robot.id=my_so101_follower \
>   --teleop.type=so101_leader  --teleop.port=/dev/ttyACM1 --teleop.id=my_so101_leader
> ```
> **PASS:** follower mirrors leader smoothly with zero buzz, jumps, or inverted joints.


## Solution — Ex 2

> [!check]- Solution — Ex 2
> **1. Record 50 demos (`top` + `wrist`; randomize cube start; check FPS `≥28 Hz`; add `--dataset.push_to_hub=False` for local-only; keys `→/n` next, `←/r` redo, `ESC/q` save):**
> ```bash
> export HF_USER=<your_hf_username>
> lerobot-record \
>   --robot.type=so101_follower --robot.port=/dev/ttyACM0 --robot.id=my_so101_follower \
>   --robot.cameras="{ top: {type: opencv, index_or_path: 0, width: 640, height: 480, fps: 30}, wrist: {type: opencv, index_or_path: 2, width: 640, height: 480, fps: 30} }" \
>   --teleop.type=so101_leader --teleop.port=/dev/ttyACM1 --teleop.id=my_so101_leader \
>   --display_data=true --dataset.repo_id=${HF_USER}/so101_cube_pick \
>   --dataset.num_episodes=50 --dataset.episode_time_s=30 --dataset.reset_time_s=10 \
>   --dataset.single_task="Pick up the cube and place it in the target zone"
> ```
> **2. Train ACT (use timestamped repo ID or pass `--dataset.no_stamp=true`):**
> ```bash
> lerobot-train \
>   --dataset.repo_id=${HF_USER}/so101_cube_pick_YYYYMMDD_HHMMSS \
>   --policy.type=act --output_dir=outputs/train/act_so101_cube \
>   --job_name=act_so101_cube --policy.device=cuda \
>   --steps=100000 --batch_size=8 --save_freq=20000
> ```
> **3. Deploy & evaluate (20 trials, exact same camera names/res):**
> ```bash
> lerobot-rollout \
>   --robot.type=so101_follower --robot.port=/dev/ttyACM0 --robot.id=my_so101_follower \
>   --robot.cameras="{ top: {type: opencv, index_or_path: 0, width: 640, height: 480, fps: 30}, wrist: {type: opencv, index_or_path: 2, width: 640, height: 480, fps: 30} }" \
>   --policy.path=outputs/train/act_so101_cube/checkpoints/last/pretrained_model \
>   --strategy.type=episodic --dataset.repo_id=${HF_USER}/rollout_act_so101_cube \
>   --dataset.num_episodes=20 --dataset.single_task="Pick up the cube and place it in the target zone"
> ```
> **4. Scoreboard:**
>
> | Metric | `aloha_sim` (Stage 4) | Real `SO-101` (20) | Likely Gap |
> |---|---|---|---|
> | Success % | `___ / 20` | `___ / 20` | Glare, slip, backlash |
> | Mean time (s) | `___ s` | `___ s` | Camera latency / FPS |
> | Failure #1 | missed grasp | cube pops out | Add 15–20 edge-case demos |
>
> *(First real run typically drops `10–25%`; clamp base, cut glare, add `10–20` recovery demos to pass `80%+`.)*

