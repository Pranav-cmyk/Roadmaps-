# Gemini Robotics SDK & Frontier VLAs

How **Vision-Language-Action (VLA)** and **Embodied Reasoning (ER)** models close the loop from pixels + language → continuous motor commands.

### System 2 (Think) + System 1 (Act Fast)

- **System 2 (ER VLM, ~1–5 Hz):** high-level spatial planning & common sense.
- **System 1 (VLA / Policy, ~20–50+ Hz):** smooth, continuous reactive joint actions.

**Read / clone:** [Gemini Robotics SDK (`google-deepmind/gemini-robotics-sdk`)](https://github.com/google-deepmind/gemini-robotics-sdk) · [Gemini Robotics Models Overview (2.5, ER 2, On-Device 2)](https://deepmind.google/models/gemini-robotics/) · [OpenVLA (Open 7B VLA)](https://openvla.github.io/) · [Paper (arXiv:2406.09246)](https://arxiv.org/abs/2406.09246) · [RT-2 Paper (arXiv:2307.15818)](https://arxiv.org/abs/2307.15818) · [π0 Paper (arXiv:2410.24164)](https://arxiv.org/abs/2410.24164) · [NVIDIA GR00T N1 Paper (arXiv:2503.14734)](https://arxiv.org/abs/2503.14734) · [SmolVLA Paper (arXiv:2506.01844)](https://arxiv.org/abs/2506.01844)

### Daily milestones

- [ ] **Day 1 (~40 min) — VLA Foundations:** [What Are VLAs?](https://www.youtube.com/watch?v=8dZUOo5xWFw), [Pi0 Generalist VLA](https://www.youtube.com/watch?v=ejk6-ffDXFw), [Gemini Robotics Models](https://deepmind.google/models/gemini-robotics/). *Focus:* S2 vs S1 dual-speed loop; discrete tokens vs flow matching/diffusion. *Done:* dual-speed diagram sketched from memory.
- [ ] **Day 2 (~45 min) — Frontier Papers & SDK:** [How VLA Models Work](https://www.youtube.com/watch?v=fRVtOCbOnJI), [Exploring VLAs (Pi0.5)](https://www.youtube.com/watch?v=J_M4ctnzYp4), [gemini-robotics-sdk](https://github.com/google-deepmind/gemini-robotics-sdk), [OpenVLA](https://openvla.github.io/) ([arXiv:2406.09246](https://arxiv.org/abs/2406.09246)), [RT-2](https://arxiv.org/abs/2307.15818), [π0](https://arxiv.org/abs/2410.24164), [GR00T N1](https://arxiv.org/abs/2503.14734), [SmolVLA](https://arxiv.org/abs/2506.01844). *Focus:* SDK obs/action/MCAP wrapping + backbone latency. *Done:* **Ex 1**–**Ex 3** complete.

### Try it

- [ ] **Ex 1 (Explore `gemini-robotics-sdk`):** Read the repo's `examples/` and `safari_sdk/` layout to see how robot observations, task strings, and actions are wrapped and logged (e.g., MCAP!).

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

- [ ] **Ex 3 (Try SmolVLA in Colab/Sim):** Fine-tune or run inference with **SmolVLA** (designed to fit normal GPUs!) on a LeRobot simulation task and compare latency vs ACT.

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

← [[LeRobot End-to-End Pipeline]]  |  **Next:** [[Headless RPi 5 ROS 2 Setup]] — Take your software stack off the laptop and onto your headless Raspberry Pi 5.
