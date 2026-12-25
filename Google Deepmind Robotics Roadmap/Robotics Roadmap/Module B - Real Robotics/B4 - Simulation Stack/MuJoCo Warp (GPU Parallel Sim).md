# MuJoCo Warp — GPU Parallel Sim (`mujoco_warp`)

Classic CPU simulation trains 1 robot at a time (takes weeks to teach a humanoid to walk). **MuJoCo Warp** simulates **thousands of robots in parallel on one NVIDIA GPU**, turning weeks of RL training into minutes!

### Why Throughput = Intelligence

- CPU MuJoCo: ~1,000 steps/sec
- GPU parallel sim (`mujoco_warp` / MJX / Isaac Lab): **50,000–500,000+ steps/sec**
More parallel worlds = more falls experienced per minute = faster discovery of robust bipedal gaits and push-recovery reflexes!

**Read / clone:** [MuJoCo Warp (`google-deepmind/mujoco_warp`)](https://github.com/google-deepmind/mujoco_warp)

### Watch & learn

1. **Why GPU Parallelism Matters:** Watch [How Robots Can Backflip with RL — Sim-to-Real, Isaac Lab vs MuJoCo](https://www.youtube.com/watch?v=cWSTqbt5dyg) to see how thousands of parallel envs compress days of CPU rollouts into minutes.
2. **Cross-Engine Transfer:** Watch [Isaac Lab & Newton to MuJoCo Policy Transfer Evaluation](https://www.youtube.com/watch?v=hiiomyYTpEs) so you know how to keep VRAM lean on your LOQ RTX 4060.

### Try it — RTX 4060 Linux LOQ

- [ ] **Ex 1 (VRAM-Aware Benchmark):** Install `mujoco_warp` in a clean `uv` venv and run a small batch benchmark (`nworld = 64, 256, 1024`). Monitor VRAM with `nvidia-smi` to find your LOQ RTX 4060's sweet spot!
- [ ] **Ex 2 (CPU vs GPU Speedup):** Time 10,000 total physics steps of a cartpole/humanoid on CPU (`mujoco`) vs GPU (`mujoco_warp`). Record the speedup factor!

---

← [[MuJoCo Menagerie (Unitree G1)]]  |  **Next:** [[Isaac Sim & OpenUSD]] — Add photorealistic cameras, lighting, and synthetic perception data.
