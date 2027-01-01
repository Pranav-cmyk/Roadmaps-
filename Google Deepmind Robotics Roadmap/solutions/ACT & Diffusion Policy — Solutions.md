# ACT & Diffusion Policy — Solutions
*Back to note: [[ACT & Diffusion Policy]] · Rule: spend 30 min first, then close this file and rewrite from memory.*

## Solution — Ex 1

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


## Solution — Ex 2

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


## Solution — Ex 3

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

