# Diffusion & Flow Matching (For Robot Policies!)

A robot can dodge a pole **left (`-1`)** or **right (`+1`)** — both valid. **MSE** averages them to **`0`** and crashes into the pole. **Diffusion Policy** and **π0 (Flow Matching)** sample cleanly onto **either `-1` OR `+1`**.

**Read / clone:** [Diffusion Policy (Columbia — Paper & Code)](https://diffusion-policy.cs.columbia.edu/) · [π0: Flow Matching VLA Paper (arXiv:2410.24164)](https://arxiv.org/abs/2410.24164) · [Diffusion Policy Paper (arXiv:2303.04137)](https://arxiv.org/abs/2303.04137)

### Daily milestones

- [ ] **Day 1 (~35 min) — Score Fields & Denoising:** [Physics Behind Diffusion](https://www.youtube.com/watch?v=R0uMcXsfo2o) + [DDPM Animated](https://www.youtube.com/watch?v=EhndHhIvWWw). *Focus:* MSE mean-collapse vs denoising vector fields. *Done:* **Ex 1** outputs `~0.0`.
- [ ] **Day 2 (~45 min) — DDPM & Flow Matching:** [Diffusion Math](https://www.youtube.com/watch?v=HoKDTa5jHvg) ($\epsilon_\theta$) + skim [Score-Based From Scratch](https://www.youtube.com/watch?v=B4oHJpEJBAA) + [π0 Paper](https://arxiv.org/abs/2410.24164). *Focus:* linear path $x_t = (1-t)z + t x_{\text{data}}$, target $v^* = x_{\text{data}} - z$. *Done:* **Ex 2** splits 500 samples cleanly into `-1`/`+1`.
- [ ] **Day 3 (~30 min) — Robot Action Policies & VLAs:** [VLA Models Explained](https://www.youtube.com/watch?v=jnCog3oMxzM) + skim figures in [Diffusion Policy](https://diffusion-policy.cs.columbia.edu/) ([arXiv:2303.04137](https://arxiv.org/abs/2303.04137)). *Focus:* action chunking (e.g., 16 steps) + 5–10 denoising steps for 50–100 Hz control. *Done:* ready for [[ROS 2 Jazzy Core]].

### Try it

- [ ] **Ex 1 (Multimodal Failure Demo):** Create a 1D dataset where half the targets are `-1` and half are `+1` for input `x=0`. Train a tiny MSE MLP and watch it stubbornly output `0`.

> [!check]- Solution — Ex 1
> ```python
> import torch, torch.nn as nn
> torch.manual_seed(0)
> X = torch.zeros(512, 1)
> y = torch.where(torch.rand(512, 1) < 0.5, -1.0, 1.0)
> mlp = nn.Sequential(nn.Linear(1, 32), nn.ReLU(), nn.Linear(32, 1))
> opt = torch.optim.Adam(mlp.parameters(), lr=1e-2)
> for _ in range(300):
>     loss = ((mlp(X) - y) ** 2).mean()
>     opt.zero_grad(); loss.backward(); opt.step()
> print(f"MSE prediction = {mlp(torch.zeros(1, 1)).item():+.4f}  (loss = {loss.item():.4f})")
> ```
> Output: `pred ≈ 0.00`, `loss ≈ 1.00` — MSE always minimizes to $\mathbb{E}[Y] = 0$.

- [ ] **Ex 2 (1D Toy DDPM / Flow Matching):** Train a tiny 3-layer network to reverse Gaussian noise (or learn a velocity field $v_\theta(x_t, t)$ from noise to data) on the exact same `{-1, +1}` dataset (or 2D spiral). Plot 500 generated samples — verify both modes survive!

> [!check]- Solution — Ex 2 (Clean 1D Flow Matching in 25 Lines!)
> ```python
> import torch, torch.nn as nn, matplotlib.pyplot as plt
> torch.manual_seed(0)
> net = nn.Sequential(nn.Linear(2, 64), nn.SiLU(), nn.Linear(64, 64), nn.SiLU(), nn.Linear(64, 1))
> opt = torch.optim.Adam(net.parameters(), lr=3e-3)
> for _ in range(2000):
>     x1 = torch.where(torch.rand(256, 1) < 0.5, -1.0, 1.0)
>     z, t = torch.randn_like(x1), torch.rand(256, 1)
>     xt = (1.0 - t) * z + t * x1
>     loss = ((net(torch.cat([xt, t], dim=1)) - (x1 - z)) ** 2).mean()
>     opt.zero_grad(); loss.backward(); opt.step()
> with torch.no_grad():
>     x, steps = torch.randn(500, 1), 40
>     dt = 1.0 / steps
>     for i in range(steps):
>         t_cur = torch.full_like(x, i * dt)
>         x = x + dt * net(torch.cat([x, t_cur], dim=1))
> samples = x.squeeze().numpy()
> left, mid, right = (samples < -0.5).sum(), ((samples >= -0.5) & (samples <= 0.5)).sum(), (samples > 0.5).sum()
> print(f"Mode counts -> left(<-0.5): {left}, crash([-0.5,0.5]): {mid}, right(>0.5): {right}")
> plt.hist(samples, bins=40); plt.title("1D Flow Matching Samples (Both Modes Survive!)"); plt.show()
> ```
> Expect ~240–260 samples near `-1` and `+1`, ~0 near `0` (same straight-path objective as **π0**).

---

← [[Transformers & Attention]]  |  **Next:** [[ROS 2 Jazzy Core]] — Jump straight into the live robotics middleware running on Linux.
