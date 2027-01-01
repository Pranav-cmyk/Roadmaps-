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

> **Solution (Solution — Ex 1):** [[Backprop & Neural Nets (micrograd) — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

### Day 2 (~55 min) — MLP & Backprop Rules (micrograd Part 2)

- [ ] Watch **Part 2 (0:55–1:50)** of [Karpathy — Building micrograd](https://www.youtube.com/watch?v=VMj-3S1tku0) (`backward` automation, `Neuron`, `Layer`, `MLP`).
- [ ] Optional math & training visuals: [3B1B — DL Ch. 4: Backpropagation Calculus](https://www.youtube.com/watch?v=tIeHLnjs5U8) + [Welch Labs — Part 6: Training](https://www.youtube.com/watch?v=9KM9Td6RVgQ).
- [ ] Practice finite-difference checks (numerical slope test) to catch sign errors or missing `+=` bugs.
- [ ] Complete **Ex 2** with max error `< 1e-6`.

> **Why it matters:** Whenever you write a custom loss or layer in robotics, a finite-difference check proves your gradients are exact.

**Try it:**

- [ ] **Ex 2 (Gradient Check):** Verify your `.backward()` against finite differences `(f(x+1e-5) - f(x-1e-5)) / 2e-5` (numerical slope check) on a 3-layer MLP (multilayer perceptron). Max difference should be `< 1e-6`!

> **Solution (Solution — Ex 2):** [[Backprop & Neural Nets (micrograd) — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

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

> **Solution (Solution — Ex 3):** [[Backprop & Neural Nets (micrograd) — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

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
