# Diffusion & Flow Matching (For Robot Policies!)

A robot picking up a fork can grab the left side *or* the right side — **both** are correct! Standard MSE regression averages them and slams into the middle! **Diffusion Policy** and **π0 (Flow Matching)** model *multimodal action distributions* cleanly.

### Why Averaging Fails Robots

Suppose a robot must dodge a pole either **left (`-1`)** or **right (`+1`)**.
- **MSE loss** tries to please both modes → outputs **`0`** → **crashes straight into the pole!**
- **Diffusion / Flow Matching** starts from random noise and iteratively *denoises* a sample onto **either `-1` OR `+1`** — clean, crisp, collision-free actions!

**Read / clone:** [Diffusion Policy (Columbia — Paper & Code)](https://diffusion-policy.cs.columbia.edu/) · [π0: Flow Matching VLA Paper (arXiv:2410.24164)](https://arxiv.org/abs/2410.24164) · [Diffusion Policy Paper (arXiv:2303.04137)](https://arxiv.org/abs/2303.04137)

### Daily milestones

- [ ] **Day 1 (~35 min) — Score Fields & Denoising Intuition:** Watch [The Physics Behind Diffusion Models](https://www.youtube.com/watch?v=R0uMcXsfo2o) and [Diffusion Models: DDPM Animated](https://www.youtube.com/watch?v=EhndHhIvWWw).
	- **Learn specifically:** Why standard MSE outputs the *mean* (crashing straight into the pole at `0`!), and how predicting a denoising vector field steers random noise cleanly onto distinct data modes (`-1` OR `+1`).
	- **Done when:** **Ex 1** trains and proves an MSE MLP stubbornly outputs `~0.0`.
- [ ] **Day 2 (~45 min) — DDPM & Flow Matching Math:** Watch [Diffusion Models | Paper Explanation & Math](https://www.youtube.com/watch?v=HoKDTa5jHvg) (noise prediction objective $\epsilon_\theta$) and skim [Diffusion Models From Scratch (Score-Based)](https://www.youtube.com/watch?v=B4oHJpEJBAA) (connect score matching to velocity fields in [π0: Flow Matching VLA Paper (arXiv:2410.24164)](https://arxiv.org/abs/2410.24164)).
	- **Learn specifically:** The ultra-clean linear flow-matching path $x_t = (1-t)z + t x_{\text{data}}$ with target velocity $v^* = x_{\text{data}} - z$ — far simpler and fewer inference steps than 1,000-step DDPM!
	- **Done when:** **Ex 2** generates 500 samples that split cleanly into `-1` and `+1` modes (almost zero samples near `0`!).
- [ ] **Day 3 (~30 min) — Robot Action Policies & VLAs:** Watch [Vision-Language-Action (VLA) Models Explained](https://www.youtube.com/watch?v=jnCog3oMxzM) and skim the abstract/method figures of [Diffusion Policy (Columbia — Paper & Code)](https://diffusion-policy.cs.columbia.edu/) ([Diffusion Policy Paper (arXiv:2303.04137)](https://arxiv.org/abs/2303.04137)).
	- **Learn specifically:** Why predicting an **action chunk** (e.g., next 16 timesteps) with 5–10 Flow Matching / DDIM denoising steps gives smooth 50–100 Hz robot control.
	- **Done when:** You're ready to jump into [[ROS 2 Jazzy Core]]!

### Try it

- [ ] **Ex 1 (Multimodal Failure Demo):** Create a 1D dataset where half the targets are `-1` and half are `+1` for input `x=0`. Train a tiny MSE MLP and watch it stubbornly output `0`.

> [!check]- Solution — Ex 1
> ```python
> import torch, torch.nn as nn
>
> torch.manual_seed(0)
> X = torch.zeros(512, 1)
> y = torch.where(torch.rand(512, 1) < 0.5, -1.0, 1.0)  # bimodal: {-1, +1}
>
> mlp = nn.Sequential(nn.Linear(1, 32), nn.ReLU(), nn.Linear(32, 1))
> opt = torch.optim.Adam(mlp.parameters(), lr=1e-2)
>
> for _ in range(300):
>     loss = ((mlp(X) - y) ** 2).mean()
>     opt.zero_grad(); loss.backward(); opt.step()
>
> pred = mlp(torch.zeros(1, 1)).item()
> print(f"MSE prediction = {pred:+.4f}  (loss = {loss.item():.4f} — slammed into the pole!)")
> ```
> **Expected output:** `pred ≈ 0.00` and `loss ≈ 1.00`. Because the unique minimizer of $\mathbb{E}[(\hat{y} - Y)^2]$ is the conditional mean $\mathbb{E}[Y] = 0.5(-1) + 0.5(+1) = \mathbf{0}$, no amount of network capacity can save MSE!

- [ ] **Ex 2 (1D Toy DDPM / Flow Matching):** Train a tiny 3-layer network to reverse Gaussian noise (or learn a velocity field $v_\theta(x_t, t)$ from noise to data) on the exact same `{-1, +1}` dataset (or 2D spiral). Plot 500 generated samples — verify both modes survive!

> [!check]- Solution — Ex 2 (Clean 1D Flow Matching in 25 Lines!)
> ```python
> import torch, torch.nn as nn
> import matplotlib.pyplot as plt
>
> torch.manual_seed(0)
> net = nn.Sequential(
>     nn.Linear(2, 64), nn.SiLU(),
>     nn.Linear(64, 64), nn.SiLU(),
>     nn.Linear(64, 1),
> )  # input: [x_t, t] -> predicts velocity v(x_t, t)
> opt = torch.optim.Adam(net.parameters(), lr=3e-3)
>
> for step in range(2000):
>     x1 = torch.where(torch.rand(256, 1) < 0.5, -1.0, 1.0)  # data in {-1, +1}
>     z = torch.randn_like(x1)                               # noise N(0, 1)
>     t = torch.rand(256, 1)                                 # time in [0, 1]
>     xt = (1.0 - t) * z + t * x1                            # straight flow path
>     v_target = x1 - z                                      # constant target velocity
>     loss = ((net(torch.cat([xt, t], dim=1)) - v_target) ** 2).mean()
>     opt.zero_grad(); loss.backward(); opt.step()
>
> # Euler-integrate ODE from t=0 (noise) -> t=1 (data) in 40 steps
> with torch.no_grad():
>     x = torch.randn(500, 1)
>     steps = 40
>     dt = 1.0 / steps
>     for i in range(steps):
>         t_cur = torch.full_like(x, i * dt)
>         x = x + dt * net(torch.cat([x, t_cur], dim=1))
>
> samples = x.squeeze().numpy()
> left  = (samples < -0.5).sum()
> mid   = ((samples >= -0.5) & (samples <= 0.5)).sum()
> right = (samples > 0.5).sum()
> print(f"Mode counts -> left(<-0.5): {left}, crash([-0.5,0.5]): {mid}, right(>0.5): {right}")
> plt.hist(samples, bins=40); plt.title("1D Flow Matching Samples (Both Modes Survive!)"); plt.show()
> ```
> **Expected result:** Roughly **~240–260 samples near `-1`**, **~240–260 samples near `+1`**, and almost **0 samples stuck at `0`**! That exact same straight-path flow-matching objective powers **π0** for real bimanual robot manipulation.

---

← [[Transformers & Attention]]  |  **Next:** [[ROS 2 Jazzy Core]] — Jump straight into the live robotics middleware running on Linux.
