# Gemini Robotics SDK & Frontier VLAs

*1-Week Module · Module B5 (Robot Learning & VLAs) · Goal: Understand dual-speed S2/S1 VLAs, log robot episodes in MCAP, and benchmark SmolVLA vs ACT latency*

## 1. Introduction

**Vision-Language-Action (`VLA`)** and **Embodied Reasoning (`ER`)** models connect camera pixels and plain-English instructions directly to continuous robot motor commands. This note explains the dual-speed "think slow, act fast" architecture behind frontier models like Gemini Robotics, `π0`, `OpenVLA`, `SmolVLA`, and `GR00T N1`.

In our **Sim → Humanoid** stack, this is the brain layer that unifies vision, language, and fast motor control:
- **System 2 (`ER VLM`, ~1–5 Hz):** slow high-level spatial planning & common sense.
- **System 1 (`VLA` / Policy, ~20–50+ Hz):** fast, smooth, continuous reactive joint actions.

**Read / clone:**
- [Gemini Robotics SDK (`google-deepmind/gemini-robotics-sdk`)](https://github.com/google-deepmind/gemini-robotics-sdk)
- [Gemini Robotics Models Overview (2.5, ER 2, On-Device 2)](https://deepmind.google/models/gemini-robotics/)
- [OpenVLA (Open 7B VLA)](https://openvla.github.io/) · [Paper (arXiv:2406.09246)](https://arxiv.org/abs/2406.09246)
- [RT-2 Paper (arXiv:2307.15818)](https://arxiv.org/abs/2307.15818)
- [π0 Paper (arXiv:2410.24164)](https://arxiv.org/abs/2410.24164)
- [NVIDIA GR00T N1 Paper (arXiv:2503.14734)](https://arxiv.org/abs/2503.14734)
- [SmolVLA Paper (arXiv:2506.01844)](https://arxiv.org/abs/2506.01844)

## 2. Quickstart — Jump Straight to What We're Building

Clone the official SDK and inspect how episodes, observations, and actions are organized for frontier robotics models:

```bash
git clone --depth 1 https://github.com/google-deepmind/gemini-robotics-sdk.git
cd gemini-robotics-sdk && find examples safari_sdk -maxdepth 3 -not -path '*/.*' 2>/dev/null | sort
```

**Expected output:** Clean listing of `examples/` and `safari_sdk/` wrappers ready for `MCAP` logging (`obs + task + action`) and latency checks.

## 3. Daily Milestones (1-Week Module)

### Day 1 (~40 min) — VLA Foundations

- [ ] Watch [What Are VLAs?](https://www.youtube.com/watch?v=8dZUOo5xWFw) (`<= 20 min`).
- [ ] Watch [Pi0 Generalist VLA](https://www.youtube.com/watch?v=ejk6-ffDXFw) (`<= 20 min`).
- [ ] Browse [Gemini Robotics Models](https://deepmind.google/models/gemini-robotics/).
- [ ] Sketch the dual-speed (`S2` vs `S1`) diagram from memory.

> **Why it matters:** Understanding the `S2` (think) vs `S1` (act) split and why frontier models moved from discrete tokens to flow matching/diffusion explains how modern robots stay both smart and fast.

---

### Day 2 (~45 min) — Frontier Papers & SDK

- [ ] Watch [How VLA Models Work](https://www.youtube.com/watch?v=fRVtOCbOnJI) (`<= 25 min`).
- [ ] Watch [Exploring VLAs (Pi0.5)](https://www.youtube.com/watch?v=J_M4ctnzYp4) (`<= 20 min`).
- [ ] Explore [gemini-robotics-sdk](https://github.com/google-deepmind/gemini-robotics-sdk) and skim [OpenVLA](https://openvla.github.io/) ([arXiv:2406.09246](https://arxiv.org/abs/2406.09246)), [RT-2](https://arxiv.org/abs/2307.15818), [π0](https://arxiv.org/abs/2410.24164), [GR00T N1](https://arxiv.org/abs/2503.14734), [SmolVLA](https://arxiv.org/abs/2506.01844).
- [ ] Complete **Ex 1**–**Ex 3**.

> **Why it matters:** Seeing how `SDK` wrappers pack observations, task strings, and actions into `MCAP` logs—and measuring backbone latency—prepares you to deploy and debug real VLA loops.

**Try it:**

- [ ] **Ex 1 (Explore `gemini-robotics-sdk`):** Read the repo's `examples/` and `safari_sdk/` layout to see how robot observations, task strings, and actions are wrapped and logged (e.g., `MCAP`, a timestamped replay log format!).

> **Solution (Solution — Ex 1):** [[Gemini Robotics SDK & Frontier VLAs — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

- [ ] **Ex 2 (Paper Synthesis Table):** Compare **RT-2**, **OpenVLA**, **π0**, **SmolVLA**, and **GR00T N1** in a 5-row table: *Backbone*, *Action Head (discrete tokens vs diffusion/flow)*, *Data*, and *Control Hz*.

> **Solution (Solution — Ex 2):** [[Gemini Robotics SDK & Frontier VLAs — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

- [ ] **Ex 3 (Try SmolVLA in Colab/Sim):** Fine-tune or run inference with **SmolVLA** (designed to fit normal GPUs!) on a LeRobot simulation task and compare latency vs ACT (fast non-VLM baseline).

> **Solution (Solution — Ex 3):** [[Gemini Robotics SDK & Frontier VLAs — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

---

### Day 3–7 (~15–25 min/day, Optional Stretch) — Replay, Latency & Mini-VLA from Scratch

- [ ] **Day 3–5:** Log a real or simulated episode into `vla_episode.mcap` and confirm exact `obs + task + action` timestamping.
- [ ] **Day 6–7:** Measure `ACT` vs `SmolVLA` ms/call on your RTX 4060 or Colab T4 and record both numbers next to your **Ex 2** table.
- [ ] **Ex 4 (Mini-VLA from Scratch Capstone):** Combine Stage 3 (`[[Transformers & Attention]]`) with a vision patch encoder and a 7-joint × 256-bin discrete action head (RT-2 / OpenVLA style) in pure PyTorch!

> **Why it matters:** Real robot deployments fail on latency and dropped frames just as often as model accuracy — benchmarking early keeps your control loop honest, and building a tiny VLA end-to-end demystifies every frontier model.

> **Solution (Solution — Ex 4 (Mini-VLA from Scratch)):** [[Gemini Robotics SDK & Frontier VLAs — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

## 4. Key Terms Used

| Term / Symbol | Plain-English meaning |
|---|---|
| `VLA` | **Vision-Language-Action** model: takes images + text instructions and outputs robot motor actions |
| `ER` | **Embodied Reasoning**: visual-spatial common sense (understanding physics, layout, and multi-step plans) |
| `VLM` | **Vision-Language Model**: AI that understands both images and text (e.g. `PaLI-X`, `PaliGemma`, `SmolVLM-2`) |
| `System 2` (`S2`) vs `System 1` (`S1`) | Slow deliberate high-level planner (~1–5 Hz) paired with a fast reactive motor controller (~20–50+ Hz) |
| `Hz` | Control loop speed in cycles per second (50 Hz = 50 motor commands every second) |
| `Discrete tokens (256 bins)` | Turning continuous joint movements into bucketed text-like token IDs (simple, but slower and coarser) |
| `Flow matching` / `Diffusion` | Iterative generation of smooth continuous action chunks (enables fast, precise 20–50 Hz control) |
| `Async chunk execution` | Running previously predicted actions smoothly while the model computes the next chunk in the background |
| `DiT` | **Diffusion Transformer**: Transformer architecture used for diffusion/flow-matching action generation |
| `SDK` | **Software Development Kit**: pre-built code libraries and examples for wrapping robot data and models |
| `MCAP` | Modern robot log file format storing timestamped messages (`obs + task + action`) for exact replay |
| `JSON` / `jsonschema` | Human-readable structured data format and its schema definition |
| `OXE` | **Open X-Embodiment**: massive dataset (~970k real trajectories) combining many different robot types |
| `DINOv2` / `SigLIP` | Pretrained vision encoders that turn camera images into rich visual feature vectors |
| `ACT` | **Action Chunking with Transformers**: lightweight imitation policy (~5–15 ms/call) used as a speed baseline |
| `4090` / `A100` / `RTX 4060` / `T4` | NVIDIA GPU models ranging from laptop/free-Colab (`4060`/`T4`) to workstation/datacenter (`4090`/`A100`) |
| `torch.cuda.synchronize()` | Forces the GPU to finish queued work before reading the stopwatch so latency benchmarks are accurate |
| `arXiv` | Open-access preprint server hosting research papers (e.g. `2406.09246`) |

## 5. Next Module

← [[LeRobot End-to-End Pipeline]]  |  **Next:** [[Headless RPi 5 ROS 2 Setup]] — Take your software stack off the laptop and onto your headless Raspberry Pi 5.
