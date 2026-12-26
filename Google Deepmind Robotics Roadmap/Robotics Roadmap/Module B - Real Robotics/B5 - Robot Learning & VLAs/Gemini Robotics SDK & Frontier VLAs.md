# Gemini Robotics SDK & Frontier VLAs

Straight from your X post (#19) — and literally the **core mission of Google DeepMind Robotics and Figure**! Understand how **Vision-Language-Action (VLA)** and **Embodied Reasoning (ER)** models close the loop from pixels + English instructions → continuous robot motor commands.

### System 2 (Think) + System 1 (Act Fast)

Modern humanoids split intelligence into two speeds:
- **System 2 (Embodied Reasoning VLM, ~1–5 Hz):** *"To make tea, first pick up the kettle, pour into the mug, then stop before spilling."* (High-level spatial planning & common sense.)
- **System 1 (Fast VLA / Policy, ~20–50+ Hz):** Outputs smooth, reactive joint actions continuously so the hand catches slips and balances smoothly!

**Read / clone:** [Gemini Robotics SDK (`google-deepmind/gemini-robotics-sdk`)](https://github.com/google-deepmind/gemini-robotics-sdk) · [Gemini Robotics Models Overview (2.5, ER 2, On-Device 2)](https://deepmind.google/models/gemini-robotics/) · [OpenVLA (Open 7B VLA)](https://openvla.github.io/) · [Paper (arXiv:2406.09246)](https://arxiv.org/abs/2406.09246) · [RT-2 Paper (arXiv:2307.15818)](https://arxiv.org/abs/2307.15818) · [π0 Paper (arXiv:2410.24164)](https://arxiv.org/abs/2410.24164) · [NVIDIA GR00T N1 Paper (arXiv:2503.14734)](https://arxiv.org/abs/2503.14734) · [SmolVLA Paper (arXiv:2506.01844)](https://arxiv.org/abs/2506.01844)

### Daily milestones

- [ ] **Day 1 (~40 min) — VLA Foundations (Discrete Tokens vs Flow Matching):** Watch [LLMs Meet Robotics: What Are Vision-Language-Action Models?](https://www.youtube.com/watch?v=8dZUOo5xWFw) and [Pi0 — Generalist VLA Policy for Robots](https://www.youtube.com/watch?v=ejk6-ffDXFw), then skim [Gemini Robotics Models Overview (2.5, ER 2, On-Device 2)](https://deepmind.google/models/gemini-robotics/).
	- **Learn specifically:** System 2 (slow embodied reasoning VLM, 1–5 Hz) vs System 1 (fast reactive motor policy, 20–50+ Hz), and discrete action tokenization vs flow-matching/diffusion action heads.
	- **Done when:** You can sketch the dual-speed VLA loop without notes.
- [ ] **Day 2 (~45 min) — Frontier VLA Papers & SDK Architecture:** Watch [The Future of Robotics: How VLA Models Work](https://www.youtube.com/watch?v=fRVtOCbOnJI) and [Exploring Vision-Language-Action Models (incl. Pi0.5)](https://www.youtube.com/watch?v=J_M4ctnzYp4), while scanning [Gemini Robotics SDK (`google-deepmind/gemini-robotics-sdk`)](https://github.com/google-deepmind/gemini-robotics-sdk) plus the abstract/architecture figures of [OpenVLA (Open 7B VLA)](https://openvla.github.io/) ([arXiv:2406.09246](https://arxiv.org/abs/2406.09246)), [RT-2 Paper (arXiv:2307.15818)](https://arxiv.org/abs/2307.15818), [π0 Paper (arXiv:2410.24164)](https://arxiv.org/abs/2410.24164), [NVIDIA GR00T N1 Paper (arXiv:2503.14734)](https://arxiv.org/abs/2503.14734), and [SmolVLA Paper (arXiv:2506.01844)](https://arxiv.org/abs/2506.01844).
	- **Learn specifically:** How `gemini-robotics-sdk` wraps observations, language instructions, actions, and MCAP episode logs, and how backbone size maps to edge latency.
	- **Done when:** You finish **Ex 1**, **Ex 2** (5-row synthesis table), and **Ex 3** (SmolVLA vs ACT latency benchmark).

### Try it

- [ ] **Ex 1 (Explore `gemini-robotics-sdk`):** Read the repo's `examples/` and `safari_sdk/` layout to see how robot observations, task strings, and actions are wrapped and logged (e.g., MCAP!).

> [!check]- Solution — Ex 1
> ```bash
> git clone --depth 1 https://github.com/google-deepmind/gemini-robotics-sdk.git
> cd gemini-robotics-sdk
> find examples safari_sdk -maxdepth 3 -not -path '*/.*' 2>/dev/null | sort
> ```
> **Key architectural pattern (and a minimal runnable MCAP logging example using `pip install mcap`):**
> ```python
> import json, time
> from mcap.writer import Writer
>
> with open("vla_episode.mcap", "wb") as f:
>     writer = Writer(f)
>     writer.start()
>     schema_id = writer.register_schema(
>         name="robot_step",
>         encoding="jsonschema",
>         data=json.dumps({"type": "object"}).encode(),
>     )
>     ch_id = writer.register_channel(
>         schema_id=schema_id,
>         topic="/policy/step",
>         message_encoding="json",
>     )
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
> print("Wrote 10 synchronized observation/task/action records to vla_episode.mcap")
> ```
> **What to notice in `gemini-robotics-sdk`:** Decoupling `observation + language instruction → policy → action` and logging every step to MCAP lets you replay exact model inputs whenever a rollout fails!

- [ ] **Ex 2 (Paper Synthesis Table):** Compare **RT-2**, **OpenVLA**, **π0**, **SmolVLA**, and **GR00T N1** in a 5-row table: *Backbone*, *Action Head (discrete tokens vs diffusion/flow)*, *Data*, and *Control Hz*.

> [!check]- Solution — Ex 2
>
> | Model | Backbone | Action Head | Training Data | Typical Control Hz |
> |---|---|---|---|---|
> | **RT-2** (2023) | PaLI-X / PaLM-E VLM (up to 55B) | Discrete action tokens (256 bins per dim) | Web VLM data + Google robot demos (13 tasks/eval) | ~1–3 Hz |
> | **OpenVLA** (2024) | Llama 2 7B + fused DINOv2 & SigLIP | Discrete action tokens (256 bins) | Open X-Embodiment (~970k real trajectories) | ~5 Hz (4090/A100) |
> | **π0** (2024) | PaliGemma VLM (~3B) + action expert | Continuous **flow matching** over action chunks | Cross-embodiment dexterous real data (~10k+ hrs) | Up to 50 Hz (chunked) |
> | **SmolVLA** (2025) | SmolVLM-2 (~450M, compact!) | Continuous **flow matching** + async inference | Community LeRobot datasets (OXE/open robot data) | ~20–50 Hz (chunked, consumer GPU!) |
> | **GR00T N1** (2025) | Dual-system: Eagle VLM (S2) + DiT (S1) | **Diffusion / flow matching** action transformer | Web + real humanoid + synthetic sim (Isaac/GR00T) | ~1–5 Hz S2 / ~50+ Hz S1 |
>
> **Core trend:** The field rapidly moved from slow **discrete tokens** (RT-2/OpenVLA) to **continuous flow-matching/diffusion action chunks** (π0, SmolVLA, GR00T N1) for smooth, high-frequency dexterous control!

- [ ] **Ex 3 (Try SmolVLA in Colab/Sim):** Fine-tune or run inference with **SmolVLA** (designed to fit normal GPUs!) on a LeRobot simulation task and compare latency vs ACT.

> [!check]- Solution — Ex 3
> ```bash
> pip install "lerobot[smolvla]"
> ```
> Quick latency benchmark comparing forward-pass inference time (SmolVLA vs ACT) on your RTX 4060 / Colab GPU:
> ```python
> import time
> import torch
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
> # Fine-tune SmolVLA on a single GPU / Colab T4 with LeRobot:
> # lerobot-train \
> #   --policy.path=lerobot/smolvla_base \
> #   --dataset.repo_id=lerobot/pusht \
> #   --batch_size=8 \
> #   --steps=5000 \
> #   --policy.device=cuda \
> #   --output_dir=outputs/smolvla_pusht
>
> # Once loaded (`act_policy` and `smolvla_policy` on `device`), wrap with:
> # benchmark_policy("ACT",     lambda: act_policy.select_action(batch))
> # benchmark_policy("SmolVLA", lambda: smolvla_policy.select_action(batch))
> ```
> **Expected comparison (RTX 4060 / Colab T4):** **ACT** runs in ~`5–15 ms` per chunk call (fast single-pass Transformer, no language backbone); **SmolVLA** runs in ~`60–180 ms` per chunk call (VLM + flow-matching denoising steps), which still sustains smooth **20–50 Hz** robot control by executing an action chunk asynchronously between VLM queries!

---

← [[LeRobot End-to-End Pipeline]]  |  **Next:** [[Headless RPi 5 ROS 2 Setup]] — Take your software stack off the laptop and onto your headless Raspberry Pi 5.
