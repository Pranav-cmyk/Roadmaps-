# MuJoCo Playground (`mujoco_playground`) — Sim-to-Real!

GPU-accelerated environments for **Unitree G1**, quadrupeds, dexterous hands, and `SO101PickCube` — bridging your LOQ laptop to real hardware.

### Train Fast → Play Back → Randomize → Deploy

1. Train `SO101PickCube` / `G1JoystickFlatTerrain` with PPO/RSL-RL (`nworld=64`+ on RTX 4060/Colab).
2. Play back in MuJoCo viewer → 3. Export weights for hardware.
*(RTX 40-series JAX tip: `export JAX_DEFAULT_MATMUL_PRECISION=highest`.)*

**Read / clone:** [MuJoCo Playground (`google-deepmind/mujoco_playground`)](https://github.com/google-deepmind/mujoco_playground)

### Daily milestones

- [ ] **Day 1 (~40 min) — GPU RL Quickstart:** [Isaac Lab 3.0 Tutorial](https://www.youtube.com/watch?v=bMsU9jtkGeA), [Backflip RL (Isaac Lab vs MuJoCo)](https://www.youtube.com/watch?v=cWSTqbt5dyg), [mujoco_playground README](https://github.com/google-deepmind/mujoco_playground). *Focus:* `JAX_DEFAULT_MATMUL_PRECISION=highest` + `nworld` vs VRAM. *Done:* **Ex 1** `SO101PickCube` plays back in viewer.
- [ ] **Day 2 (~45 min) — Humanoid DR & Push Recovery:** [Matching MuJoCo to Real Hardware](https://www.youtube.com/watch?v=gBeU6EHJLJk), [Isaac Lab to MuJoCo Transfer](https://www.youtube.com/watch?v=hiiomyYTpEs). *Focus:* G1 reward terms & DR knobs (friction, mass, COM, kp/kd, delay, pushes). *Done:* **Ex 2** DR table + **Ex 3** push-recovery %.

### Try it

- [ ] **Ex 1 (Train `SO101PickCube`!):** Follow the repo README quickstart (`uvx ... playground[rl] train rsl_rl --env=SO101PickCube --overrides='{"nworld": 64}'`) right on your LOQ and view your policy!

> [!check]- Solution — Ex 1
> ```bash
> export JAX_DEFAULT_MATMUL_PRECISION=highest
> export MUJOCO_GL=egl
> git clone --depth 1 https://github.com/google-deepmind/mujoco_playground.git && cd mujoco_playground
> uv run --extra rl python learning/train_rsl_rl.py --env=SO101PickCube --num_envs=64
> # Release shortcut: uvx --from "playground[rl]" playground train rsl_rl --env=SO101PickCube --overrides='{"nworld": 64}'
> ```
> Play back the checkpoint in `logs/` using `--play_only` or the `eval` subcommand (`--help`).
> *Expected:* Reward climbs once reaching/lifting is discovered; VRAM stays `< 4 GB` on RTX 4060 at `nworld=64`.

- [ ] **Ex 2 (Humanoid Milestone — Portfolio Stage 3!):** Load `G1JoystickFlatTerrain` (or train on **Colab T4/L4 GPU** if VRAM-limited locally), inspect the reward terms in the source code, and document *every single* domain randomization parameter used!

> [!check]- Solution — Ex 2
> ```python
> import inspect
> from mujoco_playground import registry
>
> env_name = "G1JoystickFlatTerrain"
> cfg = registry.get_default_config(env_name)
> print("CONFIG:\n", cfg)
> env = registry.load(env_name)
> print("REWARD SCALES:\n", cfg.reward_config.scales)
> randomizer = registry.get_domain_randomizer(env_name)
> if randomizer is not None:
>     print("RANDOMIZER:\n", inspect.getsource(randomizer))
> ```
> | DR Parameter | Typical G1 Range | Purpose |
> |---|---|---|
> | Floor friction (`geom_friction`) | `~0.4–1.0` | Carpet, tile, dust |
> | Mass / COM shift | `±10–20%` / `±3–5 cm` | Payload, cables, CAD error |
> | Gain scale (`kp`/`kd`) | `0.85–1.15×` | Motor wear & voltage sag |
> | Armature / frictionloss | per-joint random | Gearbox drag variance |
> | Latency & obs noise | `1–2` steps + Gaussian | IMU/encoder/CAN lag |
> | Torso velocity pushes | periodic (`m/s`) | Recovery stepping |

- [ ] **Ex 3 (Push Test):** Modify evaluation to apply sudden sideways velocity pushes to G1 and record recovery success rate.

> [!check]- Solution — Ex 3
> ```python
> import jax
>
> def run_push_eval(env_name, jit_reset, jit_step, jit_policy, push_dv=1.0, trials=20, push_step=100, horizon=300):
>     rng, survived = jax.random.PRNGKey(42), 0
>     for i in range(trials):
>         rng, r_reset, r_act = jax.random.split(rng, 3)
>         state, fell = jit_reset(r_reset), False
>         for step in range(horizon):
>             r_act, sub = jax.random.split(r_act)
>             ctrl, _ = jit_policy(state.obs, sub)
>             state = jit_step(state, ctrl)
>             if step == push_step:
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
> # Sweep: for dv in [0.5, 1.0, 1.5, 2.0]: run_push_eval("G1JoystickFlatTerrain", jit_reset, jit_step, jit_policy, dv)
> ```
> *Expected:* Log recovery % for `dv ∈ {0.5, 1.0, 1.5, 2.0}` (~90–100% at `0.5–1.0 m/s` when well-randomized).

---

← [[dm_control Suite]]  |  **Next:** [[ALOHA Sim (Bimanual Tasks)]] — Tackle two-arm coordination in bimanual tabletop simulation.
