# MuJoCo Playground (`mujoco_playground`) — Sim-to-Real!

Straight from your X post (#14)! **The exact bridge from your LOQ laptop to real humanoids & SO-101 arms** — GPU-accelerated environments for **Unitree G1**, quadrupeds, dexterous hands, and `SO101PickCube`!

### Train Fast → Play Back → Randomize → Deploy

Notice the repo's own workflow:
1. Train `SO101PickCube` (or `G1JoystickFlatTerrain`) with PPO/RSL-RL across parallel worlds (`nworld=64` on CPU/small GPU, higher on Colab/4060!).
2. Play back the policy in the **MuJoCo Studio viewer**!
3. Export policy weights → deploy identically onto real hardware later!

*(Pro tip from the repo README for RTX 40-series GPUs: set `export JAX_DEFAULT_MATMUL_PRECISION=highest` if using JAX envs for RL stability!)*

**Read / clone:** [MuJoCo Playground (`google-deepmind/mujoco_playground`)](https://github.com/google-deepmind/mujoco_playground)

### Daily milestones

- [ ] **Day 1 (~40 min) — GPU RL & Quickstart Training:** Watch Kevin Wood's [Isaac Lab 3.0 Tutorial](https://www.youtube.com/watch?v=bMsU9jtkGeA) and [How Robots Can Backflip with RL — Sim-to-Real, Isaac Lab vs MuJoCo](https://www.youtube.com/watch?v=cWSTqbt5dyg), then read the README quickstart of [MuJoCo Playground (`google-deepmind/mujoco_playground`)](https://github.com/google-deepmind/mujoco_playground).
	- **Learn specifically:** Why `JAX_DEFAULT_MATMUL_PRECISION=highest` stabilizes PPO on RTX 40-series GPUs and how `nworld` controls VRAM footprint.
	- **Done when:** You finish **Ex 1** and play back a trained `SO101PickCube` policy in the viewer.
- [ ] **Day 2 (~45 min) — Humanoid Domain Randomization & Push Recovery:** Watch [Matching MuJoCo Simulation to Real Hardware](https://www.youtube.com/watch?v=gBeU6EHJLJk) and [Isaac Lab & Newton to MuJoCo Policy Transfer Evaluation](https://www.youtube.com/watch?v=hiiomyYTpEs).
	- **Learn specifically:** Every reward term (tracking, upright, energy, slip, action rate) and domain randomization knob (friction, mass, COM shift, kp/kd, motor delay, velocity pushes) in `G1JoystickFlatTerrain`.
	- **Done when:** You finish **Ex 2** (documented DR parameter table) and **Ex 3** (measured push-recovery success rate).

### Try it

- [ ] **Ex 1 (Train `SO101PickCube`!):** Follow the repo README quickstart (`uvx ... playground[rl] train rsl_rl --env=SO101PickCube --overrides='{"nworld": 64}'`) right on your LOQ and view your policy!

> [!check]- Solution — Ex 1
> ```bash
> # RTX 4060 stability setting from the MuJoCo Playground README
> export JAX_DEFAULT_MATMUL_PRECISION=highest
> export MUJOCO_GL=egl
>
> # Train SO101PickCube with RSL-RL / PPO (increase nworld if VRAM allows)
> git clone --depth 1 https://github.com/google-deepmind/mujoco_playground.git
> cd mujoco_playground
> uv run --extra rl python learning/train_rsl_rl.py \
>   --env=SO101PickCube \
>   --num_envs=64
>
> # Or via the repo's uvx shortcut when running a published release:
> # uvx --from "playground[rl]" playground train rsl_rl --env=SO101PickCube --overrides='{"nworld": 64}'
> ```
> Inspect the generated checkpoint folder under `logs/` and play back the policy in the viewer (`--play_only` or the `eval` subcommand listed by `--help`).
>
> **Expected result:** `SO101PickCube` reward climbs smoothly once the gripper discovers reaching + lifting the cube; on an RTX 4060 with `nworld=64`, VRAM stays well under 4 GB.

- [ ] **Ex 2 (Humanoid Milestone — Portfolio Stage 3!):** Load `G1JoystickFlatTerrain` (or train on **Colab T4/L4 GPU** if VRAM-limited locally), inspect the reward terms in the source code, and document *every single* domain randomization parameter used!

> [!check]- Solution — Ex 2
> Dump the live environment config, reward weights, and domain randomizer source directly from Python:
> ```python
> import inspect
> from mujoco_playground import registry
>
> env_name = "G1JoystickFlatTerrain"
> cfg = registry.get_default_config(env_name)
> print("=== DEFAULT CONFIG ===")
> print(cfg)
>
> env = registry.load(env_name)
> print("\n=== REWARD SCALES ===")
> print(cfg.reward_config.scales)
>
> # Locate the domain randomization function in the locomotion package
> randomizer = registry.get_domain_randomizer(env_name)
> if randomizer is not None:
>     print("\n=== DOMAIN RANDOMIZER SOURCE ===")
>     print(inspect.getsource(randomizer))
> ```
> **Portfolio documentation table (fill exact numbers printed above):**
>
> | DR Parameter | Typical Range in G1 | Why It Bridges Sim-to-Real |
> |---|---|---|
> | Floor friction (`geom_friction`) | `~0.4 – 1.0` | Handles carpet, tile, dust, wet concrete |
> | Torso/link mass & COM shift | `±10–20%` / `±3–5 cm` | Covers payload, cables, CAD inertia errors |
> | Actuator gain (`kp`/`kd`) scale | `0.85 – 1.15×` | Matches motor wear & battery voltage sag |
> | Joint armature / frictionloss | randomized per joint | Captures gearbox drag differences |
> | Action / obs latency & noise | `1–2` steps + Gaussian | Matches real IMU/encoder noise & CAN bus lag |
> | External torso velocity pushes | periodic impulses (`m/s`) | Trains reflexive recovery steps |

- [ ] **Ex 3 (Push Test):** Modify evaluation to apply sudden sideways velocity pushes to G1 and record recovery success rate.

> [!check]- Solution — Ex 3
> Headless push-recovery evaluation harness (works with any loaded `mujoco_playground` JAX policy `jit_inference_fn`):
> ```python
> import jax
> import jax.numpy as jp
> from mujoco_playground import registry
>
> def run_push_eval(env_name, jit_reset, jit_step, jit_policy, push_dv=1.0, trials=20, push_step=100, horizon=300):
>     rng = jax.random.PRNGKey(42)
>     survived = 0
>     for i in range(trials):
>         rng, r_reset, r_act = jax.random.split(rng, 3)
>         state = jit_reset(r_reset)
>         fell = False
>         for step in range(horizon):
>             r_act, sub = jax.random.split(r_act)
>             ctrl, _ = jit_policy(state.obs, sub)
>             state = jit_step(state, ctrl)
>             if step == push_step:
>                 # Inject sudden sideways (+Y) pelvis velocity impulse into qvel[1]
>                 sign = 1.0 if (i % 2 == 0) else -1.0
>                 new_qvel = state.data.qvel.at[1].add(sign * push_dv)
>                 state = state.replace(data=state.data.replace(qvel=new_qvel))
>             if bool(state.done):
>                 fell = True
>                 break
>         survived += int(not fell)
>     rate = 100.0 * survived / trials
>     print(f"push_dv=±{push_dv:.2f} m/s | recovered={survived}/{trials} ({rate:.1f}%)")
>     return rate
>
> # Sweep impulse magnitudes after loading your checkpoint's jit_policy:
> # for dv in [0.5, 1.0, 1.5, 2.0]:
> #     run_push_eval("G1JoystickFlatTerrain", jit_reset, jit_step, jit_policy, push_dv=dv)
> ```
> **Expected output table to add to your portfolio README:** Record recovery % across `dv ∈ {0.5, 1.0, 1.5, 2.0} m/s` (a well-randomized G1 policy typically hits ~90–100% at `0.5–1.0 m/s` and degrades gracefully past `1.5 m/s`).

---

← [[dm_control Suite]]  |  **Next:** [[ALOHA Sim (Bimanual Tasks)]] — Tackle two-arm coordination in bimanual tabletop simulation.
