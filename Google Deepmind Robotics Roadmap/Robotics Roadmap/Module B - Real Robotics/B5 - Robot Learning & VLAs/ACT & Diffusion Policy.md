# ACT & Diffusion Policy (Imitation Learning)

**Imitation Learning (Behavior Cloning)** is how Figure, Physical Intelligence, and Google DeepMind bootstrap complex manipulation from human demos — instead of spending months engineering fragile reward functions!

### Covariate Shift (Why Naive Cloning Fails)

A student watching a driver drive only sees **center-of-lane** frames. Once the student takes the wheel and drifts `10 cm` right, they enter a state they **never saw in demos** — make a tiny mistake → drift `20 cm` → spin off the road!
**ACT** (CVAE + Transformer + action chunking + temporal ensembling) and **Diffusion Policy** (iterative denoising over action chunks) dramatically cut compounding drift!

**Read / clone:** [ALOHA / ACT Project Page](https://tonyzhaozh.github.io/aloha/) · [Diffusion Policy Project Page](https://diffusion-policy.cs.columbia.edu/) · [LeRobot Policies Docs (ACT, SmolVLA, π₀)](https://huggingface.co/docs/lerobot/en/index)

### Watch & learn

1. **Hands-On ACT Training:** Follow [Train an ACT Policy for SO-101 with LeRobot](https://www.youtube.com/watch?v=-tkEMLOLEwo) step by step (data format → training → rollout).
2. **Diffusion Policy Intuition:** Pair [Diffusion Models From Scratch (Score-Based)](https://www.youtube.com/watch?v=B4oHJpEJBAA) with [Vision-Language-Action (VLA) Models Explained](https://www.youtube.com/watch?v=jnCog3oMxzM) to understand why 50–100 Hz action chunking crushes naive frame-by-frame MSE.

### Try it

- [ ] **Ex 1 (Read Both Papers):** Read key architecture figures in **ACT (arXiv:2304.13705)** and **Diffusion Policy (arXiv:2303.04137)** — draw both input→output block diagrams in your own words.
- [ ] **Ex 2 (Compare Action Chunking):** On a toy 1-step vs `k=16` chunk prediction task, explain *why* predicting chunks handles brief hesitations/pauses in human demos much better than single-step prediction!
- [ ] **Ex 3 (Train One Policy):** Train **ACT** on a public LeRobot sim dataset (e.g., `pusht` or `aloha_sim` via Colab/RTX 4060) and test chunk sizes `k=10` vs `k=50`.

---

← [[ALOHA Sim (Bimanual Tasks)]]  |  **Next:** [[Open X-Embodiment Dataset]] — Scale beyond single tasks with cross-embodiment real-robot data.
