# CNNs & Visual Features (Lean Robotics Pass)

*1-Week Module · Module A (AI & PyTorch) · Goal: Extract spatial features, verify conv shapes, and peek inside pretrained backbones*

## 1. Introduction

Skip training ImageNet classics from scratch. Focus on **spatial feature maps, strides, receptive fields, and pretrained vision backbones** that turn raw robot camera images into useful features. In the **Sim → Humanoid** progression, CNN backbones sit right at the front of Stage 1 live perception and Stage 4 manipulation policies, translating webcam or wrist-camera pixels into compact visual embeddings.

### Translation Equivariance

A sliding 3×3 kernel (filter) detects the same feature (e.g., a mug rim) anywhere in the frame: shift the mug 40 px right → its activation shifts 40 px right. That makes CNNs far more sample-efficient than a flattened MLP (plain dense network).

**Read / clone:** [Learn PyTorch — Module 03: Computer Vision](https://www.learnpytorch.io/03_pytorch_computer_vision/)

## 2. Quickstart — Jump Straight to What We're Building

Trace how a robot camera image shrinks through a tiny CNN stem in 4 lines:

```python
import torch, torch.nn as nn
x = torch.randn(1, 3, 224, 224)
out = nn.Sequential(nn.Conv2d(3, 32, 7, 2, 3), nn.MaxPool2d(2), nn.Conv2d(32, 64, 3, 1, 1))(x)
print("output shape:", tuple(out.shape))
```

**Expected output:** `output shape: (1, 64, 56, 56)`

## 3. Daily Milestones (1-Week Module)

### Day 1 (~30 min) — Convolutions & Pooling

- [ ] Watch [StatQuest — CNNs](https://www.youtube.com/watch?v=HGwBXDKFk9I) + [Computerphile — CNNs](https://www.youtube.com/watch?v=py5byOOHZM8).
- [ ] **Book (*Illustrated Guide to AI*):** Read **Ch. 5 — AlexNet** (*"The moment we stopped understanding AI"*, p. 182; Code p. 208, Ex p. 213).
- [ ] Focus on 3×3 kernels, weight sharing (reusing the same filter across the whole image), and how stride (step size), padding (border), and pooling shrink `H×W` while channels grow.
- [ ] Run **Ex 1** to plot Sobel-X, Sobel-Y, and Gaussian blur on a webcam frame.

> **Why it matters:** Every robot camera stream starts as pixels; sliding filters extract edges and textures without millions of redundant weights.

**Try it:**

- [ ] **Ex 1 (Hand-Code a Filter):** Take a photo from your laptop webcam. Apply a horizontal Sobel kernel, vertical Sobel kernel, and Gaussian blur using pure NumPy/SciPy (or `cv2.filter2D`) and display all three side-by-side.

> **Solution (Solution — Ex 1):** [[CNNs & Visual Features — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

### Day 2 (~50 min) — Shape Math & Backbones (CS231N Part 1)

- [ ] Watch **Part 1 (0:00–0:50)** of Lec 1 of [Stanford CS231N (Spring 2025)](https://www.youtube.com/watch?v=Edr4uZFh4EE) *(finish remaining ~25m on Day 3 if desired)* + the backbone-freezing part of [PyTorch Transfer Learning](https://www.youtube.com/watch?v=ueLolShyFqs) + [Module 03](https://www.learnpytorch.io/03_pytorch_computer_vision/).
- [ ] Master the output-size formula $H_{\text{out}} = \lfloor (H + 2p - k)/s \rfloor + 1$ and PyTorch forward hooks.
- [ ] Run **Ex 2–3** to verify shapes and highlight detected edges/textures.

> **Why it matters:** Most robot policies plug into a pretrained vision backbone — freezing layers and checking tensor shapes saves hours of debugging.

**Try it:**

- [ ] **Ex 2 (Spatial Math Check):** For an input `(B, 3, 224, 224)` (batch `B`, 3 RGB channels, 224×224 px), compute output shapes after `Conv2d(3, 32, k=7, s=2, p=3)` (`k`=kernel, `s`=stride, `p`=padding) → `MaxPool2d(2)` → `Conv2d(32, 64, k=3, s=1, p=1)`. Verify in PyTorch!

> **Solution (Solution — Ex 2):** [[CNNs & Visual Features — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

- [ ] **Ex 3 (Feature Map Peek):** Register a PyTorch forward hook (layer-output listener) on a pretrained `resnet18` layer and plot the top 16 activation channels on an image of a mug or your hand.

> **Solution (Solution — Ex 3):** [[CNNs & Visual Features — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

## 4. Key Terms Used

| Term / Symbol | Plain-English meaning |
|---|---|
| `CNN` | Convolutional Neural Network: slides small filters across an image |
| `Kernel` (`k`) | Small grid of weights (e.g., `3×3`) that detects a pattern like an edge |
| `Stride` (`s`) | How many pixels the filter jumps each step (`s=2` halves size) |
| `Padding` (`p`) | Border pixels added around an image so edges aren't shrunk away |
| `H, W` / `H_out` | Image height, width / output height after a conv layer |
| `B` / channels (`C`) | Batch size (images processed at once) / number of feature maps (`3` = RGB) |
| `Pooling` (`MaxPool2d`) | Downsamples by keeping the strongest signal inside each small window |
| `Receptive field` | Total patch of the original image that one deeper neuron can see |
| `Translation equivariance` | Shifting an object in the input shifts its detected signal by the same amount |
| `Sobel` / `Gaussian blur` | Classic edge-detecting filters / noise-smoothing filter |
| `Backbone` / transfer learning | Pretrained image encoder reused (often frozen) for a new robot task |
| `Forward hook` | PyTorch callback that grabs an intermediate layer's output during a run |

## 5. Next Module

← [[Backprop & Neural Nets (micrograd)]]  |  **Next:** [[Transformers & Attention]] — Move from convolutions to attention across images, text, and robot states.
