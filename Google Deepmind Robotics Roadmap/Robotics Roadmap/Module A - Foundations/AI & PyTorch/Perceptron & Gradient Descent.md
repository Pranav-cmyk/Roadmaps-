# Perceptron & Gradient Descent

Every deep RL locomotion policy and VLA robot brain is ultimately optimized by the exact same idea: **compute loss → nudge weights down the slope**.

> Preserves your completed `Perceptron.md` (green) and active `Gradient Descent.md` (red) work!

### Walking Down a Foggy Mountain

You can't see the whole valley (the loss surface), only the slope beneath your boots (the gradient $\nabla L$).
- Step size (**learning rate** `lr`) too tiny → you take forever.
- `lr` too huge → you leap clear across the valley and bounce higher than before!
- **Momentum / Adam** acts like a heavy bowling ball rolling smoothly past tiny potholes (noisy mini-batches).

**Read / clone:** [3Blue1Brown — Essence of Deep Learning](https://www.youtube.com/watch?v=aircAruvnKk&list=PLZHQObOWTQDNU6R1_67000Dx_ZCJB-3pi) · [Learn PyTorch — Module 01: Workflow Fundamentals](https://www.learnpytorch.io/01_pytorch_workflow/)

### Daily milestones

- [ ] **Day 1 (~35 min) — Neural Nets & Gradient Descent Visuals:** Watch [But what is a neural network? — 3Blue1Brown](https://www.youtube.com/watch?v=aircAruvnKk) (19 min) + the gradient-descent episode in the [3Blue1Brown — Essence of Deep Learning](https://www.youtube.com/watch?v=aircAruvnKk&list=PLZHQObOWTQDNU6R1_67000Dx_ZCJB-3pi) playlist (skim [Sebastian Lague — Neural Network Doodles](https://www.youtube.com/watch?v=hfMk-kjRv4c) for coding intuition).
	- **Learn specifically:** Why weights + biases form linear decision boundaries, how negative gradient `-∇L` points steepest downhill, and why learning rate `lr` controls convergence vs oscillation vs divergence.
	- **Done when:** **Ex 1** runs and you can visually explain why `lr = 1.05` bounces higher each step.
- [ ] **Day 2 (~45 min) — First Manual PyTorch Loop:** Watch the first 30 min of [PyTorch 101 Crash Course](https://www.youtube.com/watch?v=LyJtbe__2i0) (or Ch. 0–1 of [PyTorch for Deep Learning & Machine Learning — Full Course (Daniel Bourke / freeCodeCamp, 26h)](https://www.youtube.com/watch?v=V_xro1bcAuA)) alongside [Learn PyTorch — Module 01: Workflow Fundamentals](https://www.learnpytorch.io/01_pytorch_workflow/) ([learnpytorch.io](https://www.learnpytorch.io/)).
	- **Learn specifically:** Tensor creation, `requires_grad=True`, why `w.grad.zero_()` is mandatory every step (PyTorch *accumulates* gradients!), and wrapping manual updates in `with torch.no_grad():`.
	- **Done when:** **Ex 2** recovers `w ≈ 2.5` and `b ≈ -1.0` without using `torch.nn.Linear`.

### Try it

- [x] Understand Perceptron weights, biases & linear boundaries
- [ ] **Ex 1 (Pure Python GD):** Minimize $f(x) = (x - 3)^2 + 5$ with plain Python GD using `lr = 0.01`, `0.5`, and `1.05`. Explain *visually* what happens at `lr = 1.05`!

> [!check]- Solution — Ex 1
> ```python
> f  = lambda x: (x - 3.0) ** 2 + 5.0
> df = lambda x: 2.0 * (x - 3.0)
>
> for lr in [0.01, 0.5, 1.05]:
>     x = 0.0
>     hist = [round(x, 4)]
>     for _ in range(10):
>         x -= lr * df(x)
>         hist.append(round(x, 4))
>     print(f"lr={lr:<4}  first 6={hist[:6]}  step10={hist[-1]}  f={f(x):.3f}")
> ```
> **Verified output:**
> - `lr = 0.01`: `[0.0, 0.06, 0.1188, 0.1764, 0.2329, 0.2882]` → crawls slowly (`step10 = 0.5488`).
> - `lr = 0.50`: `[0.0, 3.0, 3.0, 3.0, ...]` → hits the **exact minimum `x = 3.0` in 1 step**!
> - `lr = 1.05`: `[0.0, 6.3, -0.63, 6.993, -1.3923, 7.8315]` → **`step10 = -4.7812` (DIVERGES!)**.
>
> **Visual explanation for `lr = 1.05`:** Each update multiplies the error $(x - 3)$ by $(1 - 2\cdot\text{lr}) = -1.1$. The negative sign **leaps clear across the parabola** to the opposite wall, and `|-1.1| > 1` climbs **10% farther up the wall** on every single bounce!

- [ ] **Ex 2 (Noisy Linear Fit):** Fit $y = 2.5x - 1$ to noisy points using a manual PyTorch training loop (`forward → loss → zero_grad → backward → step`). Do **not** use `torch.nn.Linear` on your first try — use raw `w` and `b` tensors with `requires_grad=True`.

> [!check]- Solution — Ex 2
> ```python
> import torch
>
> torch.manual_seed(0)
> X = torch.linspace(-2, 2, 100)
> y = 2.5 * X - 1.0 + 0.2 * torch.randn_like(X)
>
> w = torch.zeros((), requires_grad=True)
> b = torch.zeros((), requires_grad=True)
> lr = 0.1
>
> for step in range(100):
>     y_hat = w * X + b                 # 1. forward
>     loss = ((y_hat - y) ** 2).mean()  # 2. loss (MSE)
>     if w.grad is not None:            # 3. zero_grad (skip on step 0)
>         w.grad.zero_()
>         b.grad.zero_()
>     loss.backward()                   # 4. backward (autograd)
>     with torch.no_grad():             # 5. step (don't track update in graph!)
>         w -= lr * w.grad
>         b -= lr * b.grad
>     if step % 25 == 0 or step == 99:
>         print(f"step={step:3d}  loss={loss.item():.4f}  w={w.item():.3f}  b={b.item():.3f}")
> ```
> **Expected result:** `w` converges to **`~2.50`**, `b` to **`~-1.00`**, and `loss` drops to the noise floor **`~0.04`** (`0.2²`). Without `zero_grad()`, gradients pile up across epochs and destabilize updates!

---

← [[Onshape CAD & Robot Frames]]  |  **Next:** [[Backprop & Neural Nets (micrograd)]] — Peek inside automatic differentiation by building backprop from scratch.
