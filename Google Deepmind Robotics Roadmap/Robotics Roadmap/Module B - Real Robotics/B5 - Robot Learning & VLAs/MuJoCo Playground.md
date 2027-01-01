# MuJoCo Playground (`mujoco_playground`) — Sim-to-Real!

*1-Week Module · Module B5 (Robot Learning & VLAs) · Goal: Train SO101PickCube on GPU, audit Unitree G1 domain randomization, and sweep push-recovery*

## 1. Introduction

`mujoco_playground` provides GPU-accelerated physics environments for the **Unitree G1 humanoid**, quadrupeds, dexterous hands, and the **`SO101PickCube`** robot arm. It bridges training fast on your LOQ laptop (or Colab) to deploying robust policies on real hardware.

In our **Sim → Humanoid** milestone (Portfolio Stage 3!), the loop is **Train Fast → Play Back → Randomize → Deploy**:
1. Train `SO101PickCube` / `G1JoystickFlatTerrain` with **PPO / RSL-RL** (`nworld=64`+ on RTX 4060/Colab).
2. Play back in MuJoCo viewer → 3. Export weights for hardware.

*(RTX 40-series JAX tip: `export JAX_DEFAULT_MATMUL_PRECISION=highest` — avoids low-precision math instability.)*

**Read / clone:** [MuJoCo Playground (`google-deepmind/mujoco_playground`)](https://github.com/google-deepmind/mujoco_playground)

## 2. Quickstart — Jump Straight to What We're Building

Clone `mujoco_playground` and kick off 64 parallel **`SO101PickCube`** environments right on your RTX 4060:

```bash
export JAX_DEFAULT_MATMUL_PRECISION=highest
export MUJOCO_GL=egl
git clone --depth 1 https://github.com/google-deepmind/mujoco_playground.git && cd mujoco_playground
uv run --extra rl python learning/train_rsl_rl.py --env=SO101PickCube --num_envs=64
```

**Expected output:** Reward climbs once reaching/lifting is discovered; VRAM stays `< 4 GB` on RTX 4060 at `nworld=64`.

## 3. Daily Milestones (1-Week Module)

### Day 1 (~40 min) — GPU RL Quickstart

- [ ] Watch [Isaac Lab 3.0 Tutorial](https://www.youtube.com/watch?v=bMsU9jtkGeA) (Part 1: `<= 25 min` segment).
- [ ] Watch [Backflip RL (Isaac Lab vs MuJoCo)](https://www.youtube.com/watch?v=cWSTqbt5dyg) (`<= 15 min`).
- [ ] Read [mujoco_playground README](https://github.com/google-deepmind/mujoco_playground).
- [ ] Complete **Ex 1** (`SO101PickCube` plays back in viewer).

> **Why it matters:** Tuning `nworld` (parallel worlds) to your GPU `VRAM` and setting `JAX_DEFAULT_MATMUL_PRECISION=highest` lets you train real manipulation policies in minutes right on a laptop GPU.

**Try it:**

- [ ] **Ex 1 (Train `SO101PickCube`!):** Follow the repo README quickstart (`uvx ... playground[rl] train rsl_rl --env=SO101PickCube --overrides='{"nworld": 64}'`) right on your LOQ and view your policy! *(`nworld=64` runs 64 parallel simulation copies.)*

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

---

### Day 2 (~45 min) — Humanoid DR & Push Recovery

- [ ] Watch [Matching MuJoCo to Real Hardware](https://www.youtube.com/watch?v=gBeU6EHJLJk) (`<= 25 min`).
- [ ] Watch [Isaac Lab to MuJoCo Transfer](https://www.youtube.com/watch?v=hiiomyYTpEs) (`<= 20 min`).
- [ ] Complete **Ex 2** (G1 DR table) and **Ex 3** (push-recovery % sweep).

> **Why it matters:** Domain Randomization (`DR`: friction, mass, `COM`, `kp`/`kd`, delay, pushes) is what separates a brittle simulation demo from a humanoid that recovers when kicked in the real world.

**Try it:**

- [ ] **Ex 2 (Humanoid Milestone — Portfolio Stage 3!):** Load `G1JoystickFlatTerrain` (or train on **Colab T4/L4 GPU** if VRAM-limited locally), inspect the reward terms in the source code, and document *every single* domain randomization (`DR`) parameter used!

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

- [ ] **Ex 3 (Push Test):** Modify evaluation to apply sudden sideways velocity pushes (`push_dv` in `m/s`) to G1 and record recovery success rate.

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

### Day 3–7 (~15–25 min/day, Optional Stretch) — Record Portfolio Stage 3

- [ ] **Day 3–5:** Run the `push_dv` sweep for `[0.5, 1.0, 1.5, 2.0]` m/s and note where recovery drops off.
- [ ] **Day 6–7:** Save one clean playback clip of `SO101PickCube` or `G1JoystickFlatTerrain` alongside your DR table.

> **Why it matters:** A documented push-recovery sweep + DR table is a genuine robotics portfolio artifact proving your policy survives out-of-distribution kicks.

## 4. Key Terms Used

| Term / Symbol | Plain-English meaning |
|---|---|
| `Sim-to-real` | Training a policy in simulation so it still works reliably on a physical robot in the messy real world |
| `DR` (Domain Randomization) | Randomly varying friction, mass, motor strength, delay, and pushes during training so the policy adapts to real-world mismatch |
| `PPO` / `RSL-RL` | **Proximal Policy Optimization** RL algorithm and its fast robotics training library (`RSL-RL`) |
| `JAX` | Google's high-speed Python array library that compiles simulation loops to run massively parallel on GPUs |
| `JAX_DEFAULT_MATMUL_PRECISION=highest` | Forces full precision matrix math on RTX 40-series GPUs to avoid unstable physics/RL updates |
| `nworld` / `--num_envs` | Number of simulated robot copies running in parallel on the GPU at once (e.g. `64`) |
| `VRAM` | GPU video memory limiting how many parallel worlds fit at once |
| `MUJOCO_GL=egl` | Headless GPU rendering mode for running MuJoCo on Linux without a display |
| `COM` | **Center of Mass**: the balance point of a robot link (shifts when carrying payloads or cables) |
| `kp` / `kd` | PD motor controller gains: stiffness (`kp`, how strongly it pulls to target) and damping (`kd`, how strongly it resists overshoot) |
| `geom_friction` | Floor/surface slipperiness parameter in MuJoCo |
| `Armature` / `frictionloss` | Simulated rotor inertia and internal gearbox drag variance per joint |
| `IMU` / `CAN` / `encoder` | Balance sensor (`IMU`), motor communication bus (`CAN`), and joint angle sensor (`encoder`) — all add real-world lag |
| `Gaussian` noise | Small random bell-curve sensor jitter mimicking real hardware readings |
| `CAD` | **Computer-Aided Design** 3D model whose ideal mass/inertia rarely matches the real built robot exactly |
| `PRNGKey` / `split` | JAX's explicit random-number seed object, split cleanly for each parallel random draw |
| `qvel` / `dv` | Joint/body velocity array in MuJoCo (`qvel`) and sudden velocity impulse added sideways (`push_dv`, in `m/s`) |
| `jit_reset` / `jit_step` / `jit_policy` | JAX-compiled (fast) versions of reset, physics step, and neural policy functions |
| `Unitree G1` / `SO-101` | Humanoid robot (`G1`) and affordable desktop robot arm (`SO-101`) |
| `uv` / `uvx` | Fast Python package runner that launches scripts with isolated dependencies |
| `T4` / `L4` / `RTX 4060` | NVIDIA GPU types on Google Colab (`T4`/`L4`) and the LOQ laptop (`RTX 4060`) |

## 5. Next Module

← [[dm_control Suite]]  |  **Next:** [[ALOHA Sim (Bimanual Tasks)]] — Tackle two-arm coordination in bimanual tabletop simulation.
