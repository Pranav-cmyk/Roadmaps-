# Backprop & Neural Nets (micrograd)

When an RL policy outputs `NaN` torques or gradients vanish inside a vision-to-action network, understanding **autograd** lets you diagnose it in 2 minutes instead of guessing for 2 days.

### Chain Rule as Local Blame

Suppose $L = (a \cdot b + c)^2$.
Each tiny math node only needs to know **its own local slope**:
- Addition `+` **copies** the incoming gradient unchanged to both branches.
- Multiplication `*` **swaps & scales** the incoming gradient by the *other* input!
Multiply local slopes backward from loss to weights — that's the entire engine behind PyTorch!

**Read / clone:** [Learn PyTorch — Module 02: Neural Network Classification](https://www.learnpytorch.io/02_pytorch_classification/) *(or [index](https://www.learnpytorch.io/))* · Search Karpathy's *"Building micrograd"* & *"makemore Part 3/4"* (already listed in your [[PyTorch Roadmap]])

### Watch & learn

1. **Code Backprop From Scratch:** Follow every minute of [Andrej Karpathy — Building micrograd (Zero to Hero)](https://www.youtube.com/watch?v=VMj-3S1tku0) — pause and type every line yourself without copying.
2. **Scale It Into PyTorch:** Move straight to [Learn PyTorch for Deep Learning in a Day — Daniel Bourke](https://www.youtube.com/watch?v=Z_ikDlimN6A) to map `micrograd`'s scalar autograd onto real GPU tensors and `nn.Module`.

### Try it

- [ ] **Ex 1 (Build micrograd):** Implement a tiny `Value` class supporting `+`, `*`, `tanh`, and `.backward()` in ~60 lines of Python.
- [ ] **Ex 2 (Gradient Check):** Verify your `.backward()` against finite differences `(f(x+1e-5) - f(x-1e-5)) / 2e-5` on a 3-layer MLP. Max difference should be `< 1e-6`!
- [ ] **Ex 3 (Break Vanishing Gradients):** Train a 10-layer MLP with `tanh` vs `ReLU` + `LayerNorm` on two-moons data and print gradient norms of Layer 1 vs Layer 10.

---

← [[Perceptron & Gradient Descent]]  |  **Next:** [[CNNs & Visual Features]] — Apply those gradients to spatial visual features from camera pixels.
