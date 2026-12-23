### Chapter 0: PyTorch Setup & Tensor Fluency

 * [ ] Learn PyTorch: Complete Modules 00–01 (Tensors & PyTorch Workflow) on learnpytorch.io
 * [ ] Practice: Run 1_perceptron.ipynb from the book repository locally to verify your Python/GPU environment
 
### Chapter 1: The Perceptron

 * [ ] Raschka (DL Fundamentals): Unit 1 — Implementing a Perceptron in Python and vectorizing it with matrix multiplication
 * [ ] Goal: Understand weights, biases, dot products, and linear decision boundaries in pure PyTorch tensors
### Chapter 2: Gradient Descent

 * [ ] Raschka (DL Fundamentals): Unit 3 — Computation graphs, logistic regression, and Stochastic Gradient Descent
 * [ ] Learn PyTorch: Module 02 (Neural Network Classification) on learnpytorch.io
 * [ ] Goal: Write a manual training loop (forward → loss → zero_grad → backward → step) without guessing what each line does
### Chapter 3: Backpropagation
 * [ ] Karpathy (Zero to Hero): Building micrograd — Build a scalar autograd engine from scratch
 * [ ] Karpathy (Zero to Hero): Becoming a Backprop Ninja (makemore Part 4) — Manually derive and code tensor backward passes without loss.backward()
 * [ ] Goal: Treat autograd as a time-saver rather than a black box
### Chapter 4: Deep Learning
 * [ ] Raschka (DL Fundamentals): Units 4 & 6 — Multilayer Perceptrons (XOR & MNIST), DataLoaders, BatchNorm, Dropout, and GPU training
 * [ ] Karpathy (Zero to Hero): Watch Building makemore Part 3: Activations & Gradients, BatchNorm on Andrej Karpathy's channel
 * [ ] Goal: Diagnose vanishing/exploding gradients and understand why depth and normalization work 
### Chapter 5: AlexNet
 * [ ] Raschka (DL Fundamentals): Unit 7 — Convolutional Neural Networks, image tensors, data augmentation, and transfer learning
 * [ ] Learn PyTorch: Module 03 (PyTorch Computer Vision) on learnpytorch.io
 * [ ] Goal: Build and train a CNN in PyTorch and inspect feature maps, strides, and receptive fields
### Chapter 6: Neural Scaling Laws
 * [ ] Raschka (DL Fundamentals): Unit 9 — Mixed-precision training, torch.compile, batch-size throughput, and multi-GPU scaling
 * [ ] Karpathy (Zero to Hero): Let's reproduce GPT-2 (124M) — Real-world compute bottlenecks, throughput tuning, and loss curves
 * [ ] Book Repo: Run the 6_map_gpt_4_curve.ipynb and 6_neural_scaling_gpt_3_plot.ipynb notebooks in stephencwelch/ai_book
### Chapter 7: Mechanistic Interpretability
 * [ ] ARENA Curriculum: Chapter 1: Transformer Interpretability — Hands-on PyTorch exercises based on Anthropic's transformer circuits work and Neel Nanda's tutorials
 * [ ] Goal: Use PyTorch forward hooks to inspect, cache, and ablate internal layer activations
### Chapter 8: Attention
 * [ ] Raschka (DL Fundamentals): Unit 8 — Self-attention and Transformer basics
 * [ ] Karpathy (Zero to Hero): Watch Let's build GPT: from scratch, in code, spelled out on Andrej Karpathy's channel and Let's build the GPT Tokenizer
 * [ ] Bonus Walkthrough: Sebastian Raschka's Implementing a GPT model from Scratch for layer norm, GELU, and residual connections
### Chapter 9: Video and Image Generation
 * [ ] fast.ai (Part 2): From Deep Learning Foundations to Stable Diffusion — Start with Lesson 9: Stable Diffusion
 * [ ] Goal: Implement DDPM noise prediction, U-Nets, VAEs, CLIP embeddings, and reverse-diffusion sampling schedulers in PyTorch

