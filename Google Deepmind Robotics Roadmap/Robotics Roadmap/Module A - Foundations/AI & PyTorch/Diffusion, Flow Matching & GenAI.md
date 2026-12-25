# Diffusion & Flow Matching (For Robot Policies!)

A robot picking up a fork can grab the left side *or* the right side — **both** are correct! Standard MSE regression averages them and slams into the middle! **Diffusion Policy** and **π0 (Flow Matching)** model *multimodal action distributions* cleanly.

### Why Averaging Fails Robots

Suppose a robot must dodge a pole either **left (`-1`)** or **right (`+1`)**.
- **MSE loss** tries to please both modes → outputs **`0`** → **crashes straight into the pole!**
- **Diffusion / Flow Matching** starts from random noise and iteratively *denoises* a sample onto **either `-1` OR `+1`** — clean, crisp, collision-free actions!

**Read / clone:** [Diffusion Policy (Columbia — Paper & Code)](https://diffusion-policy.cs.columbia.edu/) · [π0: Flow Matching VLA Paper (arXiv:2410.24164)](https://arxiv.org/abs/2410.24164) · [Diffusion Policy Paper (arXiv:2303.04137)](https://arxiv.org/abs/2303.04137)

### Watch & learn

1. **Visual & Physics Intuition:** Start with [The Physics Behind Diffusion Models](https://www.youtube.com/watch?v=R0uMcXsfo2o) and [Diffusion Models: DDPM Animated](https://www.youtube.com/watch?v=EhndHhIvWWw) to see score fields and denoising trajectories.
2. **Math Walkthrough:** Dive into [Diffusion Models | Paper Explanation & Math](https://www.youtube.com/watch?v=HoKDTa5jHvg) and [Diffusion Models From Scratch (Score-Based)](https://www.youtube.com/watch?v=B4oHJpEJBAA) for the exact DDPM objective.
3. **Connect to Robotics:** Finish by watching [Vision-Language-Action (VLA) Models Explained](https://www.youtube.com/watch?v=jnCog3oMxzM) to see why diffusion & flow matching run robot arms at 50–100 Hz.

### Try it

- [ ] **Ex 1 (Multimodal Failure Demo):** Create a 1D dataset where half the targets are `-1` and half are `+1` for input `x=0`. Train a tiny MSE MLP and watch it stubbornly output `0`.
- [ ] **Ex 2 (1D Toy DDPM / Flow Matching):** Train a tiny 3-layer network to reverse Gaussian noise (or learn a velocity field $v_\theta(x_t, t)$ from noise to data) on the exact same `{-1, +1}` dataset (or 2D spiral). Plot 500 generated samples — verify both modes survive!

---

← [[Transformers & Attention]]  |  **Next:** [[ROS 2 Jazzy Core]] — Jump straight into the live robotics middleware running on Linux.
