# MuJoCo Warp (GPU Parallel Sim) — Solutions
*Back to note: [[MuJoCo Warp (GPU Parallel Sim)]] · Rule: spend 30 min first, then close this file and rewrite from memory.*

## Solution — Ex 1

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


## Solution — Ex 2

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

