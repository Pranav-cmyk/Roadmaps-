# Perceptron & Gradient Descent — Solutions
*Back to note: [[Perceptron & Gradient Descent]] · Rule: spend 30 min first, then close this file and rewrite from memory.*

## Solution — Ex 1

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


## Solution — Ex 2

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

