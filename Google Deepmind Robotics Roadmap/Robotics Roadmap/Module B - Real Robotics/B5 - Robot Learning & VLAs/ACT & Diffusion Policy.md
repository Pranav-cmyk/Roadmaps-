# ACT & Diffusion Policy (Imitation Learning)

**Imitation Learning (Behavior Cloning)** is how Figure, Physical Intelligence, and Google DeepMind bootstrap complex manipulation from human demos — instead of spending months engineering fragile reward functions!

### Covariate Shift (Why Naive Cloning Fails)

A student watching a driver drive only sees **center-of-lane** frames. Once the student takes the wheel and drifts `10 cm` right, they enter a state they **never saw in demos** — make a tiny mistake → drift `20 cm` → spin off the road!
**ACT** (CVAE + Transformer + action chunking + temporal ensembling) and **Diffusion Policy** (iterative denoising over action chunks) dramatically cut compounding drift!

**Read / clone:** [ALOHA / ACT Project Page](https://tonyzhaozh.github.io/aloha/) · [Diffusion Policy Project Page](https://diffusion-policy.cs.columbia.edu/) · [LeRobot Policies Docs (ACT, SmolVLA, π₀)](https://huggingface.co/docs/lerobot/en/index)

### Daily milestones

- [ ] **Day 1 (~40 min) — ACT Architecture & Action Chunking:** Follow [Train an ACT Policy for SO-101 with LeRobot](https://www.youtube.com/watch?v=-tkEMLOLEwo) (first ~25 min: dataset layout → chunked training) and inspect the architecture diagram on the [ALOHA / ACT Project Page](https://tonyzhaozh.github.io/aloha/).
	- **Learn specifically:** How the CVAE latent style variable `z` handles multimodal human demos, and how temporal ensembling averages overlapping action chunks at inference.
	- **Done when:** You sketch ACT's block diagram in **Ex 1** and run the toy chunking comparison in **Ex 2**.
- [ ] **Day 2 (~45 min) — Diffusion Policy & LeRobot Training:** Watch [Diffusion Models From Scratch (Score-Based)](https://www.youtube.com/watch?v=B4oHJpEJBAA) (first 25 min: forward noise + iterative denoising) and [Vision-Language-Action (VLA) Models Explained](https://www.youtube.com/watch?v=jnCog3oMxzM), then check the [Diffusion Policy Project Page](https://diffusion-policy.cs.columbia.edu/) and [LeRobot Policies Docs (ACT, SmolVLA, π₀)](https://huggingface.co/docs/lerobot/en/index).
	- **Learn specifically:** Why iterative denoising over an action chunk `T_p` captures multi-modal paths (go left *or* right around an obstacle) where plain MSE averages into the obstacle.
	- **Done when:** You complete **Ex 1** (both diagrams) and launch your **Ex 3** `k=10` vs `k=50` ACT run.

### Try it

- [ ] **Ex 1 (Read Both Papers):** Read key architecture figures in **ACT (arXiv:2304.13705)** and **Diffusion Policy (arXiv:2303.04137)** — draw both input→output block diagrams in your own words.

> [!check]- Solution — Ex 1
> **ACT (Action Chunking with Transformers):**
> ```text
> [Training only]
>   (joint_pos q_t, action chunk a_{t:t+k}) -> CVAE Encoder -> latent style z ~ N(mu, sigma)
>
> [Training & Inference (z = 0 at test time)]
>   RGB images (overhead + wrist) -> ResNet-18 -> patch tokens \
>   joint_pos q_t                 -> linear proj                +-> Transformer Encoder
>   latent style z                -> linear proj               /           |
>                                                                          v
>                                    k learned position queries -> Transformer Decoder
>                                                                          |
>                                                                          v
>                                                       action chunk a_{t:t+k} (k x D)
>                                                 (at inference: temporal ensemble exp(-m*i))
> ```
>
> **Diffusion Policy:**
> ```text
>   obs horizon T_o (RGB + state) -> Vision/State Encoder -> conditioning vector c
>   Gaussian noise x_K (T_p x D)  --+
>                                   v
>                        [Repeat k = K..1 steps]
>                        Noise-prediction U-Net / Transformer eps_theta(x_k, c, k)
>                        x_{k-1} = DDPM/DDIM denoise update
>                                   |
>                                   v
>                 predicted action chunk x_0 (T_p x D) -> execute first T_a steps (receding horizon)
> ```
> **Key contrast:** ACT uses a **CVAE + single-pass Transformer** (ultra-fast ~5–15 ms inference); Diffusion Policy uses **iterative denoising** (slower per chunk, naturally handles sharp multimodal distributions!).

- [ ] **Ex 2 (Compare Action Chunking):** On a toy 1-step vs `k=16` chunk prediction task, explain *why* predicting chunks handles brief hesitations/pauses in human demos much better than single-step prediction!

> [!check]- Solution — Ex 2
> Run this toy Python simulation showing why 1-step prediction gets stuck during a human pause while `k=16` chunking glides cleanly through it:
> ```python
> import numpy as np
>
> # Human demo: arm moves smoothly x=0 -> 1, hesitates for 4 steps at x=0.45, then finishes
> demo = np.concatenate([
>     np.linspace(0.0, 0.45, 20),
>     np.full(4, 0.45),             # human pause!
>     np.linspace(0.45, 1.0, 20),
> ])
>
> # 1) 1-step Markov policy trained on (x_t -> x_{t+1}) at pause state x=0.45:
> # Average next state at x=0.45 is dominated by 0.45 -> policy FREEZES forever!
> pos_1step = [0.45]
> for _ in range(16):
>     x = pos_1step[-1]
>     # At pause region, average delta ≈ 0 if policy predicts only 1 step ahead
>     dx = 0.0 if abs(x - 0.45) < 0.01 else 0.025
>     pos_1step.append(x + dx)
>
> # 2) k=16 action-chunk policy commits to the future window demo[t : t+16]:
> t_pause = 20
> chunk_16 = demo[t_pause : t_pause + 16]
>
> print("1-step policy after 16 steps:  ", round(pos_1step[-1], 3), " (STUCK at pause!)")
> print("k=16 chunk after 16 steps:     ", round(float(chunk_16[-1]), 3), " (EXITED pause cleanly!)")
> ```
> **Why it wins:** Predicting `k=16` steps open-loop turns a Markovian ambiguity (*"should I sit still or move?"*) into a coherent future trajectory (*"pause 4 steps, then keep moving toward `x=0.77`"*), cutting compounding drift by `~k×`!

- [ ] **Ex 3 (Train One Policy):** Train **ACT** on a public LeRobot sim dataset (e.g., `pusht` or `aloha_sim` via Colab/RTX 4060) and test chunk sizes `k=10` vs `k=50`.

> [!check]- Solution — Ex 3
> ```bash
> pip install "lerobot[pusht]"
>
> # Run 1: Short chunk (k=10)
> lerobot-train \
>   --dataset.repo_id=lerobot/pusht \
>   --policy.type=act \
>   --policy.chunk_size=10 \
>   --policy.n_action_steps=10 \
>   --steps=10000 \
>   --batch_size=32 \
>   --env.type=pusht \
>   --eval.n_episodes=10 \
>   --output_dir=outputs/act_k10
>
> # Run 2: Longer chunk (k=50)
> lerobot-train \
>   --dataset.repo_id=lerobot/pusht \
>   --policy.type=act \
>   --policy.chunk_size=50 \
>   --policy.n_action_steps=25 \
>   --steps=10000 \
>   --batch_size=32 \
>   --env.type=pusht \
>   --eval.n_episodes=10 \
>   --output_dir=outputs/act_k50
> ```
> *(On older LeRobot versions, swap `lerobot-train` for `python -m lerobot.scripts.train`. Add `--policy.device=cuda` on RTX 4060/Colab.)*
>
> **Expected comparison:** `k=50` produces noticeably smoother trajectories with fewer hesitation stalls than `k=10`, though if `n_action_steps` is set too high without temporal ensembling, reaction to sudden perturbations slows down — log `eval/avg_sum_reward` and `eval/pc_success` side by side!

---

← [[ALOHA Sim (Bimanual Tasks)]]  |  **Next:** [[Open X-Embodiment Dataset]] — Scale beyond single tasks with cross-embodiment real-robot data.
