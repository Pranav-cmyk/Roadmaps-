# Procedural Physics & Neural Nets (Sebastian Lague)

Building N-body gravity, boids, and a doodle-classifying neural network *from scratch* gives you raw engineering intuition for numerical simulation, vector math, and how neural nets actually deform space.

### Boids = Multi-Robot Swarm Control

Three tiny local rules produce lifelike flocking (and real drone/mobile-robot swarm coordination):
1. **Separation:** push away from neighbors closer than $d_{\text{safe}}$
2. **Alignment:** match average velocity of nearby neighbors
3. **Cohesion:** steer gently toward the local group centroid

**Read / clone:** [Sebastian Lague — I Tried Coding a Neural Network to Identify Doodles](https://www.youtube.com/watch?v=hfMk-kjRv4c) · [Sebastian Lague — Coding Adventures Playlist](https://www.youtube.com/c/SebastianLague/videos)

### Watch & learn

1. **Visual Intuition:** Watch [Sebastian Lague — Neural Network Doodles](https://www.youtube.com/watch?v=hfMk-kjRv4c) and explore his procedural simulation experiments on [Sebastian Lague's Channel](https://www.youtube.com/c/SebastianLague/videos).
2. **Upgrade to Real Physics:** Once your toy Unity experiment works, contrast it with real robot physics in [Trossen AI — MuJoCo Tutorial](https://www.youtube.com/watch?v=CfE8tC7p3vs).

### Try it

- [ ] **Ex 1 (Watch & Dissect):** Watch Sebastian's Neural Network video and trace **one forward pass + one gradient update** by hand for a 2→2→1 network.
- [ ] **Ex 2 (Mini Swarm / Gravity):** Code a 2D 50-agent Boids simulation (or 3-body gravity simulation) in Unity or Python/Pygame. Add an obstacle circle and observe how local repulsion breaks deadlocks.
- [ ] **Ex 3 (Bridge to PyTorch):** Rebuild a tiny 2D spiral classifier first using raw NumPy gradients, then in 15 lines of PyTorch — feel how `loss.backward()` automates exactly what you derived.

---

← [[A-Star Pathfinding & Grids (Sebastian Lague)]]  |  **Next:** [[Onshape CAD & Robot Frames]] — Move from game-engine intuition to real robot CAD geometry and inertia.
