# SO-ARM100 & SO-101 (`TheRobotStudio/SO-ARM100`)

*1-Week Module · Module C2 — Mechanical CAD & Humanoid · Goal: Assemble, calibrate, record 50 demos, and deploy your first real-world `ACT` policy on a ~$120 desktop robot arm.*

---

## 1. Introduction

This module covers your recommended first real-world robot arm build (~$120) — walking through assembly, servo ID setup, calibration, 50-demo recording, and deploying an AI policy (`ACT` / `SmolVLA`) via `lerobot`.

> **Recommended FIRST Real-Hardware Build (~$120).** X post #06 — plugs straight into **`lerobot`**, **`mujoco_playground`**, and **`robotics-antigravity-plugin`**.

A desk-bolted arm **never falls and shatters \$500 of legs** while debugging policies. Master calibration, teleop (live hand-steering), 50-demo recording, and ACT/SmolVLA (vision-language-action) deployment on **SO-101** first.

**How this builds toward Sim → Humanoid:** SO-101 lets you close the entire real-world robotics loop—hardware bring-up → teleop dataset → training → rollout evaluation—for ~$120 on a desk before scaling those exact same habits to a full bipedal humanoid.

---

## 2. Quickstart — Jump Straight to What We're Building

Once your two USB arms are plugged in, this 3-command sequence finds the ports, calibrates both arms, and starts live leader → follower teleoperation:

```bash
lerobot-find-port
lerobot-calibrate --robot.type=so101_follower --robot.port=/dev/ttyACM0 --robot.id=my_so101_follower
lerobot-teleoperate --robot.type=so101_follower --robot.port=/dev/ttyACM0 --robot.id=my_so101_follower \
  --teleop.type=so101_leader --teleop.port=/dev/ttyACM1 --teleop.id=my_so101_leader
```

*Expected output:* The motorized follower arm mirrors your hand-guided leader arm smoothly with zero buzzing, jumps, or inverted joints.

---

## 3. Daily Milestones (1-Week Module)

**Read / clone:** [SO-ARM100 / SO-101 (`TheRobotStudio/SO-ARM100`)](https://github.com/TheRobotStudio/SO-ARM100) · [LeRobot SO-101 Setup Guide](https://huggingface.co/docs/lerobot/en/so101)

#### Day 1 (~45 min) — Hardware & Tolerances

- [ ] Watch [SO-101 Assembly](https://www.youtube.com/watch?v=mFnJjWp-K-A) + inspect BOM/STLs (parts list & 3D print files) in [`TheRobotStudio/SO-ARM100`](https://github.com/TheRobotStudio/SO-ARM100).
- [ ] *Focus:* Feetech `STS3215` daisy-chaining, leader vs follower ratios, strain relief.
- [ ] *Done:* map all 6 servo IDs & PSU (power supply) differences.

> **Why it matters:** Assigning the wrong servo ID or plugging in the wrong power supply can twist joints into hard stops on power-up.

#### Day 2 (~40 min) — Calibration & Teleop

- [ ] Read [LeRobot SO-101 Guide](https://huggingface.co/docs/lerobot/en/so101) + watch [No-Code LeRobot + SO-101](https://www.youtube.com/watch?v=7tGT8hqRSAo).
- [ ] *Focus:* `lerobot-find-port`/`setup-motors`/`calibrate` JSONs under `~/.cache/huggingface/lerobot/calibration/`.
- [ ] *Done:* **Ex 1** commands staged; ready to fix `chmod 666`, `--robot.id`, mirrored joints.

> **Why it matters:** Clean calibration ensures the follower mirrors your exact hand angles with zero buzzing or inverted joints.

**Try it:**

- [ ] **Ex 1 (Print/Order + Calibrate):** Assemble leader (hand controller) + follower (motorized) arms and calibrate zero positions/limits in LeRobot.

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

#### Day 3 (~50 min) — Record → ACT → Deploy

- [ ] Watch [SO-101 + LeRobot + ACT + SmolVLA](https://www.youtube.com/watch?v=Q4p03s60MQQ).
- [ ] *Focus:* matching camera names/res, FPS (frames per second) cadence report, ACT chunks vs `aloha_sim`.
- [ ] *Done:* **Ex 2** command sheet & 20-trial eval protocol ready.

> **Why it matters:** Mismatched camera names or low frame rates are the #1 reason trained policies work in simulation yet fumble on the real desk.

**Try it:**

- [ ] **Ex 2 (First Real Policy):** Record 50 demos picking up a cube, train **ACT** (Action Chunking with Transformers) on your LOQ/Colab, deploy, measure real success rate, and compare vs your Stage 4 `aloha_sim` results!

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

## 4. Key Terms Used

| Term / Symbol | Plain-English meaning |
|---|---|
| `SO-ARM100` / `SO-101` | Open-source ~$120 3D-printed desk robot arm (leader + follower pair) |
| `Leader` / `Follower` | Hand-guided controller arm (leader) that teaches the motorized arm (follower) |
| `lerobot` | Hugging Face open-source library for recording demos, training, & running robot AI |
| `ACT` | Action Chunking with Transformers — policy predicting smooth multi-step motions |
| `SmolVLA` / `VLA` | Compact Vision-Language-Action model turning camera frames + text into motor moves |
| `Teleop` | Teleoperation — steering the robot live with your hand to collect training demos |
| `STS3215` | Feetech smart serial bus servo used in SO-101 joints |
| `Daisy-chaining` | Plugging servos end-to-end along one shared cable instead of individual wires |
| `ID` / `Baudrate` | Unique joint address (`1–6`) and serial data speed |
| `PSU` | Power Supply Unit (leader and follower use different voltage/current supplies) |
| `BOM` / `STL` | Bill of Materials (parts list) / 3D-printable mesh files |
| `Strain relief` | Clamping cables so tugs don't snap fragile servo plugs |
| `/dev/ttyACM0` | Linux USB-serial device file representing one plugged-in arm |
| `chmod 666` / `dialout` | Quick vs permanent Linux permission allowing access to USB-serial ports |
| `FPS` (`Hz`) | Frames Per Second (camera rate; `≥28 Hz` prevents choppy policies) |
| `JSON` | Simple text file saving each arm's calibrated zero angle and limits |
| `cuda` | NVIDIA GPU acceleration mode for fast model training |
| `Checkpoint` | Saved trained model snapshot (`last` = final training step) |
| `aloha_sim` | Simulated two-arm manipulation benchmark from Stage 4 |
| `Backlash` | Tiny gear slop causing slight play when changing direction |
| `LOQ` / `Colab` | Your local laptop GPU / Google Colab cloud GPU |

---

## 5. Next Module

← [[Strength & Materials for Robots]]  |  **Next:** [[Humanoid From Scratch Blueprint]] — Scale your proven pipeline into the full bipedal humanoid blueprint.
