# MuJoCo Warp — GPU Parallel Sim (`mujoco_warp`)

Simulates **thousands of robots in parallel on one NVIDIA GPU**, turning weeks of CPU RL training into minutes.

### Why Throughput = Intelligence

- CPU MuJoCo: ~1,000 steps/s · GPU parallel (`mujoco_warp` / MJX / Isaac Lab): **50,000–500,000+ steps/s**
More worlds = faster discovery of robust gaits and push-recovery reflexes.

**Read / clone:** [MuJoCo Warp (`google-deepmind/mujoco_warp`)](https://github.com/google-deepmind/mujoco_warp)

### Daily milestones

- [ ] **Day 1 (~30 min) — GPU Parallel Physics:** [Backflip RL (Isaac Lab vs MuJoCo)](https://www.youtube.com/watch?v=cWSTqbt5dyg), [MuJoCo Warp README](https://github.com/google-deepmind/mujoco_warp). *Focus:* batching `nworld` amortizes kernel launch overhead. *Done:* **Ex 1** max `nworld` under 8 GB VRAM found.
- [ ] **Day 2 (~35 min) — Speed & Transfer:** [Isaac Lab to MuJoCo Transfer](https://www.youtube.com/watch?v=hiiomyYTpEs). *Focus:* Warp JIT warmup before timing; why tiny `nworld` loses to CPU. *Done:* **Ex 2** CPU vs GPU speedup recorded.

### Try it — RTX 4060 Linux LOQ

- [ ] **Ex 1 (VRAM-Aware Benchmark):** Install `mujoco_warp` in a clean `uv` venv and run a small batch benchmark (`nworld = 64, 256, 1024`). Monitor VRAM with `nvidia-smi` to find your LOQ RTX 4060's sweet spot!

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

- [ ] **Ex 2 (CPU vs GPU Speedup):** Time 10,000 total physics steps of a cartpole/humanoid on CPU (`mujoco`) vs GPU (`mujoco_warp`). Record the speedup factor!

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

← [[MuJoCo Menagerie (Unitree G1)]]  |  **Next:** [[Isaac Sim & OpenUSD]] — Add photorealistic cameras, lighting, and synthetic perception data.
