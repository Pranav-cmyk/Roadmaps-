# Isaac Lab — GPU RL on Isaac Sim

Open-source RL framework for **quadruped and humanoid locomotion** (Unitree G1 / H1 / ANYmal) with massive GPU parallelization and domain randomization.

### Sim-to-Real Gap = Lies Your Simulator Tells

Fixed friction (`0.8`), zero motor lag, and clean sensors yield fragile policies that face-plant in reality. **Domain randomization** varies friction (`0.3–1.2`), mass (`±20%`), delay, and pushes *every episode* so policies adapt robustly.

**Read / clone:** [NVIDIA Isaac Lab / Learning Path](https://www.nvidia.com/en-us/learn/learning-path/robotics/)

### Daily milestones

- [ ] **Day 1 (~40 min) — Fast Start & Install:** [Isaac Lab 3.0 Tutorial](https://www.youtube.com/watch?v=bMsU9jtkGeA), [UV Setup](https://www.youtube.com/watch?v=sKH-3jV8YaM), [NVIDIA Isaac Lab / Learning Path](https://www.nvidia.com/en-us/learn/learning-path/robotics/). *Focus:* manager vs direct workflows, `--num_envs` vs VRAM, TensorBoard/checkpoint paths. *Done:* **Ex 1** reward climbs headless.
- [ ] **Day 2 (~45 min) — Workflows & Transfer:** [Isaac Lab Workflows](https://www.youtube.com/watch?v=_UHxP0FbOws), [Backflip RL (Isaac Lab vs MuJoCo)](https://www.youtube.com/watch?v=cWSTqbt5dyg), [Isaac Lab to MuJoCo Transfer](https://www.youtube.com/watch?v=hiiomyYTpEs). *Focus:* `EventCfg` randomization and MuJoCo policy transfer. *Done:* **Ex 2** perturbed playback + **Ex 3** 5-line LOQ note.

### Try it — Tune `--num_envs` For Your RTX 4060 VRAM

- [ ] **Ex 1 (Cartpole / Ant RL):** Train a built-in starter RL environment in Isaac Lab with a small env count (e.g. `num_envs=256` or `512` to stay safely inside VRAM) and watch the reward curve climb.

> [!check]- Solution — Ex 1
> ```bash
> ./isaaclab.sh -p scripts/reinforcement_learning/rsl_rl/train.py \
>   --task=Isaac-Cartpole-v0 --num_envs=512 --max_iterations=150 --headless
> tensorboard --logdir logs/rsl_rl/cartpole
> ```
> *Ant:* `--task=Isaac-Ant-v0 --num_envs=256 --max_iterations=500`. Check VRAM with `nvidia-smi`.
> *Expected:* ~10k–40k+ FPS, rising `Mean reward`, checkpoint at `logs/rsl_rl/cartpole/<timestamp>/model_149.pt`.

- [ ] **Ex 2 (Play Back Policy):** Run the trained checkpoint in evaluation mode and perturb it with external forces.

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

- [ ] **Ex 3 (Compare Workflow):** Write a 5-line note comparing **Isaac Lab** vs **MuJoCo Playground** for speed, VRAM use, and ease of debugging on your Lenovo LOQ.

> [!check]- Solution — Ex 3
> 1. **Startup:** MuJoCo Playground launches in seconds via `uv`; Isaac Lab cold-starts in ~20–45 s.
> 2. **VRAM (RTX 4060, 8 GB):** Playground fits `nworld=64–1024` easily; Isaac Lab runs `num_envs=256–512` headless (GUI adds ~1.5–2.5 GB).
> 3. **Throughput:** Both hit tens of k steps/s; Isaac Lab wins when you need RTX cameras/depth/LiDAR.
> 4. **Debugging:** MJCF XML + `mujoco.viewer` is fast to bisect; USD + OmniGraph is richer but heavier.
> 5. **Role:** Playground for fast RL reward iteration; Isaac Lab for vision policies and photoreal sim-to-real.

---

← [[Isaac Sim & OpenUSD]]  |  **Next:** [[Robotics Antigravity Plugin]] — Automate scene setup and controller testing through agentic workflows.
