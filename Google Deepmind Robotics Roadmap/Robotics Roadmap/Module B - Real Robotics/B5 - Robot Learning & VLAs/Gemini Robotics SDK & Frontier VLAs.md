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

> [!check]- Solution — Ex 1
> ```bash
> git clone --depth 1 https://github.com/google-deepmind/gemini-robotics-sdk.git
> cd gemini-robotics-sdk && find examples safari_sdk -maxdepth 3 -not -path '*/.*' 2>/dev/null | sort
> ```
> Minimal MCAP logger (`pip install mcap`):
> ```python
> import json, time
> from mcap.writer import Writer
>
> with open("vla_episode.mcap", "wb") as f:
>     writer = Writer(f)
>     writer.start()
>     schema_id = writer.register_schema(
>         name="robot_step", encoding="jsonschema", data=json.dumps({"type": "object"}).encode(),
>     )
>     ch_id = writer.register_channel(schema_id=schema_id, topic="/policy/step", message_encoding="json")
>     for t in range(10):
>         now_ns = time.time_ns()
>         payload = {
>             "step": t,
>             "task_instruction": "pick up the red cube",
>             "observation": {"joint_pos": [0.0, 0.2, -0.4, 0.1, 0.0, 0.0, 0.0]},
>             "action": [0.01 * t, 0.2, -0.4, 0.1, 0.0, 0.0, 0.0],
>         }
>         writer.add_message(ch_id, log_time=now_ns, data=json.dumps(payload).encode(), publish_time=now_ns)
>     writer.finish()
> print("Wrote 10 records to vla_episode.mcap")
> ```
> *Key:* Logging `obs + task + action` in MCAP enables exact replay on failed rollouts.

- [ ] **Ex 2 (Paper Synthesis Table):** Compare **RT-2**, **OpenVLA**, **π0**, **SmolVLA**, and **GR00T N1** in a 5-row table: *Backbone*, *Action Head (discrete tokens vs diffusion/flow)*, *Data*, and *Control Hz*.

> [!check]- Solution — Ex 2
> | Model | Backbone | Action Head | Training Data | Control Hz |
> |---|---|---|---|---|
> | **RT-2** (2023) | PaLI-X / PaLM-E (up to 55B) | Discrete tokens (256 bins) | Web VLM + Google robot demos | ~1–3 Hz |
> | **OpenVLA** (2024) | Llama 2 7B + DINOv2 & SigLIP | Discrete tokens (256 bins) | OXE (~970k real trajs) | ~5 Hz (4090/A100) |
> | **π0** (2024) | PaliGemma (~3B) + action expert | Flow matching (chunks) | Cross-embodiment (~10k+ hrs) | Up to 50 Hz |
> | **SmolVLA** (2025) | SmolVLM-2 (~450M) | Flow matching + async | Community LeRobot datasets | ~20–50 Hz |
> | **GR00T N1** (2025) | Eagle VLM (S2) + DiT (S1) | Diffusion / flow matching | Web + humanoid + Isaac sim | ~1–5 S2 / ~50+ S1 |
>
> **Trend:** Discrete tokens → continuous flow-matching/diffusion action chunks for high-Hz control.

- [ ] **Ex 3 (Try SmolVLA in Colab/Sim):** Fine-tune or run inference with **SmolVLA** (designed to fit normal GPUs!) on a LeRobot simulation task and compare latency vs ACT (fast non-VLM baseline).

> [!check]- Solution — Ex 3
> ```bash
> pip install "lerobot[smolvla]"
> ```
> ```python
> import time, torch
>
> def benchmark_policy(name, fn, warmup=5, iters=30):
>     for _ in range(warmup):
>         fn()
>     if torch.cuda.is_available():
>         torch.cuda.synchronize()
>     t0 = time.perf_counter()
>     for _ in range(iters):
>         fn()
>     if torch.cuda.is_available():
>         torch.cuda.synchronize()
>     ms = ((time.perf_counter() - t0) / iters) * 1000.0
>     print(f"{name:12s} | {ms:6.2f} ms / call | {1000.0 / ms:6.1f} Hz")
>
> # Fine-tune: lerobot-train --policy.path=lerobot/smolvla_base --dataset.repo_id=lerobot/pusht \
> #   --batch_size=8 --steps=5000 --policy.device=cuda --output_dir=outputs/smolvla_pusht
> # Call: benchmark_policy("ACT", lambda: act_policy.select_action(batch))
> #       benchmark_policy("SmolVLA", lambda: smolvla_policy.select_action(batch))
> ```
> *Expected (RTX 4060 / T4):* **ACT** ~5–15 ms/call; **SmolVLA** ~60–180 ms/call (still sustains 20–50 Hz via async chunk execution).

---

### Day 3–7 (~15–25 min/day, Optional Stretch) — Replay, Latency & Mini-VLA from Scratch

- [ ] **Day 3–5:** Log a real or simulated episode into `vla_episode.mcap` and confirm exact `obs + task + action` timestamping.
- [ ] **Day 6–7:** Measure `ACT` vs `SmolVLA` ms/call on your RTX 4060 or Colab T4 and record both numbers next to your **Ex 2** table.
- [ ] **Ex 4 (Mini-VLA from Scratch Capstone):** Combine Stage 3 (`[[Transformers & Attention]]`) with a vision patch encoder and a 7-joint × 256-bin discrete action head (RT-2 / OpenVLA style) in pure PyTorch!

> **Why it matters:** Real robot deployments fail on latency and dropped frames just as often as model accuracy — benchmarking early keeps your control loop honest, and building a tiny VLA end-to-end demystifies every frontier model.

> [!check]- Solution — Ex 4 (Mini-VLA from Scratch)
> ```python
> import torch, torch.nn as nn
>
> class MiniVLA(nn.Module):
>     def __init__(self, vocab_size=64, d_model=128, n_heads=4, n_joints=7, n_bins=256):
>         super().__init__()
>         # 1. Vision patchifier: (B, 3, 64, 64) -> (B, 16, d_model)
>         self.patch = nn.Conv2d(3, d_model, kernel_size=16, stride=16)
>         # 2. Text token embeddings: (B, L) -> (B, L, d_model)
>         self.tok = nn.Embedding(vocab_size, d_model)
>         self.pos = nn.Embedding(32, d_model)
>         # 3. Transformer backbone (same attention idea as Tiny GPT)
>         layer = nn.TransformerEncoderLayer(d_model, n_heads, dim_feedforward=4*d_model, batch_first=True)
>         self.backbone = nn.TransformerEncoder(layer, num_layers=2)
>         # 4. Discretized action head: 7 joints x 256 bins (RT-2 / OpenVLA style)
>         self.n_joints, self.n_bins = n_joints, n_bins
>         self.act_head = nn.Linear(d_model, n_joints * n_bins)
>
>     def forward(self, img, text_ids):
>         vis = self.patch(img).flatten(2).transpose(1, 2)     # (B, 16, D)
>         txt = self.tok(text_ids)                             # (B, L, D)
>         x = torch.cat([vis, txt], dim=1)                     # (B, 16+L, D)
>         x = x + self.pos(torch.arange(x.size(1), device=x.device))
>         h = self.backbone(x)[:, -1, :]                       # summary token (B, D)
>         return self.act_head(h).view(-1, self.n_joints, self.n_bins)
>
> model = MiniVLA()
> img = torch.randn(2, 3, 64, 64)
> cmd = torch.randint(0, 64, (2, 6))
> logits = model(img, cmd)
> print("action logits shape:", tuple(logits.shape), "| pred bins[0]:", logits[0].argmax(-1).tolist())
> ```
> **Expected output:** `action logits shape: (2, 7, 256) | pred bins[0]: [...]` — runs in `< 1s` on CPU or RTX 4060! Swap the discrete `act_head` for a flow-matching head when you advance to `π0` / `SmolVLA`.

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
