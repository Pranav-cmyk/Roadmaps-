# Backprop & Neural Nets (micrograd)

*1-Week Module · Module A (AI & PyTorch) · Goal: Build scalar autograd from scratch and diagnose vanishing gradients*

## 1. Introduction

Understanding **autograd** (automatic gradient calculation) turns sudden `NaN` (not-a-number) RL torques and vanishing gradients into a 2-minute diagnosis instead of blind guessing. In this module you will build a working `Value` autograd engine in pure Python, verify it with finite differences, and catch vanishing gradients inside a 10-layer PyTorch MLP — giving you the debugging intuition behind every **Sim → Humanoid** RL and VLA policy you train.

> **Build Your Own LLM / VLA (Stage 2 of 6):** Reverse-mode autograd is the exact engine that computes every weight update inside your Tiny GPT (`[[Transformers & Attention]]`) and Mini-VLA (`[[Gemini Robotics SDK & Frontier VLAs]]`).

### Chain Rule as Local Blame

For $L = (a \cdot b + c)^2$, each math node only knows its own local slope:

- `+` **copies** the upstream gradient (incoming slope) to both inputs.
- `*` **swaps & scales** the upstream gradient by the *other* input.

Multiply those local slopes backward from the loss to the weights.

**Read / clone:** [Learn PyTorch — Module 02: Neural Network Classification](https://www.learnpytorch.io/02_pytorch_classification/) *(or [index](https://www.learnpytorch.io/))* · Karpathy's *"Building micrograd"* & *"makemore Part 3/4"* ([[PyTorch Roadmap]]) · [Welch Labs — The F=ma of AI](https://www.youtube.com/watch?v=VkHfRKewkWw)

## 2. Quickstart — Jump Straight to What We're Building

See PyTorch's autograd compute exact local-blame slopes in 4 lines before we build `Value` from scratch:

```python
import torch
a, b, c = [torch.tensor(v, requires_grad=True) for v in (2.0, -3.0, 10.0)]
L = (a * b + c) ** 2
L.backward()
print(f"L={L.item()}, dL/da={a.grad.item()}, dL/db={b.grad.item()}, dL/dc={c.grad.item()}")
```

**Expected output:** `L=16.0, dL/da=-24.0, dL/db=16.0, dL/dc=8.0`

## 3. Daily Milestones (1-Week Module)

### Day 1 (~55 min) — Scalar Autograd (micrograd Part 1)

- [ ] Watch **Part 1 (0:00–0:55)** of [Karpathy — Building micrograd](https://www.youtube.com/watch?v=VMj-3S1tku0) (`Value`, `+`, `*`, `tanh`, topo sort, `.backward()`).
- [ ] **Book (*Illustrated Guide to AI*):** Read **Ch. 3 — Backpropagation** (*"The F=ma of artificial intelligence"*, p. 107; Code p. 131, Ex p. 137).
- [ ] Optional intuition warm-up: [Welch Labs — The F=ma of AI (Backprop)](https://www.youtube.com/watch?v=VkHfRKewkWw) or [Part 4: Backpropagation](https://www.youtube.com/watch?v=GlcnxUlrtek).
- [ ] Notice why `+=` is required for branching graphs and why backward runs in reverse topological order.
- [ ] Run **Ex 1** in pure Python.

> **Why it matters:** Once you write 60 lines of scalar autograd yourself, PyTorch's `.backward()` stops feeling like a black box.

**Try it:**

- [ ] **Ex 1 (Build micrograd):** Implement a tiny `Value` class supporting `+`, `*`, `tanh`, and `.backward()` (reverse-mode gradient pass) in ~60 lines of Python.

> [!check]- Solution — Ex 1
> ```python
> import math
> class Value:
>     def __init__(self, data, _children=(), _op=""):
>         self.data, self.grad = float(data), 0.0  # value and dL/d(self)
>         self._backward, self._prev, self._op = lambda: None, set(_children), _op
>     def __add__(self, other):
>         other = other if isinstance(other, Value) else Value(other)
>         out = Value(self.data + other.data, (self, other), "+")
>         def _backward():
>             self.grad += out.grad  # += avoids overwriting reused nodes
>             other.grad += out.grad
>         out._backward = _backward
>         return out
>     def __mul__(self, other):
>         other = other if isinstance(other, Value) else Value(other)
>         out = Value(self.data * other.data, (self, other), "*")
>         def _backward():
>             self.grad += other.data * out.grad
>             other.grad += self.data * out.grad
>         out._backward = _backward
>         return out
>     def __radd__(self, other): return self + other
>     def __rmul__(self, other): return self * other
>     def tanh(self):
>         t = math.tanh(self.data)
>         out = Value(t, (self,), "tanh")
>         def _backward():
>             self.grad += (1.0 - t * t) * out.grad  # local slope of tanh
>         out._backward = _backward
>         return out
>     def backward(self):
>         topo, visited = [], set()  # topological build order
>         def build(v):
>             if v not in visited:
>                 visited.add(v)
>                 for child in v._prev:
>                     build(child)
>                 topo.append(v)
>         build(self)
>         self.grad = 1.0  # seed dL/dL = 1
>         for v in reversed(topo):
>             v._backward()
> a, b, c = Value(2.0), Value(-3.0), Value(10.0)
> L = (a * b + c) * (a * b + c)
> L.backward()
> print(f"L={L.data}, dL/da={a.grad}, dL/db={b.grad}, dL/dc={c.grad}")
> ```
> Output: `L=16.0, dL/da=-24.0, dL/db=16.0, dL/dc=8.0`.

### Day 2 (~55 min) — MLP & Backprop Rules (micrograd Part 2)

- [ ] Watch **Part 2 (0:55–1:50)** of [Karpathy — Building micrograd](https://www.youtube.com/watch?v=VMj-3S1tku0) (`backward` automation, `Neuron`, `Layer`, `MLP`).
- [ ] Optional math & training visuals: [3B1B — DL Ch. 4: Backpropagation Calculus](https://www.youtube.com/watch?v=tIeHLnjs5U8) + [Welch Labs — Part 6: Training](https://www.youtube.com/watch?v=9KM9Td6RVgQ).
- [ ] Practice finite-difference checks (numerical slope test) to catch sign errors or missing `+=` bugs.
- [ ] Complete **Ex 2** with max error `< 1e-6`.

> **Why it matters:** Whenever you write a custom loss or layer in robotics, a finite-difference check proves your gradients are exact.

**Try it:**

- [ ] **Ex 2 (Gradient Check):** Verify your `.backward()` against finite differences `(f(x+1e-5) - f(x-1e-5)) / 2e-5` (numerical slope check) on a 3-layer MLP (multilayer perceptron). Max difference should be `< 1e-6`!

> [!check]- Solution — Ex 2
> Run below `Value` from **Ex 1**:
> ```python
> def mlp3(params):
>     x1, x2 = 0.5, -0.3
>     w1, b1, w2, b2, w3, b3 = params
>     h1 = (w1 * x1 + w2 * x2 + b1).tanh()
>     h2 = (w2 * h1 + b2).tanh()
>     return (w3 * h2 + b3).tanh()
> raw = [0.7, -0.4, 0.2, 0.5, -0.8, 0.1]
> ps = [Value(v) for v in raw]
> mlp3(ps).backward()
> eps, max_diff = 1e-5, 0.0  # small nudge for numerical slope
> for i in range(len(raw)):
>     rp, rm = raw[:], raw[:]
>     rp[i] += eps; rm[i] -= eps
>     fd = (mlp3([Value(v) for v in rp]).data - mlp3([Value(v) for v in rm]).data) / (2 * eps)
>     diff = abs(fd - ps[i].grad)
>     max_diff = max(max_diff, diff)
>     print(f"p[{i}]: autograd={ps[i].grad:+.8f}  fd={fd:+.8f}  diff={diff:.2e}")
> assert max_diff < 1e-6
> print(f"PASS! max_diff = {max_diff:.2e}")
> ```
> Verified: `PASS! max_diff = 2.72e-11`.

### Day 3 (~45 min) — Finish micrograd Training Loop (Part 3)

- [ ] Watch **Part 3 (1:50–end, ~35m)** of [Karpathy — Building micrograd](https://www.youtube.com/watch?v=VMj-3S1tku0) (loss, training loop, zeroing grads).
- [ ] Double-check why forgetting `p.grad = 0.0` causes gradients to accumulate across steps.

> **Why it matters:** Completing the full manual training loop locks in the exact cycle PyTorch automates with `zero_grad()` and `step()`.

### Day 4 (~45 min) — PyTorch & Vanishing Gradients

- [ ] Watch the `nn.Module` & training loop sections (`<= 45m` slice) of [Learn PyTorch in a Day](https://www.youtube.com/watch?v=Z_ikDlimN6A) + skim [Module 02](https://www.learnpytorch.io/02_pytorch_classification/) ([index](https://www.learnpytorch.io/)).
- [ ] **Book (*Illustrated Guide to AI*):** Read **Ch. 4 — Deep Learning** (*"The geometry of depth"*, p. 147; Code p. 172, Ex p. 177).
- [ ] Compare `tanh` saturation (`1 - tanh²(z) → 0`, where slopes die) against `ReLU` + `LayerNorm`.
- [ ] Run **Ex 3** and print Layer 1 vs Layer 10 gradient norms.

> **Why it matters:** If early layers receive near-zero gradients, your policy network stops learning its visual or state features.

**Try it:**

- [ ] **Ex 3 (Break Vanishing Gradients):** Train a 10-layer MLP with `tanh` vs `ReLU` + `LayerNorm` on two-moons data and print gradient norms (`||grad||`, overall slope magnitude) of Layer 1 vs Layer 10.

> [!check]- Solution — Ex 3
> ```python
> import torch, torch.nn as nn
> torch.manual_seed(0)
> t = torch.linspace(0, torch.pi, 100)
> moon0 = torch.stack([torch.cos(t), torch.sin(t)], dim=1)
> moon1 = torch.stack([1 - torch.cos(t), 1 - torch.sin(t) - 0.5], dim=1)
> X = torch.cat([moon0, moon1]) + 0.08 * torch.randn(200, 2)
> y = torch.cat([torch.zeros(100), torch.ones(100)]).long()
> def make_net(mode: str, width: int = 64, depth: int = 10):
>     layers = [nn.Linear(2, width)]
>     for _ in range(depth - 1):
>         layers += [nn.Tanh(), nn.Linear(width, width)] if mode == "tanh" else [nn.LayerNorm(width), nn.ReLU(), nn.Linear(width, width)]
>     return nn.Sequential(*layers, nn.Linear(width, 2))
> for mode in ["tanh", "relu_ln"]:
>     net = make_net(mode)
>     if mode == "tanh":
>         for m in net:
>             if isinstance(m, nn.Linear):
>                 nn.init.normal_(m.weight, std=0.4)
>     nn.functional.cross_entropy(net(X), y).backward()
>     linears = [m for m in net if isinstance(m, nn.Linear)]
>     g1, g10 = linears[0].weight.grad.norm().item(), linears[-1].weight.grad.norm().item()  # L1 vs L10 grad norms
>     print(f"{mode:8s}  ||grad L1||={g1:.3e}  ||grad L10||={g10:.3e}  ratio(L1/L10)={g1/max(g10,1e-12):.2e}")
> ```
> Deep `tanh` crushes `||grad L1||` by orders of magnitude; `ReLU + LayerNorm` keeps L1 and L10 comparable.

## 4. Key Terms Used

| Term / Symbol | Plain-English meaning |
|---|---|
| `Autograd` | Automatic differentiation engine that tracks ops and computes slopes |
| `NaN` | "Not a Number" — broken float value usually caused by overflow or `/ 0` |
| `RL` | Reinforcement Learning: training robot policies from trial-and-error rewards |
| `Gradient` (`dL/da`) | How strongly loss `L` changes when input `a` increases slightly |
| `Topo sort` | Ordering graph nodes so every output runs backward before its inputs |
| `.backward()` | Runs the chain rule in reverse from the loss back to every parameter |
| `+=` (grad sum) | Adds gradients instead of overwriting when one value feeds two branches |
| `MLP` | Multilayer Perceptron: stack of linear layers plus activations |
| `Finite difference` | Numerical slope check: `(f(x+eps) - f(x-eps)) / (2*eps)` |
| `tanh` | S-shaped activation that squashes values into `(-1, 1)` |
| `ReLU` | Activation that keeps positive numbers and sets negatives to `0` |
| `LayerNorm` / `||grad||` | Layer normalization (keeps scale steady) / gradient magnitude (length) |

## 5. Next Module

← [[Perceptron & Gradient Descent]]  |  **Next:** [[CNNs & Visual Features]] — Apply those gradients to spatial visual features from camera pixels.
