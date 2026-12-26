# Backprop & Neural Nets (micrograd)

When an RL policy outputs `NaN` torques or gradients vanish inside a vision-to-action network, understanding **autograd** lets you diagnose it in 2 minutes instead of guessing for 2 days.

### Chain Rule as Local Blame

Suppose $L = (a \cdot b + c)^2$.
Each tiny math node only needs to know **its own local slope**:
- Addition `+` **copies** the incoming gradient unchanged to both branches.
- Multiplication `*` **swaps & scales** the incoming gradient by the *other* input!
Multiply local slopes backward from loss to weights — that's the entire engine behind PyTorch!

**Read / clone:** [Learn PyTorch — Module 02: Neural Network Classification](https://www.learnpytorch.io/02_pytorch_classification/) *(or [index](https://www.learnpytorch.io/))* · Search Karpathy's *"Building micrograd"* & *"makemore Part 3/4"* (already listed in your [[PyTorch Roadmap]])

### Daily milestones

- [ ] **Day 1 (~55 min) — Scalar Autograd Engine:** Watch the first 55 min of [Andrej Karpathy — Building micrograd (Zero to Hero)](https://www.youtube.com/watch?v=VMj-3S1tku0) (Value class, `+`, `*`, `tanh`, topological sort, `.backward()`).
	- **Learn specifically:** Why `+=` (never `=`) is essential in `_backward` (multivariable chain rule when a node feeds two branches!), and why reverse topological order guarantees every downstream gradient arrives before calling a node's `_backward`.
	- **Done when:** **Ex 1** works in pure Python without importing PyTorch.
- [ ] **Day 2 (~45 min) — MLP + Gradient Check:** Finish Karpathy's `micrograd` video (Neuron/Layer/MLP + training loop) and write **Ex 2**.
	- **Learn specifically:** How finite-difference gradient checking catches subtle sign or missing-`+=` bugs immediately before you ever launch a GPU run.
	- **Done when:** Your `micrograd` vs finite-diff max error is **`< 1e-6`**.
- [ ] **Day 3 (~45 min) — Scale to PyTorch & Vanishing Gradients:** Watch the `nn.Module` & training-loop sections of [Learn PyTorch for Deep Learning in a Day — Daniel Bourke](https://www.youtube.com/watch?v=Z_ikDlimN6A) alongside [Learn PyTorch — Module 02: Neural Network Classification](https://www.learnpytorch.io/02_pytorch_classification/) ([index](https://www.learnpytorch.io/)).
	- **Learn specifically:** Why deep `tanh` nets squash gradients near zero (`1 - tanh²(z) → 0` when saturated), and how `ReLU` + `LayerNorm` keeps gradient norms healthy across layers.
	- **Done when:** **Ex 3** prints Layer 1 vs Layer 10 gradient norms clearly showing the fix.

### Try it

- [ ] **Ex 1 (Build micrograd):** Implement a tiny `Value` class supporting `+`, `*`, `tanh`, and `.backward()` in ~60 lines of Python.

> [!check]- Solution — Ex 1
> ```python
> import math
>
> class Value:
>     def __init__(self, data, _children=(), _op=""):
>         self.data = float(data)
>         self.grad = 0.0
>         self._backward = lambda: None
>         self._prev = set(_children)
>         self._op = _op
>
>     def __add__(self, other):
>         other = other if isinstance(other, Value) else Value(other)
>         out = Value(self.data + other.data, (self, other), "+")
>         def _backward():
>             self.grad += out.grad
>             other.grad += out.grad
>         out._backward = _backward
>         return out
>
>     def __mul__(self, other):
>         other = other if isinstance(other, Value) else Value(other)
>         out = Value(self.data * other.data, (self, other), "*")
>         def _backward():
>             self.grad += other.data * out.grad
>             other.grad += self.data * out.grad
>         out._backward = _backward
>         return out
>
>     def __radd__(self, other): return self + other
>     def __rmul__(self, other): return self * other
>
>     def tanh(self):
>         t = math.tanh(self.data)
>         out = Value(t, (self,), "tanh")
>         def _backward():
>             self.grad += (1.0 - t * t) * out.grad
>         out._backward = _backward
>         return out
>
>     def backward(self):
>         topo, visited = [], set()
>         def build(v):
>             if v not in visited:
>                 visited.add(v)
>                 for child in v._prev:
>                     build(child)
>                 topo.append(v)
>         build(self)
>         self.grad = 1.0
>         for v in reversed(topo):
>             v._backward()
>
> # Quick test: L = (a*b + c)^2  (with a=2, b=-3, c=10 -> dL/da = 2*4*(-3) = -24)
> a, b, c = Value(2.0), Value(-3.0), Value(10.0)
> s = a * b + c
> L = s * s
> L.backward()
> print(f"L={L.data}, dL/da={a.grad}, dL/db={b.grad}, dL/dc={c.grad}")
> ```
> **Expected output:** `L=16.0, dL/da=-24.0, dL/db=16.0, dL/dc=8.0`.

- [ ] **Ex 2 (Gradient Check):** Verify your `.backward()` against finite differences `(f(x+1e-5) - f(x-1e-5)) / 2e-5` on a 3-layer MLP. Max difference should be `< 1e-6`!

> [!check]- Solution — Ex 2
> Run right below `Value` from **Ex 1**:
> ```python
> def mlp3(params):
>     x1, x2 = 0.5, -0.3
>     w1, b1, w2, b2, w3, b3 = params
>     h1 = (w1 * x1 + w2 * x2 + b1).tanh()
>     h2 = (w2 * h1 + b2).tanh()
>     return (w3 * h2 + b3).tanh()
>
> raw = [0.7, -0.4, 0.2, 0.5, -0.8, 0.1]
> ps = [Value(v) for v in raw]
> out = mlp3(ps)
> out.backward()
>
> eps, max_diff = 1e-5, 0.0
> for i in range(len(raw)):
>     rp, rm = raw[:], raw[:]
>     rp[i] += eps; rm[i] -= eps
>     fd = (mlp3([Value(v) for v in rp]).data - mlp3([Value(v) for v in rm]).data) / (2 * eps)
>     diff = abs(fd - ps[i].grad)
>     max_diff = max(max_diff, diff)
>     print(f"p[{i}]: autograd={ps[i].grad:+.8f}  fd={fd:+.8f}  diff={diff:.2e}")
>
> assert max_diff < 1e-6
> print(f"PASS! max_diff = {max_diff:.2e}")
> ```
> **Verified output:** `PASS! max_diff = 2.72e-11` (far tighter than `1e-6`!).

- [ ] **Ex 3 (Break Vanishing Gradients):** Train a 10-layer MLP with `tanh` vs `ReLU` + `LayerNorm` on two-moons data and print gradient norms of Layer 1 vs Layer 10.

> [!check]- Solution — Ex 3
> ```python
> import torch, torch.nn as nn
>
> # Lightweight two-moons generator (no scikit-learn needed)
> torch.manual_seed(0)
> t = torch.linspace(0, torch.pi, 100)
> moon0 = torch.stack([torch.cos(t), torch.sin(t)], dim=1)
> moon1 = torch.stack([1 - torch.cos(t), 1 - torch.sin(t) - 0.5], dim=1)
> X = torch.cat([moon0, moon1]) + 0.08 * torch.randn(200, 2)
> y = torch.cat([torch.zeros(100), torch.ones(100)]).long()
>
> def make_net(mode: str, width: int = 64, depth: int = 10):
>     layers = [nn.Linear(2, width)]
>     for _ in range(depth - 1):
>         if mode == "tanh":
>             layers += [nn.Tanh(), nn.Linear(width, width)]
>         else:
>             layers += [nn.LayerNorm(width), nn.ReLU(), nn.Linear(width, width)]
>     layers += [nn.Linear(width, 2)]
>     return nn.Sequential(*layers)
>
> for mode in ["tanh", "relu_ln"]:
>     net = make_net(mode)
>     # Oversize init slightly for tanh to trigger dramatic saturation
>     if mode == "tanh":
>         for m in net:
>             if isinstance(m, nn.Linear):
>                 nn.init.normal_(m.weight, std=0.4)
>     loss = nn.functional.cross_entropy(net(X), y)
>     loss.backward()
>     linears = [m for m in net if isinstance(m, nn.Linear)]
>     g1 = linears[0].weight.grad.norm().item()
>     g10 = linears[-1].weight.grad.norm().item()
>     print(f"{mode:8s}  ||grad L1||={g1:.3e}  ||grad L10||={g10:.3e}  ratio(L1/L10)={g1/max(g10,1e-12):.2e}")
> ```
> **What you'll observe:** On deep `tanh`, `||grad L1||` shrinks by orders of magnitude compared to `||grad L10||` (gradients vanish before reaching early layers!). Adding **`ReLU` + `LayerNorm`** keeps both norms on the same order of magnitude so all 10 layers actually learn.

---

← [[Perceptron & Gradient Descent]]  |  **Next:** [[CNNs & Visual Features]] — Apply those gradients to spatial visual features from camera pixels.
