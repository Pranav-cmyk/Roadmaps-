# ACT & Diffusion Policy (Imitation Learning)

**Imitation Learning (Behavior Cloning)** bootstraps dexterous manipulation from human demos without months of reward engineering.

### Covariate Shift (Why Naive Cloning Fails)

A driver who only sees center-lane demos drifts `10 cm`, enters unseen states, makes a small error → `20 cm` → spins out. **ACT** (CVAE + Transformer + action chunking + temporal ensembling) and **Diffusion Policy** (iterative denoising over action chunks) suppress compounding drift.

**Read / clone:** [ALOHA / ACT Project Page](https://tonyzhaozh.github.io/aloha/) · [Diffusion Policy Project Page](https://diffusion-policy.cs.columbia.edu/) · [LeRobot Policies Docs (ACT, SmolVLA, π₀)](https://huggingface.co/docs/lerobot/en/index)

### Daily milestones

- [ ] **Day 1 (~40 min) — ACT & Action Chunking:** [ACT for SO-101 with LeRobot](https://www.youtube.com/watch?v=-tkEMLOLEwo) (first ~25 min), [ALOHA / ACT Project Page](https://tonyzhaozh.github.io/aloha/) (architecture figure). *Focus:* CVAE latent `z` for multimodality + temporal ensembling. *Done:* **Ex 1** ACT diagram + **Ex 2** toy simulation.
- [ ] **Day 2 (~45 min) — Diffusion Policy & Training:** [Diffusion Models From Scratch](https://www.youtube.com/watch?v=B4oHJpEJBAA) (first 25 min), [VLA Models Explained](https://www.youtube.com/watch?v=jnCog3oMxzM), [Diffusion Policy Project Page](https://diffusion-policy.cs.columbia.edu/), [LeRobot Policies Docs](https://huggingface.co/docs/lerobot/en/index). *Focus:* denoising over chunk `T_p` captures multimodal paths MSE averages out. *Done:* **Ex 1** both diagrams + **Ex 3** `k=10` vs `k=50` run launched.

### Try it

- [ ] **Ex 1 (Read Both Papers):** Read key architecture figures in **ACT (arXiv:2304.13705)** and **Diffusion Policy (arXiv:2303.04137)** — draw both input→output block diagrams in your own words.

> [!check]- Solution — Ex 1
> **ACT (Action Chunking with Transformers):**
> ```text
> [Train] (joint_pos q_t, chunk a_{t:t+k}) -> CVAE Encoder -> z ~ N(mu, sigma)
> [Train/Eval (z=0)]
>   RGB (overhead+wrist) -> ResNet-18 -> patch tokens \
>   joint_pos q_t        -> linear proj                +-> Transformer Encoder
>   latent z             -> linear proj               /           |
>                        k learned queries -> Transformer Decoder -> a_{t:t+k} (k x D)
>                                             (eval: temporal ensemble exp(-m*i))
> ```
> **Diffusion Policy:**
> ```text
> obs horizon T_o (RGB + state) -> Encoder -> conditioning c
> noise x_K (T_p x D) -> [k=K..1: eps_theta(x_k, c, k), DDPM/DDIM denoise]
>                     -> action chunk x_0 (T_p x D) -> execute first T_a steps
> ```
> **Contrast:** ACT = single-pass CVAE+Transformer (~5–15 ms); Diffusion = iterative denoising (slower, handles sharp multimodality).

- [ ] **Ex 2 (Compare Action Chunking):** On a toy 1-step vs `k=16` chunk prediction task, explain *why* predicting chunks handles brief hesitations/pauses in human demos much better than single-step prediction!

> [!check]- Solution — Ex 2
> ```python
> import numpy as np
>
> demo = np.concatenate([
>     np.linspace(0.0, 0.45, 20),
>     np.full(4, 0.45),
>     np.linspace(0.45, 1.0, 20),
> ])
> pos_1step = [0.45]
> for _ in range(16):
>     x = pos_1step[-1]
>     dx = 0.0 if abs(x - 0.45) < 0.01 else 0.025
>     pos_1step.append(x + dx)
> chunk_16 = demo[20:36]
> print("1-step after 16 steps:", round(pos_1step[-1], 3), "(STUCK)")
> print("k=16 after 16 steps:  ", round(float(chunk_16[-1]), 3), "(EXITED pause)")
> ```
> *Why:* Open-loop chunking turns a Markov ambiguity (*wait vs move?*) into a coherent trajectory, cutting compounding drift ~`k×`.

- [ ] **Ex 3 (Train One Policy):** Train **ACT** on a public LeRobot sim dataset (e.g., `pusht` or `aloha_sim` via Colab/RTX 4060) and test chunk sizes `k=10` vs `k=50`.

> [!check]- Solution — Ex 3
> ```bash
> pip install "lerobot[pusht]"
> lerobot-train --dataset.repo_id=lerobot/pusht --policy.type=act \
>   --policy.chunk_size=10 --policy.n_action_steps=10 --steps=10000 \
>   --batch_size=32 --env.type=pusht --eval.n_episodes=10 --output_dir=outputs/act_k10
> lerobot-train --dataset.repo_id=lerobot/pusht --policy.type=act \
>   --policy.chunk_size=50 --policy.n_action_steps=25 --steps=10000 \
>   --batch_size=32 --env.type=pusht --eval.n_episodes=10 --output_dir=outputs/act_k50
> ```
> *Older LeRobot:* use `python -m lerobot.scripts.train`. Add `--policy.device=cuda` on GPU.
> *Expected:* `k=50` is smoother with fewer stalls; compare `eval/avg_sum_reward` and `eval/pc_success` (excessive `n_action_steps` without temporal ensembling slows reaction).

---

← [[ALOHA Sim (Bimanual Tasks)]]  |  **Next:** [[Open X-Embodiment Dataset]] — Scale beyond single tasks with cross-embodiment real-robot data.
