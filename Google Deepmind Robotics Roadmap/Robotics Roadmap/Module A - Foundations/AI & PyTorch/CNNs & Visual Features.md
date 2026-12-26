# CNNs & Visual Features (Lean Robotics Pass)

You don't need to train VGGNet, GoogleNet, and SqueezeNet on ImageNet from scratch. What robotics engineers actually need: how **spatial feature maps, strides, receptive fields, and pretrained vision backbones** extract actionable geometry from camera pixels.

### Translation Equivariance

A 3×3 convolution kernel sliding across an image acts like a tiny flashlight searching for the same pattern (say, the rim of a coffee mug) everywhere in the image. Shift the mug 40 pixels right → the activation map shifts 40 pixels right — dramatically more sample-efficient than a flattened MLP!

**Read / clone:** [Learn PyTorch — Module 03: Computer Vision](https://www.learnpytorch.io/03_pytorch_computer_vision/)

### Daily milestones

- [ ] **Day 1 (~30 min) — Convolutions & Pooling Intuition:** Watch [StatQuest — Image Classification with CNNs](https://www.youtube.com/watch?v=HGwBXDKFk9I) and [Computerphile — CNNs Explained](https://www.youtube.com/watch?v=py5byOOHZM8).
	- **Learn specifically:** Sliding 3×3 kernels, why weight sharing gives translation equivariance, and how stride/padding/pooling shrink spatial height & width while channels grow.
	- **Done when:** **Ex 1** displays Sobel-X, Sobel-Y, and Gaussian blur side-by-side on your own webcam frame.
- [ ] **Day 2 (~40 min) — Spatial Shape Math & Pretrained Backbones:** Watch the CNN architecture overview from [Stanford CS231N: Deep Learning for Computer Vision (Spring 2025)](https://www.youtube.com/watch?v=Edr4uZFh4EE) (first lecture) + the backbone-freezing segment of [PyTorch Transfer Learning — Daniel Bourke](https://www.youtube.com/watch?v=ueLolShyFqs) alongside [Learn PyTorch — Module 03: Computer Vision](https://www.learnpytorch.io/03_pytorch_computer_vision/).
	- **Learn specifically:** The output formula $H_{\text{out}} = \lfloor (H + 2p - k)/s \rfloor + 1$, and how PyTorch forward hooks let you inspect what a pretrained robot vision backbone actually "sees".
	- **Done when:** **Ex 2 and Ex 3** run cleanly and show edge/texture feature maps lighting up around a mug or your hand.

### Try it

- [ ] **Ex 1 (Hand-Code a Filter):** Take a photo from your laptop webcam. Apply a horizontal Sobel kernel, vertical Sobel kernel, and Gaussian blur using pure NumPy/SciPy (or `cv2.filter2D`) and display all three side-by-side.

> [!check]- Solution — Ex 1
> ```python
> import cv2, numpy as np
> import matplotlib.pyplot as plt
>
> cap = cv2.VideoCapture(0)
> ok, bgr = cap.read(); cap.release()
> assert ok, "Webcam capture failed"
> gray = cv2.cvtColor(bgr, cv2.COLOR_BGR2GRAY).astype(np.float32)
>
> sobel_x = np.array([[-1, 0, 1], [-2, 0, 2], [-1, 0, 1]], dtype=np.float32)
> sobel_y = sobel_x.T
> gauss_3 = np.array([[1, 2, 1], [2, 4, 2], [1, 2, 1]], dtype=np.float32) / 16.0
>
> gx = np.abs(cv2.filter2D(gray, -1, sobel_x))
> gy = np.abs(cv2.filter2D(gray, -1, sobel_y))
> blur = cv2.filter2D(gray, -1, gauss_3)
>
> fig, axes = plt.subplots(1, 3, figsize=(12, 3.8))
> for ax, img, title in zip(axes, [gx, gy, blur], ["Sobel X (vertical edges)", "Sobel Y (horizontal edges)", "Gaussian Blur"]):
>     ax.imshow(img, cmap="gray"); ax.set_title(title); ax.axis("off")
> plt.tight_layout(); plt.show()
> ```
> **What to notice:** `sobel_x` lights up **vertical** edges (left/right sides of a mug or door), `sobel_y` lights up **horizontal** edges (rim/table), and Gaussian blur averages noise prior to edge detection.

- [ ] **Ex 2 (Spatial Math Check):** For an input `(B, 3, 224, 224)`, compute output shapes after `Conv2d(3, 32, k=7, s=2, p=3)` → `MaxPool2d(2)` → `Conv2d(32, 64, k=3, s=1, p=1)`. Verify in PyTorch!

> [!check]- Solution — Ex 2
> Hand math using $H_{\text{out}} = \lfloor (H + 2p - k) / s \rfloor + 1$:
> 1. `Conv2d(3, 32, k=7, s=2, p=3)`: $\lfloor (224 + 6 - 7)/2 \rfloor + 1 = \lfloor 223/2 \rfloor + 1 = \mathbf{112}$ → **`(B, 32, 112, 112)`**
> 2. `MaxPool2d(2)` (`k=2, s=2, p=0`): $\lfloor (112 - 2)/2 \rfloor + 1 = \mathbf{56}$ → **`(B, 32, 56, 56)`**
> 3. `Conv2d(32, 64, k=3, s=1, p=1)`: $\lfloor (56 + 2 - 3)/1 \rfloor + 1 = \mathbf{56}$ → **`(B, 64, 56, 56)`**
>
> ```python
> import torch, torch.nn as nn
>
> x = torch.randn(4, 3, 224, 224)
> net = nn.Sequential(
>     nn.Conv2d(3, 32, kernel_size=7, stride=2, padding=3),
>     nn.MaxPool2d(2),
>     nn.Conv2d(32, 64, kernel_size=3, stride=1, padding=1),
> )
> for layer in net:
>     x = layer(x)
>     print(layer.__class__.__name__, "->", tuple(x.shape))
> ```
> **Verified output:** `(4, 32, 112, 112)` → `(4, 32, 56, 56)` → **`(4, 64, 56, 56)`**.

- [ ] **Ex 3 (Feature Map Peek):** Register a PyTorch forward hook on a pretrained `resnet18` layer and plot the top 16 activation channels on an image of a mug or your hand.

> [!check]- Solution — Ex 3
> ```python
> import torch
> import torchvision.models as models
> import matplotlib.pyplot as plt
>
> model = models.resnet18(weights=models.ResNet18_Weights.DEFAULT).eval()
> feats = {}
> hook = model.layer1.register_forward_hook(lambda m, inp, out: feats.setdefault("act", out.detach()))
>
> # Replace with a preprocessed webcam image (shape 1, 3, 224, 224, normalized):
> # img = preprocess(pil_img).unsqueeze(0)
> img = torch.randn(1, 3, 224, 224)  # smoke test shape/hook first
> with torch.no_grad():
>     _ = model(img)
> hook.remove()
>
> act = feats["act"][0]  # shape: (64, 56, 56)
> top16 = act.mean(dim=(1, 2)).topk(16).indices
> fig, axes = plt.subplots(4, 4, figsize=(7, 7))
> for ax, ch in zip(axes.flat, top16):
>     ax.imshow(act[ch].cpu(), cmap="viridis")
>     ax.set_title(f"ch {ch.item()}", fontsize=8); ax.axis("off")
> plt.tight_layout(); plt.show()
> ```
> Early layers (`layer1`) highlight oriented edges, rims, and textures — deeper layers (`layer3`/`layer4`) fire on whole object parts (handles, fingers) at lower spatial resolution (`14×14`, `7×7`).

---

← [[Backprop & Neural Nets (micrograd)]]  |  **Next:** [[Transformers & Attention]] — Move from convolutions to attention across images, text, and robot states.
