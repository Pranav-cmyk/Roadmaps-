# PyTorch Roadmap

*1-Week Module · Module A (Foundations of AI) · Goal: Map the complete chapter-by-chapter PyTorch progression from tensors to diffusion policies*

## 1. Introduction

A chapter-by-chapter study checklist taking you from basic PyTorch tensors all the way through backpropagation, CNNs, Transformers, interpretability, and diffusion models. Use this note as your master index for the **Module A — AI & PyTorch** track: every concept here feeds directly into the neural policies powering the **Sim → Humanoid** progression (vision backbones for Stage 1 perception, MLPs for Stage 3 PPO locomotion, and Transformer/Diffusion policies for Stage 4 manipulation).

> **Pacing rule:** Split any Karpathy, Raschka, or fast.ai video longer than 1 hour into `<= 55 min` daily parts.

## 2. Quickstart — Jump Straight to What We're Building

Verify your PyTorch tensor + autograd + GPU pipeline in 4 lines before picking your first chapter:

```python
import torch
x = torch.tensor([2.0, -3.0], device="cuda" if torch.cuda.is_available() else "cpu", requires_grad=True)
loss = (x ** 2).sum()
loss.backward()
print(f"device={x.device}  loss={loss.item():.1f}  grad={x.grad.tolist()}")
```

**Expected output:** `device=cuda:0  loss=13.0  grad=[4.0, -6.0]` *(or `device=cpu` if CUDA is off)*

## 3. Daily Milestones (1-Week Module)

### Day 1 (~45 min) — Chapter 0 & 1: Setup, Tensors & Perceptron

- [ ] Learn PyTorch: Complete Modules 00–01 (Tensors — GPU-ready number arrays — & PyTorch Workflow) on learnpytorch.io
- [ ] Practice: Run `1_perceptron.ipynb` from the book repository locally to verify your Python/GPU environment
- [ ] Raschka (DL Fundamentals): Unit 1 — Implementing a Perceptron (single linear neuron) in Python and vectorizing (using matrix math instead of loops) it with matrix multiplication
- [ ] Goal: Understand weights, biases, dot products, and linear decision boundaries in pure PyTorch tensors

> **Why it matters:** A clean local setup and tensor shape fluency prevent most early crashes.

### Day 2 (~50 min) — Chapter 2: Gradient Descent

- [ ] Raschka (DL Fundamentals): Unit 3 — Computation graphs, logistic regression, and Stochastic Gradient Descent (`SGD`, mini-batch slope updates)
- [ ] Learn PyTorch: Module 02 (Neural Network Classification) on learnpytorch.io
- [ ] Goal: Write a manual training loop (`forward → loss → zero_grad → backward → step` — predict, score error, clear old slopes, compute new slopes, update weights) without guessing what each line does

> **Why it matters:** Every RL and VLA training run executes this exact 5-step loop under the hood.

### Day 3 (~50 min) — Chapter 3: Backpropagation *(split long videos into `<= 55 min` parts)*

- [ ] Karpathy (Zero to Hero): Building micrograd — Build a scalar autograd (automatic slope calculator) engine from scratch *(Part 1–3, `<= 55 min` each)*
- [ ] Karpathy (Zero to Hero): Becoming a Backprop Ninja (makemore Part 4) — Manually derive and code tensor backward passes without `loss.backward()` *(split into `<= 55 min` parts)*
- [ ] Goal: Treat autograd as a time-saver rather than a black box

> **Why it matters:** Reading raw backward passes lets you diagnose `NaN` gradients and broken policy losses in minutes.

### Day 4 (~45 min) — Chapter 4 & 5: Deep Learning & AlexNet (CNNs)

- [ ] Raschka (DL Fundamentals): Units 4 & 6 — Multilayer Perceptrons (`MLP`, stacked layers for XOR & MNIST), DataLoaders, BatchNorm, Dropout, and GPU training
- [ ] Karpathy (Zero to Hero): Watch Building makemore Part 3: Activations & Gradients, BatchNorm on Andrej Karpathy's channel *(split into `<= 55 min` parts)*
- [ ] Goal: Diagnose vanishing/exploding gradients and understand why depth and normalization work
- [ ] Raschka (DL Fundamentals): Unit 7 — Convolutional Neural Networks (`CNN`, image filter stacks), image tensors, data augmentation, and transfer learning
- [ ] Learn PyTorch: Module 03 (PyTorch Computer Vision) on learnpytorch.io
- [ ] Goal: Build and train a CNN in PyTorch and inspect feature maps, strides (filter step sizes), and receptive fields (input area each neuron sees)

> **Why it matters:** Normalization keeps deep networks trainable, while CNNs turn raw robot camera frames into reusable spatial features.

### Day 5 (~45 min) — Chapter 6 & 7: Neural Scaling Laws & Interpretability

- [ ] Raschka (DL Fundamentals): Unit 9 — Mixed-precision training (faster lower-bit math), `torch.compile` (graph compiler speedup), batch-size throughput, and multi-GPU scaling
- [ ] Karpathy (Zero to Hero): Let's reproduce GPT-2 (124M) — Real-world compute bottlenecks, throughput tuning, and loss curves *(split into `<= 55 min` parts)*
- [ ] Book Repo: Run the `6_map_gpt_4_curve.ipynb` and `6_neural_scaling_gpt_3_plot.ipynb` notebooks in `stephencwelch/ai_book`
- [ ] ARENA Curriculum: Chapter 1: Transformer Interpretability — Hands-on PyTorch exercises based on Anthropic's transformer circuits work and Neel Nanda's tutorials
- [ ] Goal: Use PyTorch forward hooks (callbacks that read layer outputs) to inspect, cache, and ablate (temporarily turn off) internal layer activations

> **Why it matters:** Scaling laws guide your compute budget on an RTX 4060, and forward hooks let you debug what a robot policy actually sees.

### Day 6 (~50 min) — Chapter 8: Attention & Transformers

- [ ] Raschka (DL Fundamentals): Unit 8 — Self-attention and Transformer basics
- [ ] Karpathy (Zero to Hero): Watch Let's build GPT: from scratch, in code, spelled out on Andrej Karpathy's channel *(split into `<= 55 min` parts)* and Let's build the GPT Tokenizer *(split into `<= 55 min` parts)*
- [ ] Bonus Walkthrough: Sebastian Raschka's Implementing a GPT model from Scratch for layer norm (`LayerNorm`), `GELU` (smooth activation), and residual connections (skip pathways)

> **Why it matters:** Self-attention is the shared backbone of RT-2, OpenVLA, ACT, π0, and Gemini Robotics.

### Day 7 (~45 min) — Chapter 9: Video and Image Generation (Diffusion)

- [ ] fast.ai (Part 2): From Deep Learning Foundations to Stable Diffusion — Start with Lesson 9: Stable Diffusion *(split into `<= 55 min` parts)*
- [ ] Goal: Implement `DDPM` (diffusion denoising) noise prediction, U-Nets, VAEs (compressors), CLIP embeddings (paired text-image vectors), and reverse-diffusion sampling schedulers in PyTorch

> **Why it matters:** Diffusion denoising unlocks multimodal robot action policies that handle multiple valid trajectories without collapsing to their average.

## 4. Key Terms Used

| Term / Symbol | Plain-English meaning |
|---|---|
| `Tensor` | Multi-dimensional number grid that runs on GPUs and tracks gradients |
| `Vectorizing` | Replacing slow Python loops with fast matrix multiplication |
| `SGD` | Stochastic Gradient Descent: updating weights from noisy mini-batches |
| `Autograd` | PyTorch's automatic gradient engine (`loss.backward()`) |
| `zero_grad` / `step` | Clear old gradients (`zero_grad`), then apply the weight update (`step`) |
| `MLP` | Multilayer Perceptron: stack of simple linear + nonlinear layers |
| `BatchNorm` / `Dropout` | Layers that stabilize training scale / randomly drop units to reduce overfitting |
| `CNN` | Convolutional Neural Network: slides small filters across images |
| `Stride` / receptive field | Filter step size / how wide a patch of the input image a neuron sees |
| `Forward hook` / ablate | Callback to read internal layer outputs / disabling parts to test their role |
| `LayerNorm` / `GELU` | Normalization layer / smooth activation commonly used inside Transformers |
| `DDPM` / `U-Net` / `VAE` / `CLIP` | Diffusion noise model / encoder-decoder backbone / image compressor / text-image encoder |

## 5. Next Module

← [[02. Capstone Progression (Sim to Humanoid)]]  |  **Next:** [[Perceptron & Gradient Descent]] — Write your first raw gradient-descent loop in Python and PyTorch.
