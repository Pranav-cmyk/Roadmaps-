# MuJoCo Warp — GPU Parallel Sim (`mujoco_warp`)

*1-Week Module · Module B4 (Simulation Stack) · Goal: Benchmark GPU-parallel MuJoCo inside 8 GB VRAM and measure real CPU vs GPU speedups*

## 1. Introduction

**MuJoCo Warp** runs **thousands of copies of a MuJoCo robot at the exact same time on one NVIDIA GPU**, turning weeks of slow CPU reinforcement learning into minutes.

In our **Sim → Humanoid** path, throughput is intelligence:
- `CPU` MuJoCo: ~1,000 steps/s
- `GPU` parallel (`mujoco_warp` / `MJX` / `Isaac Lab`): **50,000–500,000+ steps/s**

More parallel worlds means faster discovery of robust humanoid gaits and push-recovery reflexes.

**Read / clone:** [MuJoCo Warp (`google-deepmind/mujoco_warp`)](https://github.com/google-deepmind/mujoco_warp)

## 2. Quickstart — Jump Straight to What We're Building

Set up a clean `uv` environment and install `mujoco_warp` so you're ready to benchmark parallel worlds:

```bash
uv venv .venv-mjw && source .venv-mjw/bin/activate
uv pip install mujoco warp-lang
git clone --depth 1 https://github.com/google-deepmind/mujoco_warp.git && uv pip install -e mujoco_warp
```

**Expected output:** Clean install ready to run `nworld=64, 256, 1024` batches on your RTX 4060 (`vram` under `8192 MiB`).

## 3. Daily Milestones (1-Week Module)

### Day 1 (~30 min) — GPU Parallel Physics

- [ ] Watch [Backflip RL (Isaac Lab vs MuJoCo)](https://www.youtube.com/watch?v=cWSTqbt5dyg) (`<= 20 min`) and read the [MuJoCo Warp README](https://github.com/google-deepmind/mujoco_warp).
- [ ] Focus on how batching `nworld` (parallel robot copies) **amortizes** (spreads out) GPU kernel launch overhead.
- [ ] Done when **Ex 1** finds the highest `nworld` that fits comfortably under `8 GB` `VRAM`.

> **Why it matters:** Running 1 robot on a GPU is often *slower* than a CPU. Finding your laptop's `nworld` sweet spot unlocks massive speedups without crashing out of memory.

**Try it:**

- [ ] **Ex 1 (VRAM-Aware Benchmark):** Install `mujoco_warp` in a clean `uv` `venv` (isolated Python environment) and run a small batch benchmark (`nworld = 64, 256, 1024`). Monitor `VRAM` (GPU memory) with `nvidia-smi` to find your LOQ RTX 4060's sweet spot!

> [!check]- Solution — Ex 1
> ```bash
> uv venv .venv-mjw && source .venv-mjw/bin/activate
> uv pip install mujoco warp-lang
> git clone --depth 1 https://github.com/google-deepmind/mujoco_warp.git && uv pip install -e mujoco_warp
> ```
> ```python
> import subprocess, time
> import mujoco, warp as wp, mujoco_warp as mjw
>
> CARTPOLE_XML = """
> <mujoco model="cartpole">
>   <option timestep="0.01"/>
>   <worldbody>
>     <body name="cart" pos="0 0 1">
>       <joint name="slider" type="slide" axis="1 0 0" range="-2 2"/>
>       <geom type="box" size="0.2 0.1 0.1" mass="1.0"/>
>       <body name="pole" pos="0 0 0">
>         <joint name="hinge" type="hinge" axis="0 1 0"/>
>         <geom type="capsule" fromto="0 0 0 0 0 1" size="0.04" mass="0.5"/>
>       </body>
>     </body>
>   </worldbody>
>   <actuator><motor joint="slider" ctrlrange="-20 20"/></actuator>
> </mujoco>
> """
>
> def vram_mb():
>     out = subprocess.check_output(["nvidia-smi", "--query-gpu=memory.used", "--format=csv,noheader,nounits"], text=True)
>     return int(out.strip().splitlines()[0])
>
> mjm = mujoco.MjModel.from_xml_string(CARTPOLE_XML)
> m = mjw.put_model(mjm)
> for nworld in [64, 256, 1024]:
>     d = mjw.put_data(mjm, mujoco.MjData(mjm), nworld=nworld)
>     for _ in range(10):
>         mjw.step(m, d)
>     wp.synchronize()
>     t0 = time.perf_counter()
>     for _ in range(200):
>         mjw.step(m, d)
>     wp.synchronize()
>     dt = time.perf_counter() - t0
>     print(f"nworld={nworld:4d} | {(nworld * 200) / dt:10,.0f} steps/s | {dt:.3f}s | vram={vram_mb()} MiB")
> ```
> *Expected:* Throughput scales sharply from `64` → `1024`. For Unitree G1 on 8 GB VRAM, keep `nworld <= 1024–2048`.

---

### Day 2 (~35 min) — Speed & Transfer

- [ ] Watch [Isaac Lab to MuJoCo Transfer](https://www.youtube.com/watch?v=hiiomyYTpEs) (`<= 20 min`).
- [ ] Focus on running Warp `JIT` warmup steps before timing, and why tiny `nworld` loses to `CPU`.
- [ ] Done when **Ex 2** records your `CPU` vs `GPU` speedup factor.

> **Why it matters:** Benchmarking without warmup or `wp.synchronize()` gives fake numbers. Clean timing habits tell you for sure when the GPU is actually saving you hours.

**Try it:**

- [ ] **Ex 2 (CPU vs GPU Speedup):** Time 10,000 total physics steps of a cartpole/humanoid on `CPU` (`mujoco`) vs `GPU` (`mujoco_warp`). Record the speedup factor!

> [!check]- Solution — Ex 2
> ```python
> import math, time
> import mujoco, warp as wp, mujoco_warp as mjw
>
> TOTAL_STEPS = 10_000
> mjm = mujoco.MjModel.from_xml_string("""
> <mujoco model="cartpole">
>   <option timestep="0.01"/>
>   <worldbody>
>     <body name="cart" pos="0 0 1">
>       <joint name="slider" type="slide" axis="1 0 0" range="-2 2"/>
>       <geom type="box" size="0.2 0.1 0.1" mass="1.0"/>
>       <body name="pole" pos="0 0 0">
>         <joint name="hinge" type="hinge" axis="0 1 0"/>
>         <geom type="capsule" fromto="0 0 0 0 0 1" size="0.04" mass="0.5"/>
>       </body>
>     </body>
>   </worldbody>
>   <actuator><motor joint="slider" ctrlrange="-20 20"/></actuator>
> </mujoco>
> """)
> d_cpu = mujoco.MjData(mjm)
> t0 = time.perf_counter()
> for _ in range(TOTAL_STEPS):
>     mujoco.mj_step(mjm, d_cpu)
> t_cpu = time.perf_counter() - t0
>
> nworld = 1000
> steps_per_world = math.ceil(TOTAL_STEPS / nworld)
> m_gpu, d_gpu = mjw.put_model(mjm), mjw.put_data(mjm, mujoco.MjData(mjm), nworld=nworld)
> for _ in range(5):
>     mjw.step(m_gpu, d_gpu)
> wp.synchronize()
> t0 = time.perf_counter()
> for _ in range(steps_per_world):
>     mjw.step(m_gpu, d_gpu)
> wp.synchronize()
> t_gpu = time.perf_counter() - t0
>
> print(f"CPU: {t_cpu*1000:7.2f} ms ({TOTAL_STEPS/t_cpu:10,.0f} steps/s)")
> print(f"GPU: {t_gpu*1000:7.2f} ms ({(nworld*steps_per_world)/t_gpu:10,.0f} steps/s) | Speedup: {t_cpu/t_gpu:.2f}x")
> ```
> *Expected:* Modest speedup at 10k cartpole steps due to launch overhead; bump to `500_000` (`nworld=4096`) for 20–100×+ scaling.

---

### Day 3–7 (~15–20 min/day, Optional Stretch) — Push the Scaling Curve

- [ ] **Day 3–5:** Re-run **Ex 2** with `TOTAL_STEPS = 500_000` and `nworld = 4096` to see launch overhead vanish.
- [ ] **Day 6–7:** Log your best `steps/s` and safe `nworld` ceiling for RTX 4060 (`8 GB`) for Unitree G1 training later.

> **Why it matters:** Knowing your laptop's exact GPU sweet spot saves you from guessing `num_envs` in both MuJoCo Playground and Isaac Lab.

## 4. Key Terms Used

| Term / Symbol | Plain-English meaning |
|---|---|
| `mujoco_warp` (`mjw`) | GPU-accelerated version of MuJoCo built with NVIDIA **Warp** kernels |
| `MJX` / `Isaac Lab` | Two other GPU-parallel physics simulators (`MJX` uses JAX; `Isaac Lab` uses PhysX/USD) |
| `GPU` vs `CPU` | Laptop `CPU` runs 1 world fast; `GPU` runs 1,000+ worlds side-by-side |
| `RL` | **Reinforcement Learning** — needs millions of trial-and-error steps to discover good walking or balancing |
| `steps/s` (throughput) | Total physics steps completed every second across all parallel worlds combined |
| `nworld` | Number of parallel robot worlds simulated simultaneously on the GPU |
| `Kernel launch overhead` | Tiny fixed delay every time Python asks the GPU to run a step — wasted when `nworld` is small |
| `Amortize` | Spread that fixed launch delay over many parallel robots so it stops hurting speed |
| `JIT` / `warmup` | **Just-In-Time compilation** — first run compiles GPU code slowly; run a few warmup steps before timing! |
| `wp.synchronize()` | Forces Python to wait until the GPU finishes all queued work so your timer is honest |
| `VRAM` / `MiB` | Video RAM inside the GPU (`RTX 4060` laptop has `8 GB ≈ 8192 MiB`) |
| `nvidia-smi` | Linux command showing current GPU memory (`VRAM`) usage |
| `uv` / `venv` | Fast Python package installer (`uv`) and isolated folder for project libraries (`venv`) |

## 5. Next Module

← [[MuJoCo Menagerie (Unitree G1)]]  |  **Next:** [[Isaac Sim & OpenUSD]] — Add photorealistic cameras, lighting, and synthetic perception data.
