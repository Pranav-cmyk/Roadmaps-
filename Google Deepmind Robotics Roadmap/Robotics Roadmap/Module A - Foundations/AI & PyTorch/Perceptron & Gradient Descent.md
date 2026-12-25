# Perceptron & Gradient Descent

Every deep RL locomotion policy and VLA robot brain is ultimately optimized by the exact same idea: **compute loss → nudge weights down the slope**.

> Preserves your completed `Perceptron.md` (green) and active `Gradient Descent.md` (red) work!

### Walking Down a Foggy Mountain

You can't see the whole valley (the loss surface), only the slope beneath your boots (the gradient $\nabla L$).
- Step size (**learning rate** `lr`) too tiny → you take forever.
- `lr` too huge → you leap clear across the valley and bounce higher than before!
- **Momentum / Adam** acts like a heavy bowling ball rolling smoothly past tiny potholes (noisy mini-batches).

**Read / clone:** [3Blue1Brown — Essence of Deep Learning](https://www.youtube.com/watch?v=aircAruvnKk&list=PLZHQObOWTQDNU6R1_67000Dx_ZCJB-3pi) · [Learn PyTorch — Module 01: Workflow Fundamentals](https://www.learnpytorch.io/01_pytorch_workflow/)

### Watch & learn

1. **Visual Intuition:** Watch [But what is a neural network? — 3Blue1Brown](https://www.youtube.com/watch?v=aircAruvnKk) and [Sebastian Lague — Neural Network Doodles](https://www.youtube.com/watch?v=hfMk-kjRv4c) to see weights, activations, and loss landscapes.
2. **PyTorch Foundations:** Kick off [PyTorch for Deep Learning & Machine Learning — Full Course (Daniel Bourke / freeCodeCamp, 26h)](https://www.youtube.com/watch?v=V_xro1bcAuA) (or the faster [PyTorch 101 Crash Course](https://www.youtube.com/watch?v=LyJtbe__2i0)) with the companion book at [learnpytorch.io](https://www.learnpytorch.io/).

### Try it

- [x] Understand Perceptron weights, biases & linear boundaries
- [ ] **Ex 1 (Pure Python GD):** Minimize $f(x) = (x - 3)^2 + 5$ with plain Python GD using `lr = 0.01`, `0.5`, and `1.05`. Explain *visually* what happens at `lr = 1.05`!
- [ ] **Ex 2 (Noisy Linear Fit):** Fit $y = 2.5x - 1$ to noisy points using a manual PyTorch training loop (`forward → loss → zero_grad → backward → step`). Do **not** use `torch.nn.Linear` on your first try — use raw `w` and `b` tensors with `requires_grad=True`.

---

← [[Onshape CAD & Robot Frames]]  |  **Next:** [[Backprop & Neural Nets (micrograd)]] — Peek inside automatic differentiation by building backprop from scratch.
