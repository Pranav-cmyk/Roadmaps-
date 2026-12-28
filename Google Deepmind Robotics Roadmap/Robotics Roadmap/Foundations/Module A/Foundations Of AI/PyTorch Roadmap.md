# PyTorch Roadmap

A chapter-by-chapter study checklist taking you from basic PyTorch tensors all the way through backpropagation, CNNs, Transformers, interpretability, and diffusion models.

### Terms used here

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

---

### Chapter 0: PyTorch Setup & Tensor Fluency

- [ ] Learn PyTorch: Complete Modules 00–01 (Tensors — GPU-ready number arrays — & PyTorch Workflow) on learnpytorch.io
- [ ] Practice: Run `1_perceptron.ipynb` from the book repository locally to verify your Python/GPU environment

> **Why it matters:** A clean local setup and tensor shape fluency prevent most early crashes.

---

### Chapter 1: The Perceptron

- [ ] Raschka (DL Fundamentals): Unit 1 — Implementing a Perceptron (single linear neuron) in Python and vectorizing (using matrix math instead of loops) it with matrix multiplication
- [ ] Goal: Understand weights, biases, dot products, and linear decision boundaries in pure PyTorch tensors

---

### Chapter 2: Gradient Descent

- [ ] Raschka (DL Fundamentals): Unit 3 — Computation graphs, logistic regression, and Stochastic Gradient Descent (`SGD`, mini-batch slope updates)
- [ ] Learn PyTorch: Module 02 (Neural Network Classification) on learnpytorch.io
- [ ] Goal: Write a manual training loop (`forward → loss → zero_grad → backward → step` — predict, score error, clear old slopes, compute new slopes, update weights) without guessing what each line does

---

### Chapter 3: Backpropagation

- [ ] Karpathy (Zero to Hero): Building micrograd — Build a scalar autograd (automatic slope calculator) engine from scratch
- [ ] Karpathy (Zero to Hero): Becoming a Backprop Ninja (makemore Part 4) — Manually derive and code tensor backward passes without `loss.backward()`
- [ ] Goal: Treat autograd as a time-saver rather than a black box

---

### Chapter 4: Deep Learning

- [ ] Raschka (DL Fundamentals): Units 4 & 6 — Multilayer Perceptrons (`MLP`, stacked layers for XOR & MNIST), DataLoaders, BatchNorm, Dropout, and GPU training
- [ ] Karpathy (Zero to Hero): Watch Building makemore Part 3: Activations & Gradients, BatchNorm on Andrej Karpathy's channel
- [ ] Goal: Diagnose vanishing/exploding gradients and understand why depth and normalization work

---

### Chapter 5: AlexNet

- [ ] Raschka (DL Fundamentals): Unit 7 — Convolutional Neural Networks (`CNN`, image filter stacks), image tensors, data augmentation, and transfer learning
- [ ] Learn PyTorch: Module 03 (PyTorch Computer Vision) on learnpytorch.io
- [ ] Goal: Build and train a CNN in PyTorch and inspect feature maps, strides (filter step sizes), and receptive fields (input area each neuron sees)

---

### Chapter 6: Neural Scaling Laws

- [ ] Raschka (DL Fundamentals): Unit 9 — Mixed-precision training (faster lower-bit math), `torch.compile` (graph compiler speedup), batch-size throughput, and multi-GPU scaling
- [ ] Karpathy (Zero to Hero): Let's reproduce GPT-2 (124M) — Real-world compute bottlenecks, throughput tuning, and loss curves
- [ ] Book Repo: Run the `6_map_gpt_4_curve.ipynb` and `6_neural_scaling_gpt_3_plot.ipynb` notebooks in `stephencwelch/ai_book`

---

### Chapter 7: Mechanistic Interpretability

- [ ] ARENA Curriculum: Chapter 1: Transformer Interpretability — Hands-on PyTorch exercises based on Anthropic's transformer circuits work and Neel Nanda's tutorials
- [ ] Goal: Use PyTorch forward hooks (callbacks that read layer outputs) to inspect, cache, and ablate (temporarily turn off) internal layer activations

---

### Chapter 8: Attention

- [ ] Raschka (DL Fundamentals): Unit 8 — Self-attention and Transformer basics
- [ ] Karpathy (Zero to Hero): Watch Let's build GPT: from scratch, in code, spelled out on Andrej Karpathy's channel and Let's build the GPT Tokenizer
- [ ] Bonus Walkthrough: Sebastian Raschka's Implementing a GPT model from Scratch for layer norm (`LayerNorm`), `GELU` (smooth activation), and residual connections (skip pathways)

---

### Chapter 9: Video and Image Generation

- [ ] fast.ai (Part 2): From Deep Learning Foundations to Stable Diffusion — Start with Lesson 9: Stable Diffusion
- [ ] Goal: Implement `DDPM` (diffusion denoising) noise prediction, U-Nets, VAEs (compressors), CLIP embeddings (paired text-image vectors), and reverse-diffusion sampling schedulers in PyTorch
