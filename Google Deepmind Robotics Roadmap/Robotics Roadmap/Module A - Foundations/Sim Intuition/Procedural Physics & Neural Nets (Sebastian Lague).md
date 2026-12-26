# Procedural Physics & Neural Nets (Sebastian Lague)

Scratch-built gravity, boids, and neural nets build intuition for numerical sims, vectors, and how networks bend space.

### Boids = Swarm Control

1. **Separation:** repel neighbors closer than $d_{\text{safe}}$ · 2. **Alignment:** match neighbor velocity · 3. **Cohesion:** steer toward group centroid.

**Read / clone:** [Sebastian Lague — I Tried Coding a Neural Network to Identify Doodles](https://www.youtube.com/watch?v=hfMk-kjRv4c) · [Sebastian Lague — Coding Adventures Playlist](https://www.youtube.com/c/SebastianLague/videos)

### Daily milestones

- [ ] **Day 1 (~35 min) — Scratch NN Visual:** [Sebastian Lague — NN Doodles](https://www.youtube.com/watch?v=hfMk-kjRv4c) (pause at gradient steps). *Focus:* weights/biases/activations & `-∂L/∂w` updates. *Done:* hand-trace **Ex 1** (2→2→1).
- [ ] **Day 2 (~40 min) — Swarms & Rigid-Body Contrast:** 1 sim video on [Sebastian Lague's Channel](https://www.youtube.com/c/SebastianLague/videos) + first 20m of [Trossen AI — MuJoCo Tutorial](https://www.youtube.com/watch?v=CfE8tC7p3vs). *Focus:* boids rules + repulsion vs articulated constraint solvers. *Done:* **Ex 2–3** run; spiral loss drops.

### Try it

- [ ] **Ex 1 (Watch & Dissect):** Watch Sebastian's Neural Network video and trace **one forward pass + one gradient update** by hand for a 2→2→1 network.

> [!check]- Solution — Ex 1 (Exact Verified Numbers, Sigmoid + MSE)
> `x=[1.0, 0.5]`, `y=1.0`, $L=\frac{1}{2}(\hat{y}-y)^2$, `lr=0.5`. Init: `w11=0.4, w12=-0.2, b1=0`, `w21=0.1, w22=0.6, b2=0`, `v1=0.5, v2=-0.5, b3=0`.
> - **Forward ($\sigma$):** $z_1=0.3000 \Rightarrow a_1=0.5744$ · $z_2=0.4000 \Rightarrow a_2=0.5987$ · $z_3=-0.0121 \Rightarrow \hat{y}=0.4970$ · $L=0.1265$.
> - **Backward:** $\delta_3=-0.1258$ · $\partial L/\partial v=[-0.0722, -0.0753]$ · $\delta_1=-0.0154, \delta_2=+0.0151$ · $\partial L/\partial w_{11}=-0.0154, w_{12}=-0.0077, w_{21}=+0.0151, w_{22}=+0.0076$.
> - **After 1 step:** `v1=0.5361, v2=-0.4624, b3=0.0629, w11=0.4077, w12=-0.1962, w21=0.0924, w22=0.5962` → $\hat{y}: 0.4970 \to 0.5245$, $L: 0.1265 \to 0.1130$.

- [ ] **Ex 2 (Mini Swarm / Gravity):** Code a 2D 50-agent Boids simulation (or 3-body gravity simulation) in Unity or Python/Pygame. Add an obstacle circle and observe how local repulsion breaks deadlocks.

> [!check]- Solution — Ex 2 (50-Agent 2D Boids + Obstacle Avoidance)
> ```python
> import numpy as np, matplotlib.pyplot as plt
> rng, N, dt = np.random.default_rng(1), 50, 0.05
> pos, vel = rng.uniform(-5, 5, (N, 2)), rng.normal(0, 1, (N, 2))
> obs_c, obs_r = np.array([0.0, 0.0]), 1.6
> def step_boids(pos, vel):
>     new_vel = vel.copy()
>     for i in range(N):
>         d = pos - pos[i]
>         dist = np.linalg.norm(d, axis=1)
>         nbrs, close = (dist > 0) & (dist < 2.5), (dist > 0) & (dist < 1.0)
>         acc = np.zeros(2)
>         if close.any():
>             acc -= np.sum(d[close] / (dist[close, None] ** 2 + 1e-4), axis=0) * 1.5
>         if nbrs.any():
>             acc += (vel[nbrs].mean(axis=0) - vel[i]) * 0.8 + (pos[nbrs].mean(axis=0) - pos[i]) * 0.4
>         to_obs = pos[i] - obs_c
>         d_obs = np.linalg.norm(to_obs)
>         if d_obs < obs_r + 1.2:
>             n = to_obs / (d_obs + 1e-6)
>             acc += (n * 4.0 + np.array([-n[1], n[0]]) * 0.8) / max(d_obs - obs_r + 0.1, 0.1)
>         new_vel[i] += acc * dt
>         speed = np.linalg.norm(new_vel[i])
>         if speed > 3.0:
>             new_vel[i] *= 3.0 / speed
>     return (pos + new_vel * dt + 8.0) % 16.0 - 8.0, new_vel
> for _ in range(120):
>     pos, vel = step_boids(pos, vel)
> print(f"Final min obstacle clearance: {np.min(np.linalg.norm(pos - obs_c, axis=1) - obs_r):.2f}")
> plt.quiver(pos[:, 0], pos[:, 1], vel[:, 0], vel[:, 1])
> plt.gca().add_patch(plt.Circle(obs_c, obs_r, color="tab:red", alpha=0.35))
> plt.axis("equal"); plt.grid(True); plt.title("50-Agent Boids Around Obstacle"); plt.show()
> ```
> Tangential term (`0.8 * [-ny, nx]`) breaks head-on deadlocks cleanly.

- [ ] **Ex 3 (Bridge to PyTorch):** Rebuild a tiny 2D spiral classifier first using raw NumPy gradients, then in 15 lines of PyTorch — feel how `loss.backward()` automates exactly what you derived.

> [!check]- Solution — Ex 3 (Side-by-Side NumPy vs PyTorch Spiral Classifier)
> ```python
> import numpy as np, torch, torch.nn as nn
> rng = np.random.default_rng(0)
> N, K = 100, 3
> X = np.zeros((N * K, 2), dtype=np.float32)
> y = np.zeros(N * K, dtype=np.int64)
> for j in range(K):
>     ix = range(N * j, N * (j + 1))
>     r = np.linspace(0.0, 1.0, N)
>     t = np.linspace(j * 4, (j + 1) * 4, N) + rng.normal(0, 0.2, N)
>     X[ix], y[ix] = np.c_[r * np.sin(t), r * np.cos(t)], j
> W1, b1 = 0.1 * rng.normal(size=(2, 64)), np.zeros((1, 64))
> W2, b2 = 0.1 * rng.normal(size=(64, K)), np.zeros((1, K))
> for _ in range(800):
>     h = np.maximum(0, X @ W1 + b1)
>     logits = h @ W2 + b2
>     exp = np.exp(logits - logits.max(axis=1, keepdims=True))
>     dlogits = exp / exp.sum(axis=1, keepdims=True)
>     dlogits[range(len(y)), y] -= 1; dlogits /= len(y)
>     dW2, db2 = h.T @ dlogits, dlogits.sum(axis=0, keepdims=True)
>     dh = (dlogits @ W2.T) * (h > 0)
>     W1 -= X.T @ dh; b1 -= dh.sum(axis=0, keepdims=True); W2 -= dW2; b2 -= db2
> print("NumPy acc:", (logits.argmax(axis=1) == y).mean().round(3))
> model = nn.Sequential(nn.Linear(2, 64), nn.ReLU(), nn.Linear(64, K))
> opt = torch.optim.SGD(model.parameters(), lr=1.0)
> Xt, yt = torch.from_numpy(X), torch.from_numpy(y)
> for _ in range(800):
>     opt.zero_grad(); nn.functional.cross_entropy(model(Xt), yt).backward(); opt.step()
> print("PyTorch acc:", (model(Xt).argmax(dim=1) == yt).float().mean().item())
> ```
> Both hit `> 0.96` accuracy; manual backprop collapses to `loss.backward()`.

---

← [[A-Star Pathfinding & Grids (Sebastian Lague)]]  |  **Next:** [[Onshape CAD & Robot Frames]] — Move from game-engine intuition to real robot CAD geometry and inertia.
