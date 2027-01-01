# Diffusion, Flow Matching & GenAI — Solutions
*Back to note: [[Diffusion, Flow Matching & GenAI]] · Rule: spend 30 min first, then close this file and rewrite from memory.*

## Solution — Ex 1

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


## Solution — Ex 2 (Clean 1D Flow Matching in 25 Lines!)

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

