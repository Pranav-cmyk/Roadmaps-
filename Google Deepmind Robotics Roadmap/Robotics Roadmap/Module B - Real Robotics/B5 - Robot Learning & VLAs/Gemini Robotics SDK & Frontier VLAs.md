# Gemini Robotics SDK & Frontier VLAs

Straight from your X post (#19) — and literally the **core mission of Google DeepMind Robotics and Figure**! Understand how **Vision-Language-Action (VLA)** and **Embodied Reasoning (ER)** models close the loop from pixels + English instructions → continuous robot motor commands.

### System 2 (Think) + System 1 (Act Fast)

Modern humanoids split intelligence into two speeds:
- **System 2 (Embodied Reasoning VLM, ~1–5 Hz):** *"To make tea, first pick up the kettle, pour into the mug, then stop before spilling."* (High-level spatial planning & common sense.)
- **System 1 (Fast VLA / Policy, ~20–50+ Hz):** Outputs smooth, reactive joint actions continuously so the hand catches slips and balances smoothly!

**Read / clone:** [Gemini Robotics SDK (`google-deepmind/gemini-robotics-sdk`)](https://github.com/google-deepmind/gemini-robotics-sdk) · [Gemini Robotics Models Overview (2.5, ER 2, On-Device 2)](https://deepmind.google/models/gemini-robotics/) · [OpenVLA (Open 7B VLA)](https://openvla.github.io/) · [Paper (arXiv:2406.09246)](https://arxiv.org/abs/2406.09246) · [RT-2 Paper (arXiv:2307.15818)](https://arxiv.org/abs/2307.15818) · [π0 Paper (arXiv:2410.24164)](https://arxiv.org/abs/2410.24164) · [NVIDIA GR00T N1 Paper (arXiv:2503.14734)](https://arxiv.org/abs/2503.14734) · [SmolVLA Paper (arXiv:2506.01844)](https://arxiv.org/abs/2506.01844)

### Watch & learn

1. **VLA Series (Ep. 1 & 2):** Start with [LLMs Meet Robotics: What Are Vision-Language-Action Models?](https://www.youtube.com/watch?v=8dZUOo5xWFw) and [Pi0 — Generalist VLA Policy for Robots](https://www.youtube.com/watch?v=ejk6-ffDXFw).
2. **Broader VLA Landscape:** Watch [The Future of Robotics: How VLA Models Work](https://www.youtube.com/watch?v=fRVtOCbOnJI) and [Exploring Vision-Language-Action Models (incl. Pi0.5)](https://www.youtube.com/watch?v=J_M4ctnzYp4) so you can compare Gemini Robotics against open VLAs.

### Try it

- [ ] **Ex 1 (Explore `gemini-robotics-sdk`):** Read the repo's `examples/` and `safari_sdk/` layout to see how robot observations, task strings, and actions are wrapped and logged (e.g., MCAP!).
- [ ] **Ex 2 (Paper Synthesis Table):** Compare **RT-2**, **OpenVLA**, **π0**, **SmolVLA**, and **GR00T N1** in a 5-row table: *Backbone*, *Action Head (discrete tokens vs diffusion/flow)*, *Data*, and *Control Hz*.
- [ ] **Ex 3 (Try SmolVLA in Colab/Sim):** Fine-tune or run inference with **SmolVLA** (designed to fit normal GPUs!) on a LeRobot simulation task and compare latency vs ACT.

---

← [[LeRobot End-to-End Pipeline]]  |  **Next:** [[Headless RPi 5 ROS 2 Setup]] — Take your software stack off the laptop and onto your headless Raspberry Pi 5.
