# Diffusion & Flow Matching (For Robot Policies!)

*1-Week Module · Module A (AI & PyTorch) · Goal: Beat MSE mean-collapse by sampling multimodal robot actions with flow matching*

## 1. Introduction

A robot can dodge a pole **left (`-1`)** or **right (`+1`)** — both are valid. Plain **MSE** (Mean Squared Error) averages them to **`0`** and crashes straight into the pole. **Diffusion Policy** and **π0 (Flow Matching)** learn the full distribution so they sample cleanly onto **either `-1` OR `+1`**. This module unlocks the action-head math used in Stage 4 of the **Sim → Humanoid** progression (`aloha_sim` + `lerobot` manipulation policies).

**Read / clone:** [Diffusion Policy (Columbia — Paper & Code)](https://diffusion-policy.cs.columbia.edu/) · [π0: Flow Matching VLA Paper (arXiv:2410.24164)](https://arxiv.org/abs/2410.24164) · [Diffusion Policy Paper (arXiv:2303.04137)](https://arxiv.org/abs/2303.04137)

## 2. Quickstart — Jump Straight to What We're Building

See the core straight-line flow-matching interpolation between noise `z` and target action `x1` in 4 lines:

```python
import torch
z, x1, t = torch.randn(4, 1), torch.tensor([[-1.0], [1.0], [-1.0], [1.0]]), torch.tensor([[0.0], [0.5], [0.8], [1.0]])
xt, v_star = (1.0 - t) * z + t * x1, x1 - z
print("t=0..1 xt:", xt.squeeze().round(decimals=2).tolist(), "| v*:", v_star.squeeze().round(decimals=2).tolist())
```

**Expected output:** `xt` smoothly travels from pure noise at `t=0` to exact `-1.0`/`+1.0` actions at `t=1` along constant velocity `v*`.

## 3. Daily Milestones (1-Week Module)

### Day 1 (~35 min) — Score Fields & Denoising

- [ ] Watch [Physics Behind Diffusion](https://www.youtube.com/watch?v=R0uMcXsfo2o) + [DDPM Animated](https://www.youtube.com/watch?v=EhndHhIvWWw).
- [ ] **Book (*Illustrated Guide to AI*):** Read **Ch. 9 — Video and Image Generation** (*"AI videos are brownian motion backwards"*, p. 295; Code p. 334, Ex p. 345).
- [ ] Compare MSE mean-collapse (averaging conflicting choices) against denoising vector fields (arrows steering noise back to real actions).
- [ ] Run **Ex 1** and confirm MSE outputs `~0.0`.

> **Why it matters:** Human demonstrations are messy and multimodal — averaging two good trajectories often produces a bad one.

**Try it:**

- [ ] **Ex 1 (Multimodal Failure Demo):** Create a 1D dataset where half the targets are `-1` and half are `+1` for input `x=0`. Train a tiny MSE MLP (Mean Squared Error multilayer perceptron) and watch it stubbornly output `0`.

> [!check]- Solution — Ex 1
> ```python
> import torch, torch.nn as nn
> torch.manual_seed(0)
> X = torch.zeros(512, 1)
> y = torch.where(torch.rand(512, 1) < 0.5, -1.0, 1.0)
> mlp = nn.Sequential(nn.Linear(1, 32), nn.ReLU(), nn.Linear(32, 1))
> opt = torch.optim.Adam(mlp.parameters(), lr=1e-2)
> for _ in range(300):
>     loss = ((mlp(X) - y) ** 2).mean()  # MSE loss
>     opt.zero_grad(); loss.backward(); opt.step()
> print(f"MSE prediction = {mlp(torch.zeros(1, 1)).item():+.4f}  (loss = {loss.item():.4f})")
> ```
> Output: `pred ≈ 0.00`, `loss ≈ 1.00` — MSE always minimizes to $\mathbb{E}[Y] = 0$.

### Day 2 (~45 min) — DDPM & Flow Matching

- [ ] Watch [Diffusion Math](https://www.youtube.com/watch?v=HoKDTa5jHvg) ($\epsilon_\theta$, noise predictor; `<= 45m` slice) + skim [Score-Based From Scratch](https://www.youtube.com/watch?v=B4oHJpEJBAA) + [π0 Paper](https://arxiv.org/abs/2410.24164).
- [ ] Focus on the straight linear path $x_t = (1-t)z + t x_{\text{data}}$ and velocity target $v^* = x_{\text{data}} - z$.
- [ ] Run **Ex 2** so 500 generated samples split cleanly into `-1` and `+1`.

> **Why it matters:** Flow matching turns hard multi-step denoising into straight paths, making real-time robot control much faster.

**Try it:**

- [ ] **Ex 2 (1D Toy DDPM / Flow Matching):** Train a tiny 3-layer network to reverse Gaussian noise (or learn a velocity field $v_\theta(x_t, t)$ from noise to data) on the exact same `{-1, +1}` dataset (or 2D spiral). Plot 500 generated samples — verify both modes survive!

> [!check]- Solution — Ex 2 (Clean 1D Flow Matching in 25 Lines!)
> ```python
> import torch, torch.nn as nn, matplotlib.pyplot as plt
> torch.manual_seed(0)
> net = nn.Sequential(nn.Linear(2, 64), nn.SiLU(), nn.Linear(64, 64), nn.SiLU(), nn.Linear(64, 1))
> opt = torch.optim.Adam(net.parameters(), lr=3e-3)
> for _ in range(2000):
>     x1 = torch.where(torch.rand(256, 1) < 0.5, -1.0, 1.0)  # real data targets
>     z, t = torch.randn_like(x1), torch.rand(256, 1)  # Gaussian noise & random time in [0, 1]
>     xt = (1.0 - t) * z + t * x1  # point along straight path
>     loss = ((net(torch.cat([xt, t], dim=1)) - (x1 - z)) ** 2).mean()  # match velocity (x1 - z)
>     opt.zero_grad(); loss.backward(); opt.step()
> with torch.no_grad():
>     x, steps = torch.randn(500, 1), 40  # start from pure noise
>     dt = 1.0 / steps  # Euler step size
>     for i in range(steps):
>         t_cur = torch.full_like(x, i * dt)
>         x = x + dt * net(torch.cat([x, t_cur], dim=1))  # step along learned velocity
> samples = x.squeeze().numpy()
> left, mid, right = (samples < -0.5).sum(), ((samples >= -0.5) & (samples <= 0.5)).sum(), (samples > 0.5).sum()
> print(f"Mode counts -> left(<-0.5): {left}, crash([-0.5,0.5]): {mid}, right(>0.5): {right}")
> plt.hist(samples, bins=40); plt.title("1D Flow Matching Samples (Both Modes Survive!)"); plt.show()
> ```
> Expect ~240–260 samples near `-1` and `+1`, ~0 near `0` (same straight-path objective as **π0**).

### Day 3 (~30 min) — Robot Action Policies & VLAs

- [ ] Watch [VLA Models Explained](https://www.youtube.com/watch?v=jnCog3oMxzM) + skim figures in [Diffusion Policy](https://diffusion-policy.cs.columbia.edu/) ([arXiv:2303.04137](https://arxiv.org/abs/2303.04137)).
- [ ] Focus on action chunking (predicting e.g. 16 future steps at once) + 5–10 denoising steps for 50–100 Hz control.
- [ ] Check done: you're ready for [[ROS 2 Jazzy Core]].

> **Why it matters:** Chunking actions keeps motions smooth while fast denoising lets a heavy model command real hardware at high rates.

## 4. Key Terms Used

| Term / Symbol | Plain-English meaning |
|---|---|
| `MSE` | Mean Squared Error: average squared gap (collapses two modes into their average) |
| `Multimodal` | A task with more than one valid answer (e.g., dodge left OR right) |
| `E[Y]` | Expected value (the average of all valid answers) |
| `DDPM` | Denoising Diffusion Probabilistic Model (generates data by removing noise step by step) |
| `ε_θ` | Neural net (`θ` = weights) trained to predict added noise `ε` |
| `Flow matching` | Learns a straight velocity path pushing random noise toward real data |
| `x_t` / `z` / `x_data` | Point at time `t` / starting Gaussian noise / real target sample |
| `v_θ` / `v*` | Predicted velocity field / target straight-line velocity (`x_data - z`) |
| `t` / `dt` | Progress time from `0` (noise) to `1` (data) / small step size per update |
| `SiLU` | Smooth activation (`x * sigmoid(x)`) common in diffusion & flow nets |
| `VLA` / `π0` | Vision-Language-Action model / Physical Intelligence's flow-matching VLA |
| `Action chunking` / `Hz` | Predicting a block of future actions at once / control updates per second |

## 5. Next Module

← [[Transformers & Attention]]  |  **Next:** [[ROS 2 Jazzy Core]] — Jump straight into the live robotics middleware running on Linux.
