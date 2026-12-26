# SO-ARM100 & SO-101 (`TheRobotStudio/SO-ARM100`)

> **Recommended FIRST Real-Hardware Build (~$120)** once you have budget! Straight from your X post (#06) — plugs directly into **`lerobot`**, **`mujoco_playground`**, and **`robotics-antigravity-plugin`**!

### Why Arm First, Humanoid Second

An arm sits bolted to a desk — it **never falls down and shatters \$500 of legs** while you debug Python policies! Master calibration, leader-follower teleoperation, recording 50 demos, and real-world ACT/SmolVLA deployment on **SO-101** first.

**Read / clone:** [SO-ARM100 / SO-101 (`TheRobotStudio/SO-ARM100`)](https://github.com/TheRobotStudio/SO-ARM100) · [LeRobot SO-101 Setup Guide](https://huggingface.co/docs/lerobot/en/so101)

### Daily milestones

- [ ] **Day 1 (~45 min) — Hardware & Tolerance Audit:** Watch [SO-101 Full Assembly](https://www.youtube.com/watch?v=mFnJjWp-K-A) and browse the BOM/print list in [`TheRobotStudio/SO-ARM100`](https://github.com/TheRobotStudio/SO-ARM100).
	- **Learn specifically:** Feetech `STS3215` serial bus daisy-chaining, leader vs follower motor gear ratios, cable routing strain relief, and print tolerances before ordering parts.
	- **Done when:** You can map all 6 servo IDs (base through gripper) and know why power supplies differ between leader and follower arms.
- [ ] **Day 2 (~40 min) — Calibration & Teleop Setup:** Read the calibration/teleop sections of the [LeRobot SO-101 Setup Guide](https://huggingface.co/docs/lerobot/en/so101) and watch [No-Code LeRobot + SO-101](https://www.youtube.com/watch?v=7tGT8hqRSAo).
	- **Learn specifically:** How `lerobot-find-port`, `lerobot-setup-motors`, and `lerobot-calibrate` write homing offsets & min/max JSON files under `~/.cache/huggingface/lerobot/calibration/`.
	- **Done when:** You have **Ex 1**'s exact commands staged and know how to diagnose USB permissions (`chmod 666`), wrong `--robot.id`, and mirrored-joint inversions.
- [ ] **Day 3 (~50 min) — Dataset Recording → ACT → Deployment:** Watch [SO-101 + LeRobot + ACT + SmolVLA Full Pipeline](https://www.youtube.com/watch?v=Q4p03s60MQQ).
	- **Learn specifically:** Keeping consistent camera naming/resolution between `lerobot-record` and `lerobot-rollout`, reading the FPS cadence report, training ACT action chunks, and comparing real success rate against `aloha_sim`.
	- **Done when:** You have **Ex 2**'s complete end-to-end command sheet and 20-trial evaluation protocol ready to run on your first funded weekend.

### Try it — When Funded

- [ ] **Ex 1 (Print/Order + Calibrate):** Assemble leader + follower arms and calibrate zero positions/limits in LeRobot.

> [!check]- Solution — Ex 1
> **1. Find serial ports & grant Linux permissions (plug one USB cable at a time):**
> ```bash
> lerobot-find-port
> # Example output: follower=/dev/ttyACM0, leader=/dev/ttyACM1
> sudo chmod 666 /dev/ttyACM0 /dev/ttyACM1
> # Permanent fix: sudo usermod -aG dialout $USER  (then log out & back in)
> ```
>
> **2. Assign motor IDs & baudrates (skip ONLY if your kit arrived pre-configured):**
> Plug **one servo at a time** into the controller board as prompted by the CLI (`gripper` → `wrist_roll` → ... → `shoulder_pan`):
> ```bash
> lerobot-setup-motors --robot.type=so101_follower --robot.port=/dev/ttyACM0
> lerobot-setup-motors --teleop.type=so101_leader  --teleop.port=/dev/ttyACM1
> ```
>
> **3. Calibrate zero/mid position + full range of motion (run for BOTH arms):**
> ```bash
> # Follower arm
> lerobot-calibrate \
>   --robot.type=so101_follower \
>   --robot.port=/dev/ttyACM0 \
>   --robot.id=my_so101_follower
>
> # Leader arm
> lerobot-calibrate \
>   --teleop.type=so101_leader \
>   --teleop.port=/dev/ttyACM1 \
>   --teleop.id=my_so101_leader
> ```
> At each prompt: (a) place **every joint at the middle of its physical range** → press `Enter` (records homing offsets); (b) smoothly sweep **every joint to both hard limits** → press `Enter` (records min/max limits). Calibration JSONs are saved under `~/.cache/huggingface/lerobot/calibration/`. Always reuse the **exact same `--robot.id` / `--teleop.id`** in every later command!
>
> **4. Verify with live teleoperation (no cameras yet):**
> ```bash
> lerobot-teleoperate \
>   --robot.type=so101_follower --robot.port=/dev/ttyACM0 --robot.id=my_so101_follower \
>   --teleop.type=so101_leader  --teleop.port=/dev/ttyACM1 --teleop.id=my_so101_leader
> ```
> Move the leader slowly — **PASS:** follower mirrors every joint smoothly with zero buzz, jump, or opposite direction!

- [ ] **Ex 2 (First Real Policy):** Record 50 demos picking up a cube, train **ACT** on your LOQ/Colab, deploy, measure real success rate, and compare vs your Stage 4 `aloha_sim` results!

> [!check]- Solution — Ex 2
> **1. Record 50 clean pick-and-place episodes (2 cameras: `top` + `wrist`):**
> ```bash
> export HF_USER=<your_hf_username>
> lerobot-record \
>   --robot.type=so101_follower --robot.port=/dev/ttyACM0 --robot.id=my_so101_follower \
>   --robot.cameras="{ top: {type: opencv, index_or_path: 0, width: 640, height: 480, fps: 30}, wrist: {type: opencv, index_or_path: 2, width: 640, height: 480, fps: 30} }" \
>   --teleop.type=so101_leader --teleop.port=/dev/ttyACM1 --teleop.id=my_so101_leader \
>   --display_data=true \
>   --dataset.repo_id=${HF_USER}/so101_cube_pick \
>   --dataset.num_episodes=50 \
>   --dataset.episode_time_s=30 \
>   --dataset.reset_time_s=10 \
>   --dataset.single_task="Pick up the cube and place it in the target zone"
> # Add --dataset.push_to_hub=False to keep data strictly local.
> # Keys: → / n = next episode | ← / r = redo bad episode | ESC / q = stop & save
> ```
> **Critical checks:** (a) Read the **cadence report** after recording — if actual FPS `< 28 Hz` vs `30 Hz` target, lower resolution or fps because timestamps come from frame index! (b) Randomize the cube's starting position across the whole workspace across the 50 demos (avoid memorizing one spot!).
>
> **2. Train ACT policy (note the timestamped repo ID created by `lerobot-record`, or pass `--dataset.no_stamp=true` above):**
> ```bash
> lerobot-train \
>   --dataset.repo_id=${HF_USER}/so101_cube_pick_YYYYMMDD_HHMMSS \
>   --policy.type=act \
>   --output_dir=outputs/train/act_so101_cube \
>   --job_name=act_so101_cube \
>   --policy.device=cuda \
>   --steps=100000 \
>   --batch_size=8 \
>   --save_freq=20000
> ```
>
> **3. Deploy & evaluate (20 scored trials, same exact camera names/resolution!):**
> ```bash
> lerobot-rollout \
>   --robot.type=so101_follower --robot.port=/dev/ttyACM0 --robot.id=my_so101_follower \
>   --robot.cameras="{ top: {type: opencv, index_or_path: 0, width: 640, height: 480, fps: 30}, wrist: {type: opencv, index_or_path: 2, width: 640, height: 480, fps: 30} }" \
>   --policy.path=outputs/train/act_so101_cube/checkpoints/last/pretrained_model \
>   --strategy.type=episodic \
>   --dataset.repo_id=${HF_USER}/rollout_act_so101_cube \
>   --dataset.num_episodes=20 \
>   --dataset.single_task="Pick up the cube and place it in the target zone"
> ```
>
> **4. Real-vs-Sim (`aloha_sim`) Scoreboard Template:**
>
> | Metric | `aloha_sim` (Stage 4) | Real `SO-101` (20 trials) | Likely Gap Cause |
> |---|---|---|---|
> | Pick-and-place success % | `___ / 20` | `___ / 20` | Lighting shift, gripper slip, backlash |
> | Mean episode time (s) | `___ s` | `___ s` | Real camera latency / lower control FPS |
> | Failure mode #1 | e.g. missed grasp | e.g. cube knocks out of jaws | Add 15–20 demos covering edge angles |
>
> *(Expect a `10–25%` drop on the very first real run — fix camera glare, clamp the base rigidly to the table, and collect `10–20` recovery demos around your #1 failure mode to jump rapidly past `80%+`!)*

---

← [[Strength & Materials for Robots]]  |  **Next:** [[Humanoid From Scratch Blueprint]] — Scale your proven pipeline into the full bipedal humanoid blueprint.
