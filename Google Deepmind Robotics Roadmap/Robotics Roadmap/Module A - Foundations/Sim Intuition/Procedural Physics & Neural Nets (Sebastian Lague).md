# Procedural Physics & Neural Nets (Sebastian Lague)

Building N-body gravity, boids, and a doodle-classifying neural network *from scratch* gives you raw engineering intuition for numerical simulation, vector math, and how neural nets actually deform space.

### Boids = Multi-Robot Swarm Control

Three tiny local rules produce lifelike flocking (and real drone/mobile-robot swarm coordination):
1. **Separation:** push away from neighbors closer than $d_{\text{safe}}$
2. **Alignment:** match average velocity of nearby neighbors
3. **Cohesion:** steer gently toward the local group centroid

**Read / clone:** [Sebastian Lague — I Tried Coding a Neural Network to Identify Doodles](https://www.youtube.com/watch?v=hfMk-kjRv4c) · [Sebastian Lague — Coding Adventures Playlist](https://www.youtube.com/c/SebastianLague/videos)

### Daily milestones

- [ ] **Day 1 (~35 min) — Scratch Neural Net Visual Pass:** Watch [Sebastian Lague — Neural Network Doodles](https://www.youtube.com/watch?v=hfMk-kjRv4c) (full video, pausing at the gradient calculation segments).
	- **Learn specifically:** How weights + biases + nonlinear activations bend input space, and how nudging each weight along `-∂L/∂w` lowers prediction error.
	- **Done when:** You finish tracing the 2→2→1 forward + backward pass by hand (**Ex 1**).
- [ ] **Day 2 (~40 min) — Emergent Swarms & Real Physics Contrast:** Pick one procedural sim video on [Sebastian Lague's Channel](https://www.youtube.com/c/SebastianLague/videos) (e.g., Boids/flocking or gravity) and contrast toy physics with real articulated simulation in the first 20 min of [Trossen AI — MuJoCo Tutorial](https://www.youtube.com/watch?v=CfE8tC7p3vs).
	- **Learn specifically:** Local neighbor steering rules (separation, alignment, cohesion) plus obstacle repulsion, and why articulated robots need rigid-body constraint solvers instead of ad-hoc forces.
	- **Done when:** **Ex 2 and Ex 3** both run and show loss dropping smoothly on the 2D spiral dataset.

### Try it

- [ ] **Ex 1 (Watch & Dissect):** Watch Sebastian's Neural Network video and trace **one forward pass + one gradient update** by hand for a 2→2→1 network.

> [!check]- Solution — Ex 1 (Exact Verified Numbers, Sigmoid + MSE)
> Setup: inputs `x = [1.0, 0.5]`, target `y = 1.0`, loss $L = \frac{1}{2}(\hat{y} - y)^2$, learning rate `lr = 0.5`.
> Initial weights: `w11=0.4, w12=-0.2, b1=0`, `w21=0.1, w22=0.6, b2=0`, output `v1=0.5, v2=-0.5, b3=0`.
>
> **Forward pass ($\sigma(z) = 1/(1+e^{-z})$):**
> - $z_1 = 0.4(1.0) - 0.2(0.5) = 0.3000 \implies a_1 = \sigma(0.3) = \mathbf{0.5744}$
> - $z_2 = 0.1(1.0) + 0.6(0.5) = 0.4000 \implies a_2 = \sigma(0.4) = \mathbf{0.5987}$
> - $z_3 = 0.5(0.5744) - 0.5(0.5987) = -0.0121 \implies \hat{y} = \mathbf{0.4970}$
> - Loss: $L = \frac{1}{2}(0.4970 - 1.0)^2 = \mathbf{0.1265}$
>
> **Backward pass (chain rule):**
> - $\delta_3 = (\hat{y} - y)\,\hat{y}(1-\hat{y}) = -0.5030 \times 0.2500 = \mathbf{-0.1258}$
> - $\partial L/\partial v_1 = \delta_3 a_1 = -0.0722$, $\partial L/\partial v_2 = \delta_3 a_2 = -0.0753$
> - $\delta_1 = (\delta_3 v_1)\,a_1(1-a_1) = -0.0154$, $\delta_2 = (\delta_3 v_2)\,a_2(1-a_2) = +0.0151$
> - $\partial L/\partial w_{11} = -0.0154$, $\partial L/\partial w_{12} = -0.0077$, $\partial L/\partial w_{21} = +0.0151$, $\partial L/\partial w_{22} = +0.0076$
>
> **After 1 update ($w \leftarrow w - 0.5\,\nabla L$):**
> `v1 = 0.5361`, `v2 = -0.4624`, `b3 = 0.0629`, `w11 = 0.4077`, `w12 = -0.1962`, `w21 = 0.0924`, `w22 = 0.5962`.
> New prediction rises from `0.4970 → 0.5245` and loss drops **`0.1265 → 0.1130`**!

- [ ] **Ex 2 (Mini Swarm / Gravity):** Code a 2D 50-agent Boids simulation (or 3-body gravity simulation) in Unity or Python/Pygame. Add an obstacle circle and observe how local repulsion breaks deadlocks.

> [!check]- Solution — Ex 2 (50-Agent 2D Boids + Obstacle Avoidance)
> ```python
> import numpy as np
> import matplotlib.pyplot as plt
>
> rng = np.random.default_rng(1)
> N, dt = 50, 0.05
> pos = rng.uniform(-5, 5, (N, 2))
> vel = rng.normal(0, 1, (N, 2))
> obs_c, obs_r = np.array([0.0, 0.0]), 1.6
>
> def step_boids(pos, vel):
>     new_vel = vel.copy()
>     for i in range(N):
>         d = pos - pos[i]
>         dist = np.linalg.norm(d, axis=1)
>         nbrs = (dist > 0) & (dist < 2.5)
>         close = (dist > 0) & (dist < 1.0)
>         acc = np.zeros(2)
>         if close.any():  # 1. Separation
>             acc -= np.sum(d[close] / (dist[close, None] ** 2 + 1e-4), axis=0) * 1.5
>         if nbrs.any():   # 2. Alignment + 3. Cohesion
>             acc += (vel[nbrs].mean(axis=0) - vel[i]) * 0.8
>             acc += (pos[nbrs].mean(axis=0) - pos[i]) * 0.4
>         # Obstacle circle repulsion + tiny tangential swirl to break head-on deadlocks
>         to_obs = pos[i] - obs_c
>         d_obs = np.linalg.norm(to_obs)
>         if d_obs < obs_r + 1.2:
>             n = to_obs / (d_obs + 1e-6)
>             tang = np.array([-n[1], n[0]])
>             acc += (n * 4.0 + tang * 0.8) / max(d_obs - obs_r + 0.1, 0.1)
>         new_vel[i] += acc * dt
>         speed = np.linalg.norm(new_vel[i])
>         if speed > 3.0:
>             new_vel[i] *= 3.0 / speed
>     pos = (pos + new_vel * dt + 8.0) % 16.0 - 8.0  # wrap world [-8, 8]
>     return pos, new_vel
>
> for _ in range(120):
>     pos, vel = step_boids(pos, vel)
>
> min_clearance = np.min(np.linalg.norm(pos - obs_c, axis=1) - obs_r)
> print(f"Final min obstacle clearance: {min_clearance:.2f} (positive = collision-free!)")
> plt.quiver(pos[:, 0], pos[:, 1], vel[:, 0], vel[:, 1])
> plt.gca().add_patch(plt.Circle(obs_c, obs_r, color="tab:red", alpha=0.35))
> plt.axis("equal"); plt.grid(True); plt.title("50-Agent Boids Around Obstacle"); plt.show()
> ```
> Adding a tiny **tangential term (`tang * 0.8`)** breaks the symmetric head-on deadlock directly in front of the obstacle so agents split smoothly around it.

- [ ] **Ex 3 (Bridge to PyTorch):** Rebuild a tiny 2D spiral classifier first using raw NumPy gradients, then in 15 lines of PyTorch — feel how `loss.backward()` automates exactly what you derived.

> [!check]- Solution — Ex 3 (Side-by-Side NumPy vs PyTorch Spiral Classifier)
> ```python
> import numpy as np
> import torch, torch.nn as nn
>
> # Generate 3-class 2D spiral dataset
> rng = np.random.default_rng(0)
> N, K = 100, 3
> X = np.zeros((N * K, 2), dtype=np.float32)
> y = np.zeros(N * K, dtype=np.int64)
> for j in range(K):
>     ix = range(N * j, N * (j + 1))
>     r = np.linspace(0.0, 1.0, N)
>     t = np.linspace(j * 4, (j + 1) * 4, N) + rng.normal(0, 0.2, N)
>     X[ix] = np.c_[r * np.sin(t), r * np.cos(t)]
>     y[ix] = j
>
> # --- 1) Raw NumPy 2-layer ReLU MLP (manual backprop) ---
> W1, b1 = 0.1 * rng.normal(size=(2, 64)), np.zeros((1, 64))
> W2, b2 = 0.1 * rng.normal(size=(64, K)), np.zeros((1, K))
> for step in range(800):
>     h = np.maximum(0, X @ W1 + b1)
>     logits = h @ W2 + b2
>     exp = np.exp(logits - logits.max(axis=1, keepdims=True))
>     probs = exp / exp.sum(axis=1, keepdims=True)
>     dlogits = probs.copy(); dlogits[range(len(y)), y] -= 1; dlogits /= len(y)
>     dW2, db2 = h.T @ dlogits, dlogits.sum(axis=0, keepdims=True)
>     dh = (dlogits @ W2.T) * (h > 0)
>     dW1, db1 = X.T @ dh, dh.sum(axis=0, keepdims=True)
>     W1 -= 1.0 * dW1; b1 -= 1.0 * db1; W2 -= 1.0 * dW2; b2 -= 1.0 * db2
> print("NumPy acc:", (logits.argmax(axis=1) == y).mean().round(3))
>
> # --- 2) Same network in PyTorch ---
> model = nn.Sequential(nn.Linear(2, 64), nn.ReLU(), nn.Linear(64, K))
> opt = torch.optim.SGD(model.parameters(), lr=1.0)
> Xt, yt = torch.from_numpy(X), torch.from_numpy(y)
> for step in range(800):
>     opt.zero_grad()
>     loss = nn.functional.cross_entropy(model(Xt), yt)
>     loss.backward()
>     opt.step()
> print("PyTorch acc:", (model(Xt).argmax(dim=1) == yt).float().mean().item())
> ```
> Both hit **`> 0.96`** accuracy on the nonlinear spiral! Notice the 6 lines of manual Jacobian math in NumPy collapse to a single `loss.backward()`.

---

← [[A-Star Pathfinding & Grids (Sebastian Lague)]]  |  **Next:** [[Onshape CAD & Robot Frames]] — Move from game-engine intuition to real robot CAD geometry and inertia.
