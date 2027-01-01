# Procedural Physics & Neural Nets (Sebastian Lague)

*1-Week Module · Module A (Sim Intuition) · Goal: Code 50-agent Boids avoidance and compare NumPy vs PyTorch spiral backprop*

## 1. Introduction

Building gravity, boids (flocking swarms), and neural nets from scratch gives you direct intuition for numerical simulations, 2D/3D vectors, and how networks reshape decision space. Those exact instincts — soft repulsive fields vs rigid-body joint constraints, and manual slopes vs `loss.backward()` — bridge Module A straight into MuJoCo physics and PyTorch robot policies in the **Sim → Humanoid** progression.

### Boids = Swarm Control

1. **Separation:** repel neighbors closer than $d_{\text{safe}}$ (minimum safe distance)
2. **Alignment:** match neighbor velocity
3. **Cohesion:** steer toward group centroid (average neighbor position)

**Read / clone:** [Sebastian Lague — I Tried Coding a Neural Network to Identify Doodles](https://www.youtube.com/watch?v=hfMk-kjRv4c) · [Sebastian Lague — Coding Adventures Playlist](https://www.youtube.com/c/SebastianLague/videos)

## 2. Quickstart — Jump Straight to What We're Building

See one tiny neuron's forward + sigmoid + MSE loss step in 4 lines of Python:

```python
import math
x, w, b, y = 1.0, 0.4, 0.0, 1.0
y_hat = 1.0 / (1.0 + math.exp(-(w * x + b)))
print(f"y_hat={y_hat:.4f}  loss={0.5 * (y_hat - y) ** 2:.4f}")
```

**Expected output:** `y_hat=0.5987  loss=0.0805`

## 3. Daily Milestones (1-Week Module)

### Day 1 (~35 min) — Scratch NN Visual

- [ ] Watch [Sebastian Lague — NN Doodles](https://www.youtube.com/watch?v=hfMk-kjRv4c) and pause at gradient steps.
- [ ] Trace weights, biases, activations, and `-∂L/∂w` (negative gradient) updates.
- [ ] Hand-trace **Ex 1** (a tiny `2→2→1` network).

> **Why it matters:** Working through one update by hand demystifies every deep learning framework before you ever call `.backward()`.

**Try it:**

- [ ] **Ex 1 (Watch & Dissect):** Watch Sebastian's Neural Network video and trace **one forward pass + one gradient update** by hand for a 2→2→1 network (2 inputs, 2 hidden neurons, 1 output).

> **Solution (Solution — Ex 1 (Exact Verified Numbers, Sigmoid + MSE)):** [[Procedural Physics & Neural Nets (Sebastian Lague) — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

### Day 2 (~40 min) — Swarms & Rigid-Body Contrast

- [ ] Watch 1 simulation video on [Sebastian Lague's Channel](https://www.youtube.com/c/SebastianLague/videos) + the first 20m of [Trossen AI — MuJoCo Tutorial](https://www.youtube.com/watch?v=CfE8tC7p3vs).
- [ ] Compare simple boids repulsion rules against articulated rigid-body constraint solvers in MuJoCo.
- [ ] Run **Ex 2–3** and verify the spiral classifier loss drops.

> **Why it matters:** Swarms use soft local forces; robot arms use hard joint constraints — knowing when each fits makes physics debugging much faster.

**Try it:**

- [ ] **Ex 2 (Mini Swarm / Gravity):** Code a 2D 50-agent Boids simulation (or 3-body gravity simulation) in Unity or Python/Pygame. Add an obstacle circle and observe how local repulsion breaks deadlocks.

> **Solution (Solution — Ex 2 (50-Agent 2D Boids + Obstacle Avoidance)):** [[Procedural Physics & Neural Nets (Sebastian Lague) — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

- [ ] **Ex 3 (Bridge to PyTorch):** Rebuild a tiny 2D spiral classifier first using raw NumPy gradients, then in 15 lines of PyTorch — feel how `loss.backward()` (automatic backpropagation) automates exactly what you derived.

> **Solution (Solution — Ex 3 (Side-by-Side NumPy vs PyTorch Spiral Classifier)):** [[Procedural Physics & Neural Nets (Sebastian Lague) — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

## 4. Key Terms Used

| Term / Symbol | Plain-English meaning |
|---|---|
| `d_safe` | Minimum safe gap between neighboring agents before they push apart |
| `Boids` | Classic 3-rule swarm model: separation, alignment, cohesion |
| `dt` | Fixed simulation time step per update (e.g., `0.05 s`) |
| `L` / `MSE` | Loss (prediction error); `MSE` = Mean Squared Error |
| `ŷ` | Predicted output from the network (read "y-hat") |
| `∂L/∂w` | Slope/gradient: how much loss `L` changes when weight `w` nudges up |
| `lr` | Learning rate: how big a step to take opposite the gradient |
| `σ` (Sigmoid) | Smooth curve that squashes any number into `(0, 1)` |
| `δ` (delta) | Local error signal passed backward through a layer |
| `logits` | Raw, unnormalized class scores before converting to probabilities |
| `ReLU` | Activation that keeps positive values and turns negatives to `0` |
| `SGD` / `.backward()` | Stochastic Gradient Descent optimizer / PyTorch auto-gradient call |

## 5. Next Module

← [[A-Star Pathfinding & Grids (Sebastian Lague)]]  |  **Next:** [[Onshape CAD & Robot Frames]] — Move from game-engine intuition to real robot CAD geometry and inertia.
