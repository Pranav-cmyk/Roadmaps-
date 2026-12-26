# SO-ARM100 & SO-101 (`TheRobotStudio/SO-ARM100`)

> **Recommended FIRST Real-Hardware Build (~$120).** X post #06 — plugs straight into **`lerobot`**, **`mujoco_playground`**, and **`robotics-antigravity-plugin`**.

### Why Arm First, Humanoid Second

A desk-bolted arm **never falls and shatters \$500 of legs** while debugging policies. Master calibration, teleop, 50-demo recording, and ACT/SmolVLA deployment on **SO-101** first.

**Read / clone:** [SO-ARM100 / SO-101 (`TheRobotStudio/SO-ARM100`)](https://github.com/TheRobotStudio/SO-ARM100) · [LeRobot SO-101 Setup Guide](https://huggingface.co/docs/lerobot/en/so101)

### Daily milestones

- [ ] **Day 1 (~45 min) — Hardware & Tolerances:** [SO-101 Assembly](https://www.youtube.com/watch?v=mFnJjWp-K-A) + BOM/STLs in [`TheRobotStudio/SO-ARM100`](https://github.com/TheRobotStudio/SO-ARM100). *Focus:* Feetech `STS3215` daisy-chaining, leader vs follower ratios, strain relief. *Done:* map all 6 servo IDs & PSU differences.
- [ ] **Day 2 (~40 min) — Calibration & Teleop:** [LeRobot SO-101 Guide](https://huggingface.co/docs/lerobot/en/so101) + [No-Code LeRobot + SO-101](https://www.youtube.com/watch?v=7tGT8hqRSAo). *Focus:* `lerobot-find-port`/`setup-motors`/`calibrate` JSONs under `~/.cache/huggingface/lerobot/calibration/`. *Done:* **Ex 1** commands staged; ready to fix `chmod 666`, `--robot.id`, mirrored joints.
- [ ] **Day 3 (~50 min) — Record → ACT → Deploy:** [SO-101 + LeRobot + ACT + SmolVLA](https://www.youtube.com/watch?v=Q4p03s60MQQ). *Focus:* matching camera names/res, FPS cadence report, ACT chunks vs `aloha_sim`. *Done:* **Ex 2** command sheet & 20-trial eval protocol ready.

### Try it — When Funded

- [ ] **Ex 1 (Print/Order + Calibrate):** Assemble leader + follower arms and calibrate zero positions/limits in LeRobot.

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

- [ ] **Ex 2 (First Real Policy):** Record 50 demos picking up a cube, train **ACT** on your LOQ/Colab, deploy, measure real success rate, and compare vs your Stage 4 `aloha_sim` results!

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

---

← [[Strength & Materials for Robots]]  |  **Next:** [[Humanoid From Scratch Blueprint]] — Scale your proven pipeline into the full bipedal humanoid blueprint.
