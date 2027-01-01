# Isaac Lab (GPU RL) — Solutions
*Back to note: [[Isaac Lab (GPU RL)]] · Rule: spend 30 min first, then close this file and rewrite from memory.*

## Solution — Ex 1

> [!check]- Solution — Ex 1
> ```bash
> ./isaaclab.sh -p scripts/reinforcement_learning/rsl_rl/train.py \
>   --task=Isaac-Cartpole-v0 --num_envs=512 --max_iterations=150 --headless
> tensorboard --logdir logs/rsl_rl/cartpole
> ```
> *Ant:* `--task=Isaac-Ant-v0 --num_envs=256 --max_iterations=500`. Check VRAM with `nvidia-smi`.
> *Expected:* ~10k–40k+ FPS, rising `Mean reward`, checkpoint at `logs/rsl_rl/cartpole/<timestamp>/model_149.pt`.


## Solution — Ex 2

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


## Solution — Ex 3

> [!check]- Solution — Ex 3
> 1. **Startup:** MuJoCo Playground launches in seconds via `uv`; Isaac Lab cold-starts in ~20–45 s.
> 2. **VRAM (RTX 4060, 8 GB):** Playground fits `nworld=64–1024` easily; Isaac Lab runs `num_envs=256–512` headless (GUI adds ~1.5–2.5 GB).
> 3. **Throughput:** Both hit tens of k steps/s; Isaac Lab wins when you need RTX cameras/depth/LiDAR.
> 4. **Debugging:** MJCF XML + `mujoco.viewer` is fast to bisect; USD + OmniGraph is richer but heavier.
> 5. **Role:** Playground for fast RL reward iteration; Isaac Lab for vision policies and photoreal sim-to-real.

