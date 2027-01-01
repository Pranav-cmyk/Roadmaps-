# Perceptron & Gradient Descent

*1-Week Module · Module A (AI & PyTorch) · Goal: Write a manual gradient-descent loop in Python and raw PyTorch tensors*

## 1. Introduction

Every **RL** (reinforcement learning) policy and **VLA** (vision-language-action model) trains the same core loop: **compute loss → step down $-\nabla L$** (the downhill slope). Learning rate `lr` too tiny → crawls · `lr` too huge → overshoots & diverges · **Momentum / Adam** smooths noisy mini-batches. Mastering this loop directly powers every trained policy in the **Sim → Humanoid** progression.

> **Build Your Own LLM / VLA (Stage 1 of 6):** This exact optimization loop trains every weight in your Tiny GPT (`[[Transformers & Attention]]`) and Mini-VLA (`[[Gemini Robotics SDK & Frontier VLAs]]`).
>
> Preserves completed `Perceptron.md` (green) and active `Gradient Descent.md` (red).

**Read / clone:** [3Blue1Brown — Essence of Deep Learning](https://www.youtube.com/watch?v=aircAruvnKk&list=PLZHQObOWTQDNU6R1_67000Dx_ZCJB-3pi) · [Welch Labs — Neural Networks Demystified](https://www.youtube.com/watch?v=bxe2T-V8XRs) · [Learn PyTorch — Module 01: Workflow Fundamentals](https://www.learnpytorch.io/01_pytorch_workflow/)

## 2. Quickstart — Jump Straight to What We're Building

Watch gradient descent hit the minimum of $(x - 3)^2 + 5$ in 5 lines of plain Python:

```python
x, lr = 0.0, 0.2
for step in range(8):
    x -= lr * 2.0 * (x - 3.0)
print(f"x={x:.4f}  loss={(x - 3.0)**2 + 5.0:.4f}")
```

**Expected output:** `x=2.9496  loss=5.0025`

## 3. Daily Milestones (1-Week Module)

### Day 1 (~35 min) — NN & GD Visuals

- [ ] Watch [3B1B — DL Ch. 1: Neural Networks (19m)](https://www.youtube.com/watch?v=aircAruvnKk) + [3B1B — DL Ch. 2: Gradient Descent (21m)](https://www.youtube.com/watch?v=IHZwWFHWa-w).
- [ ] **Book (*Illustrated Guide to AI*):** Read **Ch. 1 — The Perceptron** *(p. 13; Build Your Own p. 40, Code p. 42, Ex p. 52)* and **Ch. 2 — Gradient Descent** *(p. 67; Code p. 84, Ex p. 99)* · *ISLP link:* Ch. 2 (bias-variance) & Ch. 6 (Ridge = `weight_decay`) in [[Statistics & ML Math (ISLP)]].
- [ ] Optional visual duo: [Welch Labs — Part 1: Data & Architecture](https://www.youtube.com/watch?v=bxe2T-V8XRs) & [Part 3: Gradient Descent](https://www.youtube.com/watch?v=5u0jaA3qAGk) (skim [Sebastian Lague — NN Doodles](https://www.youtube.com/watch?v=hfMk-kjRv4c)).
- [ ] Focus on linear decision boundaries, `-∇L` (downhill slope), and `lr` (learning rate) stability.
- [ ] Run **Ex 1** and explain why `lr = 1.05` bounces out of control.

> **Why it matters:** Watching a single 1D parabola diverge builds instant intuition for picking learning rates on real robot training runs.

**Try it:**

- [x] Understand Perceptron weights, biases & linear boundaries

- [ ] **Ex 1 (Pure Python GD):** Minimize $f(x) = (x - 3)^2 + 5$ with plain Python GD (gradient descent) using `lr = 0.01`, `0.5`, and `1.05`. Explain *visually* what happens at `lr = 1.05`!

> [!check]- Solution — Ex 1
> ```python
> f = lambda x: (x - 3.0) ** 2 + 5.0
> df = lambda x: 2.0 * (x - 3.0)  # exact slope df/dx
> for lr in [0.01, 0.5, 1.05]:
>     x, hist = 0.0, [0.0]
>     for _ in range(10):
>         x -= lr * df(x)  # step downhill opposite the slope
>         hist.append(round(x, 4))
>     print(f"lr={lr:<4}  first 6={hist[:6]}  step10={hist[-1]}  f={f(x):.3f}")
> ```
> Output: `lr=0.01` crawls (`step10=0.5488`) · `lr=0.5` hits `x=3.0` in 1 step · `lr=1.05` diverges (`step10=-4.7812`). Each step scales error $(x-3)$ by $(1 - 2\cdot\text{lr}) = -1.1$: flips across the parabola and grows 10% per bounce.

### Day 2 (~45 min) — Manual PyTorch Loop

- [ ] Watch the first 30m of [PyTorch 101](https://www.youtube.com/watch?v=LyJtbe__2i0) *(or Ch. 0–1, `<= 45m` slice, of [Bourke 26h](https://www.youtube.com/watch?v=V_xro1bcAuA))* + read [Module 01](https://www.learnpytorch.io/01_pytorch_workflow/) ([learnpytorch.io](https://www.learnpytorch.io/)).
- [ ] Practice `requires_grad=True` (track slopes), `zero_()` (clear old slopes), and `torch.no_grad()` (pause tracking during updates).
- [ ] Finish **Ex 2** and recover `w ≈ 2.5, b ≈ -1.0`.

> **Why it matters:** Writing the loop with raw tensors once makes bugs like forgetting `zero_grad()` immediately obvious later.

**Try it:**

- [ ] **Ex 2 (Noisy Linear Fit):** Fit $y = 2.5x - 1$ to noisy points using a manual PyTorch training loop (`forward → loss → zero_grad → backward → step`). Do **not** use `torch.nn.Linear` on your first try — use raw `w` and `b` tensors with `requires_grad=True`.

> [!check]- Solution — Ex 2
> ```python
> import torch
> torch.manual_seed(0)
> X = torch.linspace(-2, 2, 100)
> y = 2.5 * X - 1.0 + 0.2 * torch.randn_like(X)
> w, b, lr = torch.zeros((), requires_grad=True), torch.zeros((), requires_grad=True), 0.1  # raw slope & intercept
> for step in range(100):
>     loss = ((w * X + b - y) ** 2).mean()  # MSE loss
>     if w.grad is not None:
>         w.grad.zero_(); b.grad.zero_()  # clear previous gradients
>     loss.backward()
>     with torch.no_grad():  # don't track weight update itself
>         w -= lr * w.grad; b -= lr * b.grad
>     if step % 25 == 0 or step == 99:
>         print(f"step={step:3d}  loss={loss.item():.4f}  w={w.item():.3f}  b={b.item():.3f}")
> ```
> Converges to `w ≈ 2.50`, `b ≈ -1.00`, `loss ≈ 0.04` (`0.2²`). Skip `zero_grad()` and gradients accumulate.

## 4. Key Terms Used

| Term / Symbol | Plain-English meaning |
|---|---|
| `Perceptron` | Single linear neuron: weighted sum plus bias that draws a straight cut |
| `RL` / `VLA` | Reinforcement Learning policy / Vision-Language-Action robot model |
| `Loss` (`L`) | Single score measuring how wrong the model's current prediction is |
| `-∇L` | Negative gradient: direction that lowers loss `L` the fastest |
| `GD` | Gradient Descent: repeatedly nudging parameters downhill along `-∇L` |
| `lr` | Learning rate: step size multiplied by the slope on each update |
| `Momentum` / `Adam` | Optimizers that smooth noisy slopes and adapt step sizes |
| `w` / `b` | Weight (slope/multiplier) and bias (offset) learned during training |
| `Tensor` | PyTorch number array (scalar, vector, or grid) that can track slopes |
| `requires_grad=True` | Flag telling PyTorch to record operations so it can compute gradients |
| `zero_grad()` / `zero_()` | Clears old gradients before a new backward pass (otherwise they add up) |
| `torch.no_grad()` | Turns off gradient tracking while updating weights or evaluating |

## 5. Next Module

← [[Onshape CAD & Robot Frames]]  |  **Next:** [[Backprop & Neural Nets (micrograd)]] — Peek inside automatic differentiation by building backprop from scratch.
