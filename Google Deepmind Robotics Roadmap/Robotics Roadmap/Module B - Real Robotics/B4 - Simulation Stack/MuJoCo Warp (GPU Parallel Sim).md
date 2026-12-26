# MuJoCo Warp — GPU Parallel Sim (`mujoco_warp`)

Classic CPU simulation trains 1 robot at a time (takes weeks to teach a humanoid to walk). **MuJoCo Warp** simulates **thousands of robots in parallel on one NVIDIA GPU**, turning weeks of RL training into minutes!

### Why Throughput = Intelligence

- CPU MuJoCo: ~1,000 steps/sec
- GPU parallel sim (`mujoco_warp` / MJX / Isaac Lab): **50,000–500,000+ steps/sec**
More parallel worlds = more falls experienced per minute = faster discovery of robust bipedal gaits and push-recovery reflexes!

**Read / clone:** [MuJoCo Warp (`google-deepmind/mujoco_warp`)](https://github.com/google-deepmind/mujoco_warp)

### Daily milestones

- [ ] **Day 1 (~30 min) — GPU Parallel Physics Intuition:** Watch [How Robots Can Backflip with RL — Sim-to-Real, Isaac Lab vs MuJoCo](https://www.youtube.com/watch?v=cWSTqbt5dyg) and read the README & benchmark table in [MuJoCo Warp (`google-deepmind/mujoco_warp`)](https://github.com/google-deepmind/mujoco_warp).
	- **Learn specifically:** Why batching `nworld` copies of `MjData` on GPU amortizes kernel launch overhead and unlocks 50k–500k+ steps/s.
	- **Done when:** You finish **Ex 1** and know the highest `nworld` that fits comfortably under your RTX 4060's 8 GB VRAM.
- [ ] **Day 2 (~35 min) — Cross-Engine Speed & Transfer:** Watch [Isaac Lab & Newton to MuJoCo Policy Transfer Evaluation](https://www.youtube.com/watch?v=hiiomyYTpEs) (focus on solver/contact parity and keeping GPU memory lean).
	- **Learn specifically:** When Warp JIT compilation happens (always warm up before timing!) and why small `nworld` can actually be *slower* than CPU.
	- **Done when:** You complete **Ex 2** and record your measured CPU vs GPU speedup ratio.

### Try it — RTX 4060 Linux LOQ

- [ ] **Ex 1 (VRAM-Aware Benchmark):** Install `mujoco_warp` in a clean `uv` venv and run a small batch benchmark (`nworld = 64, 256, 1024`). Monitor VRAM with `nvidia-smi` to find your LOQ RTX 4060's sweet spot!

> [!check]- Solution — Ex 1
> ```bash
> uv venv .venv-mjw && source .venv-mjw/bin/activate
> uv pip install mujoco warp-lang
> git clone --depth 1 https://github.com/google-deepmind/mujoco_warp.git
> uv pip install -e mujoco_warp
> ```
> Run a VRAM-aware sweep across `nworld = 64, 256, 1024`:
> ```python
> import subprocess, time
> import mujoco
> import warp as wp
> import mujoco_warp as mjw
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
>     out = subprocess.check_output(
>         ["nvidia-smi", "--query-gpu=memory.used", "--format=csv,noheader,nounits"],
>         text=True,
>     )
>     return int(out.strip().splitlines()[0])
>
> mjm = mujoco.MjModel.from_xml_string(CARTPOLE_XML)
> m = mjw.put_model(mjm)
>
> for nworld in [64, 256, 1024]:
>     mjd = mujoco.MjData(mjm)
>     d = mjw.put_data(mjm, mjd, nworld=nworld)
>     # Warm up Warp JIT kernels first
>     for _ in range(10):
>         mjw.step(m, d)
>     wp.synchronize()
>
>     n_steps = 200
>     t0 = time.perf_counter()
>     for _ in range(n_steps):
>         mjw.step(m, d)
>     wp.synchronize()
>     dt = time.perf_counter() - t0
>     sps = (nworld * n_steps) / dt
>     print(f"nworld={nworld:4d} | {sps:10,.0f} steps/s | elapsed={dt:.3f}s | vram={vram_mb()} MiB")
> ```
> **Expected output:** Throughput climbs sharply from `nworld=64` → `1024` (on an RTX 4060 8 GB, cartpole uses only a few hundred MiB; for a full Unitree G1 humanoid, keep `nworld <= 1024–2048` and monitor `watch -n 1 nvidia-smi` in a second terminal).

- [ ] **Ex 2 (CPU vs GPU Speedup):** Time 10,000 total physics steps of a cartpole/humanoid on CPU (`mujoco`) vs GPU (`mujoco_warp`). Record the speedup factor!

> [!check]- Solution — Ex 2
> ```python
> import math, time
> import mujoco
> import warp as wp
> import mujoco_warp as mjw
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
>
> # 1) CPU baseline (1 world x 10,000 steps)
> d_cpu = mujoco.MjData(mjm)
> t0 = time.perf_counter()
> for _ in range(TOTAL_STEPS):
>     mujoco.mj_step(mjm, d_cpu)
> t_cpu = time.perf_counter() - t0
>
> # 2) GPU MuJoCo Warp (1,000 worlds x 10 steps = 10,000 total steps)
> nworld = 1000
> steps_per_world = math.ceil(TOTAL_STEPS / nworld)
> m_gpu = mjw.put_model(mjm)
> d_gpu = mjw.put_data(mjm, mujoco.MjData(mjm), nworld=nworld)
> for _ in range(5):
>     mjw.step(m_gpu, d_gpu)  # warmup
> wp.synchronize()
>
> t0 = time.perf_counter()
> for _ in range(steps_per_world):
>     mjw.step(m_gpu, d_gpu)
> wp.synchronize()
> t_gpu = time.perf_counter() - t0
>
> print(f"CPU: {t_cpu*1000:7.2f} ms ({TOTAL_STEPS/t_cpu:10,.0f} steps/s)")
> print(f"GPU: {t_gpu*1000:7.2f} ms ({(nworld*steps_per_world)/t_gpu:10,.0f} steps/s)")
> print(f"Speedup: {t_cpu / t_gpu:.2f}x")
> ```
> **Expected output:** For a tiny 2-DOF cartpole at only 10k total steps, Python launch overhead keeps GPU speedup modest (try `TOTAL_STEPS = 500_000` with `nworld=4096` to see true **20–100×+** GPU scaling, especially on multi-contact humanoids!).

---

← [[MuJoCo Menagerie (Unitree G1)]]  |  **Next:** [[Isaac Sim & OpenUSD]] — Add photorealistic cameras, lighting, and synthetic perception data.
