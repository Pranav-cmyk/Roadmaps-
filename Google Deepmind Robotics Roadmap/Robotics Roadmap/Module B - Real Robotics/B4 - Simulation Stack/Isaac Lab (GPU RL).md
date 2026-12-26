# Isaac Lab — GPU RL on Isaac Sim

**Isaac Lab** is the standard open-source RL framework for training **quadruped and humanoid locomotion policies** (like Unitree G1 / H1 / ANYmal) with massive parallelization and sim-to-real domain randomization.

### Sim-to-Real Gap = Lies Your Simulator Tells

If your sim floor has exact friction `0.8`, exact motor lag `0 ms`, and zero sensor noise, your RL policy learns fragile tricks that instantly face-plant in the real world. **Domain randomization** randomizes friction (`0.3–1.2`), mass (`±20%`), motor delay, and pushes *every episode* — forcing the policy to adapt like a real athlete!

**Read / clone:** [NVIDIA Isaac Lab / Learning Path](https://www.nvidia.com/en-us/learn/learning-path/robotics/)

### Daily milestones

- [ ] **Day 1 (~40 min) — Fast Start & Clean Install:** Watch Kevin Wood's [Isaac Lab 3.0 Tutorial: Robot Policy Training Made Easy](https://www.youtube.com/watch?v=bMsU9jtkGeA) and follow [Isaac Lab 3.0 + Isaac Sim Setup Using UV](https://www.youtube.com/watch?v=sKH-3jV8YaM) alongside [NVIDIA Isaac Lab / Learning Path](https://www.nvidia.com/en-us/learn/learning-path/robotics/).
	- **Learn specifically:** Manager-based vs direct RL workflows, how `--num_envs` trades VRAM for samples/sec, and where TensorBoard logs/checkpoints are written.
	- **Done when:** You finish **Ex 1** and watch your Cartpole/Ant mean episode reward climb in headless mode.
- [ ] **Day 2 (~45 min) — Workflows, Domain Randomization & Transfer:** Watch [Deep-Dive Into Isaac Lab Workflows](https://www.youtube.com/watch?v=_UHxP0FbOws), [How Robots Can Backflip with RL (Isaac Lab vs MuJoCo)](https://www.youtube.com/watch?v=cWSTqbt5dyg), and [Isaac Lab & Newton to MuJoCo Policy Transfer Evaluation](https://www.youtube.com/watch?v=hiiomyYTpEs).
	- **Learn specifically:** How `EventCfg` injects friction/mass/push randomization during training and how checkpoints are evaluated & transferred to MuJoCo.
	- **Done when:** You complete **Ex 2** (perturbed evaluation playback) and **Ex 3** (5-line LOQ comparison note).

### Try it — Tune `--num_envs` For Your RTX 4060 VRAM

- [ ] **Ex 1 (Cartpole / Ant RL):** Train a built-in starter RL environment in Isaac Lab with a small env count (e.g. `num_envs=256` or `512` to stay safely inside VRAM) and watch the reward curve climb.

> [!check]- Solution — Ex 1
> ```bash
> # Inside your cloned IsaacLab directory (using rsl_rl)
> ./isaaclab.sh -p scripts/reinforcement_learning/rsl_rl/train.py \
>   --task=Isaac-Cartpole-v0 \
>   --num_envs=512 \
>   --max_iterations=150 \
>   --headless
>
> # Inspect the rising reward curve in a second terminal:
> tensorboard --logdir logs/rsl_rl/cartpole
> ```
> *(For Ant, swap `--task=Isaac-Ant-v0 --num_envs=256 --max_iterations=500`. Check VRAM usage anytime with `nvidia-smi`.)*
>
> **Expected output:** Throughput prints ~10k–40k+ FPS depending on GPU load, `Mean reward` climbs steeply across iterations, and checkpoints save to `logs/rsl_rl/cartpole/<timestamp>/model_149.pt`.

- [ ] **Ex 2 (Play Back Policy):** Run the trained checkpoint in evaluation mode and perturb it with external forces.

> [!check]- Solution — Ex 2
> First play back the latest checkpoint visually:
> ```bash
> ./isaaclab.sh -p scripts/reinforcement_learning/rsl_rl/play.py \
>   --task=Isaac-Cartpole-v0 \
>   --num_envs=16
> ```
> To add periodic lateral push perturbations during evaluation, add an `EventTerm` (push robot) inside your task's `EventCfg` (or call inside the eval loop after `env.step(actions)`):
> ```python
> # Inject a random velocity impulse every 150 steps inside your eval loop
> import torch
> if step % 150 == 0:
>     # For Cartpole: cart slider velocity is joint 0; for floating-base robots use root_vel
>     robot = env.unwrapped.scene["robot"]
>     jvel = robot.data.joint_vel.clone()
>     push = torch.empty(jvel.shape[0], device=jvel.device).uniform_(-2.5, 2.5)
>     jvel[:, 0] += push
>     robot.write_joint_velocity_to_sim(jvel)
>     print(f"Step {step}: applied slider impulse mean|push|={push.abs().mean():.2f} m/s")
> ```
> **Expected behavior:** The balanced pole jolts sideways on step 150/300/450 and the trained policy immediately drives the cart under the pole to catch it.

- [ ] **Ex 3 (Compare Workflow):** Write a 5-line note comparing **Isaac Lab** vs **MuJoCo Playground** for speed, VRAM use, and ease of debugging on your Lenovo LOQ.

> [!check]- Solution — Ex 3
> Sample 5-line engineering note (update the numbers with your own `nvidia-smi` measurements):
> 1. **Startup & Install:** MuJoCo Playground launches in seconds via `uv`/Python; Isaac Lab requires heavier Isaac Sim/Omniverse startup (~20–45 s cold launch).
> 2. **VRAM on RTX 4060 (8 GB):** MuJoCo Playground leaves plenty of headroom for `nworld=64–1024`; Isaac Lab comfortably runs `num_envs=256–512` headless (GUI viewport adds ~1.5–2.5 GB).
> 3. **Throughput:** Both hit tens of thousands of steps/s; Isaac Lab shines when you also need RTX ray-traced cameras/depth/LiDAR sensors.
> 4. **Debugging Ergonomics:** MuJoCo MJCF XML is human-readable and quick to inspect with `python -m mujoco.viewer`; Isaac Lab USD stages + OmniGraph are richer but slower to bisect.
> 5. **Best Role in Stack:** Use MuJoCo Playground for rapid RL reward iteration & contact math; use Isaac Lab when training vision/perception-heavy policies or validating photorealistic sim-to-real.

---

← [[Isaac Sim & OpenUSD]]  |  **Next:** [[Robotics Antigravity Plugin]] — Automate scene setup and controller testing through agentic workflows.
