# Perceptron & Gradient Descent

Every RL policy and VLA trains the same way: **compute loss → step down $-\nabla L$**.
- `lr` too tiny → crawls · `lr` too huge → overshoots & diverges · **Momentum / Adam** smooths noisy mini-batches.

> Preserves completed `Perceptron.md` (green) and active `Gradient Descent.md` (red).

**Read / clone:** [3Blue1Brown — Essence of Deep Learning](https://www.youtube.com/watch?v=aircAruvnKk&list=PLZHQObOWTQDNU6R1_67000Dx_ZCJB-3pi) · [Learn PyTorch — Module 01: Workflow Fundamentals](https://www.learnpytorch.io/01_pytorch_workflow/)

### Daily milestones

- [ ] **Day 1 (~35 min) — NN & GD Visuals:** [3B1B — Neural Networks (19m)](https://www.youtube.com/watch?v=aircAruvnKk) + GD episode in [3B1B Playlist](https://www.youtube.com/watch?v=aircAruvnKk&list=PLZHQObOWTQDNU6R1_67000Dx_ZCJB-3pi) (skim [Sebastian Lague — NN Doodles](https://www.youtube.com/watch?v=hfMk-kjRv4c)). *Focus:* linear boundaries, `-∇L`, `lr` stability. *Done:* **Ex 1** runs + explain `lr = 1.05`.
- [ ] **Day 2 (~45 min) — Manual PyTorch Loop:** First 30m of [PyTorch 101](https://www.youtube.com/watch?v=LyJtbe__2i0) (or Ch. 0–1 of [Bourke 26h](https://www.youtube.com/watch?v=V_xro1bcAuA)) + [Module 01](https://www.learnpytorch.io/01_pytorch_workflow/) ([learnpytorch.io](https://www.learnpytorch.io/)). *Focus:* `requires_grad=True`, `zero_()`, `torch.no_grad()`. *Done:* **Ex 2** recovers `w ≈ 2.5, b ≈ -1.0`.

### Try it

- [x] Understand Perceptron weights, biases & linear boundaries
- [ ] **Ex 1 (Pure Python GD):** Minimize $f(x) = (x - 3)^2 + 5$ with plain Python GD using `lr = 0.01`, `0.5`, and `1.05`. Explain *visually* what happens at `lr = 1.05`!

> [!check]- Solution — Ex 1
> ```python
> f = lambda x: (x - 3.0) ** 2 + 5.0
> df = lambda x: 2.0 * (x - 3.0)
> for lr in [0.01, 0.5, 1.05]:
>     x, hist = 0.0, [0.0]
>     for _ in range(10):
>         x -= lr * df(x)
>         hist.append(round(x, 4))
>     print(f"lr={lr:<4}  first 6={hist[:6]}  step10={hist[-1]}  f={f(x):.3f}")
> ```
> Output: `lr=0.01` crawls (`step10=0.5488`) · `lr=0.5` hits `x=3.0` in 1 step · `lr=1.05` diverges (`step10=-4.7812`). Each step scales error $(x-3)$ by $(1 - 2\cdot\text{lr}) = -1.1$: flips across the parabola and grows 10% per bounce.

- [ ] **Ex 2 (Noisy Linear Fit):** Fit $y = 2.5x - 1$ to noisy points using a manual PyTorch training loop (`forward → loss → zero_grad → backward → step`). Do **not** use `torch.nn.Linear` on your first try — use raw `w` and `b` tensors with `requires_grad=True`.

> [!check]- Solution — Ex 2
> ```python
> import torch
> torch.manual_seed(0)
> X = torch.linspace(-2, 2, 100)
> y = 2.5 * X - 1.0 + 0.2 * torch.randn_like(X)
> w, b, lr = torch.zeros((), requires_grad=True), torch.zeros((), requires_grad=True), 0.1
> for step in range(100):
>     loss = ((w * X + b - y) ** 2).mean()
>     if w.grad is not None:
>         w.grad.zero_(); b.grad.zero_()
>     loss.backward()
>     with torch.no_grad():
>         w -= lr * w.grad; b -= lr * b.grad
>     if step % 25 == 0 or step == 99:
>         print(f"step={step:3d}  loss={loss.item():.4f}  w={w.item():.3f}  b={b.item():.3f}")
> ```
> Converges to `w ≈ 2.50`, `b ≈ -1.00`, `loss ≈ 0.04` (`0.2²`). Skip `zero_grad()` and gradients accumulate.

---

← [[Onshape CAD & Robot Frames]]  |  **Next:** [[Backprop & Neural Nets (micrograd)]] — Peek inside automatic differentiation by building backprop from scratch.
