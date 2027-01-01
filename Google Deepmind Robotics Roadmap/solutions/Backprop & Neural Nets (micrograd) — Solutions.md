# Backprop & Neural Nets (micrograd) — Solutions
*Back to note: [[Backprop & Neural Nets (micrograd)]] · Rule: spend 30 min first, then close this file and rewrite from memory.*

## Solution — Ex 1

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


## Solution — Ex 2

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


## Solution — Ex 3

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

