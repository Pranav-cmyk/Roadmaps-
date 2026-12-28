# Isaac Lab — GPU RL on Isaac Sim

**Isaac Lab** is NVIDIA's open-source framework for training **reinforcement learning (RL)** policies — especially for walking **quadrupeds and humanoids** (Unitree G1, H1, ANYmal) — across hundreds or thousands of simulated robots at once on a single GPU.

### Terms used here

| Term / Symbol | Plain-English meaning |
|---|---|
| `RL` | **Reinforcement Learning** — training a robot by trial and error using reward scores |
| `PPO` / `rsl_rl` | **Proximal Policy Optimization** (`rsl_rl` is a fast PyTorch RL library that runs PPO for legged robots) |
| `Policy` | The trained neural network that reads sensors and outputs motor actions |
| `Episode` | One full trial run (e.g., walking until time runs out or the robot falls) |
| `Sim-to-real gap` | Differences between the clean simulator and messy real hardware (friction, lag, noise) |
| `DR` (Domain randomization) | Randomly changing physics like friction, mass, and pushes *every episode* so the policy learns to cope |
| `GPU` | Graphics Processing Unit — runs thousands of parallel physics calculations at once |
| `VRAM` | Video RAM — memory inside your GPU (RTX 4060 laptop has `8 GB`) |
| `--num_envs` | Number of parallel robot copies simulated at the same time |
| `Headless` | Running simulation with **no 3D viewer window** to save `VRAM` and train faster |
| `Manager` vs `Direct` workflow | `Manager` builds tasks from reusable plug-in blocks (events, rewards, obs); `Direct` puts everything in one custom Python file |
| `EventCfg` / `EventTerm` | Config block in Isaac Lab that schedules resets, friction swaps, and random pushes |
| `TensorBoard` | Web dashboard for plotting training curves like `Mean reward` over time |
| `Checkpoint (.pt)` | Saved PyTorch model weights file you can replay or resume later |
| `FPS` | Simulation steps (frames) per second across all parallel robots combined |
| `UV` (`uv`) | Ultra-fast Python package and virtual environment installer |
| `nvidia-smi` | Terminal command showing how much GPU memory (`VRAM`) is currently used |
| `MJCF` / `USD` / `OmniGraph` | MuJoCo robot XML (`MJCF`), NVIDIA 3D scene format (`USD`), and Isaac Sim's visual node graph (`OmniGraph`) |
| `RTX` / `LiDAR` | NVIDIA ray-traced lighting/cameras (`RTX`) and laser distance scanner (`LiDAR`) |

---

### Sim-to-Real Gap = Lies Your Simulator Tells

Fixed friction (`0.8`), zero motor lag, and clean sensors yield fragile policies (controllers) that face-plant in reality. **Domain randomization (`DR`)** varies friction (`0.3–1.2`), mass (`±20%`), delay, and pushes *every episode* so policies adapt robustly.

**Read / clone:** [NVIDIA Isaac Lab / Learning Path](https://www.nvidia.com/en-us/learn/learning-path/robotics/)

---

### Daily milestones

#### Day 1 (~40 min) — Fast Start & Install

- [ ] Watch [Isaac Lab 3.0 Tutorial](https://www.youtube.com/watch?v=bMsU9jtkGeA), [UV Setup](https://www.youtube.com/watch?v=sKH-3jV8YaM), and skim [NVIDIA Isaac Lab / Learning Path](https://www.nvidia.com/en-us/learn/learning-path/robotics/).
- [ ] Focus on `manager` (modular) vs `direct` (single-file) workflows, tuning `--num_envs` (parallel robot copies) to fit your `VRAM`, and where `TensorBoard` logs / `.pt` checkpoints live.
- [ ] Done when **Ex 1** trains headless (no GUI) and its reward curve climbs.

> **Why it matters:** Training with too many parallel envs crashes with out-of-memory; training with GUI wastes gigabytes of VRAM. Getting your headless baseline running first sets up every future RL experiment.

---

#### Day 2 (~45 min) — Workflows & Transfer

- [ ] Watch [Isaac Lab Workflows](https://www.youtube.com/watch?v=_UHxP0FbOws), [Backflip RL (Isaac Lab vs MuJoCo)](https://www.youtube.com/watch?v=cWSTqbt5dyg), and [Isaac Lab to MuJoCo Transfer](https://www.youtube.com/watch?v=hiiomyYTpEs).
- [ ] Focus on `EventCfg` domain randomization (random pushes/friction) and transferring a trained policy into MuJoCo.
- [ ] Done when **Ex 2** recovers from random pushes and **Ex 3** logs your 5-line LOQ comparison.

> **Why it matters:** A policy that only balances in a calm room is brittle. Perturbing it during playback and cross-testing in another simulator proves whether it truly learned balance or just memorized one path.

---

### Try it — Tune `--num_envs` For Your RTX 4060 VRAM

- [ ] **Ex 1 (Cartpole / Ant RL):** Train a built-in starter `RL` environment in Isaac Lab with a small env count (e.g. `num_envs=256` or `512` to stay safely inside `VRAM`, GPU memory) and watch the reward curve climb.

> [!check]- Solution — Ex 1
> ```bash
> ./isaaclab.sh -p scripts/reinforcement_learning/rsl_rl/train.py \
>   --task=Isaac-Cartpole-v0 --num_envs=512 --max_iterations=150 --headless
> tensorboard --logdir logs/rsl_rl/cartpole
> ```
> *Ant:* `--task=Isaac-Ant-v0 --num_envs=256 --max_iterations=500`. Check VRAM with `nvidia-smi`.
> *Expected:* ~10k–40k+ FPS, rising `Mean reward`, checkpoint at `logs/rsl_rl/cartpole/<timestamp>/model_149.pt`.

---

- [ ] **Ex 2 (Play Back Policy):** Run the trained checkpoint (`.pt` saved model) in evaluation mode and perturb it with external forces.

> [!check]- Solution — Ex 2
> ```bash
> ./isaaclab.sh -p scripts/reinforcement_learning/rsl_rl/play.py \
>   --task=Isaac-Cartpole-v0 --num_envs=16
> ```
> Add lateral pushes via an `EventTerm` in `EventCfg` or inside the eval loop after `env.step(actions)`:
> ```python
> import torch
> if step % 150 == 0:
>     robot = env.unwrapped.scene["robot"]
>     jvel = robot.data.joint_vel.clone()
>     push = torch.empty(jvel.shape[0], device=jvel.device).uniform_(-2.5, 2.5)
>     jvel[:, 0] += push
>     robot.write_joint_velocity_to_sim(jvel)
>     print(f"Step {step}: slider impulse mean|push|={push.abs().mean():.2f} m/s")
> ```
> *Expected:* Pole jolts every 150 steps and policy drives the cart under it to recover.

---

- [ ] **Ex 3 (Compare Workflow):** Write a 5-line note comparing **Isaac Lab** vs **MuJoCo Playground** for speed, `VRAM` use, and ease of debugging on your Lenovo LOQ.

> [!check]- Solution — Ex 3
> 1. **Startup:** MuJoCo Playground launches in seconds via `uv`; Isaac Lab cold-starts in ~20–45 s.
> 2. **VRAM (RTX 4060, 8 GB):** Playground fits `nworld=64–1024` easily; Isaac Lab runs `num_envs=256–512` headless (GUI adds ~1.5–2.5 GB).
> 3. **Throughput:** Both hit tens of k steps/s; Isaac Lab wins when you need RTX cameras/depth/LiDAR.
> 4. **Debugging:** MJCF XML + `mujoco.viewer` is fast to bisect; USD + OmniGraph is richer but heavier.
> 5. **Role:** Playground for fast RL reward iteration; Isaac Lab for vision policies and photoreal sim-to-real.

---

← [[Isaac Sim & OpenUSD]]  |  **Next:** [[Robotics Antigravity Plugin]] — Automate scene setup and controller testing through agentic workflows.
