# MuJoCo Playground — Solutions
*Back to note: [[MuJoCo Playground]] · Rule: spend 30 min first, then close this file and rewrite from memory.*

## Solution — Ex 1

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


## Solution — Ex 2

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


## Solution — Ex 3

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

