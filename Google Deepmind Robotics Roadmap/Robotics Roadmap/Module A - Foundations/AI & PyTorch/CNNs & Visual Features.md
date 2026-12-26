# CNNs & Visual Features (Lean Robotics Pass)

Skip training ImageNet classics from scratch. Focus on **spatial feature maps, strides, receptive fields, and pretrained vision backbones**.

### Translation Equivariance

A sliding 3×3 kernel detects the same feature (e.g., mug rim) anywhere: shift the mug 40 px right → activation shifts 40 px right. Far more sample-efficient than a flattened MLP.

**Read / clone:** [Learn PyTorch — Module 03: Computer Vision](https://www.learnpytorch.io/03_pytorch_computer_vision/)

### Daily milestones

- [ ] **Day 1 (~30 min) — Convolutions & Pooling:** [StatQuest — CNNs](https://www.youtube.com/watch?v=HGwBXDKFk9I) + [Computerphile — CNNs](https://www.youtube.com/watch?v=py5byOOHZM8). *Focus:* 3×3 kernels, weight sharing, stride/padding/pooling shrinking H×W as channels grow. *Done:* **Ex 1** plots Sobel-X, Sobel-Y, and blur on a webcam frame.
- [ ] **Day 2 (~40 min) — Shape Math & Backbones:** Lec 1 of [Stanford CS231N (Spring 2025)](https://www.youtube.com/watch?v=Edr4uZFh4EE) + backbone-freezing part of [PyTorch Transfer Learning](https://www.youtube.com/watch?v=ueLolShyFqs) + [Module 03](https://www.learnpytorch.io/03_pytorch_computer_vision/). *Focus:* $H_{\text{out}} = \lfloor (H + 2p - k)/s \rfloor + 1$ & forward hooks. *Done:* **Ex 2–3** run and highlight edges/textures.

### Try it

- [ ] **Ex 1 (Hand-Code a Filter):** Take a photo from your laptop webcam. Apply a horizontal Sobel kernel, vertical Sobel kernel, and Gaussian blur using pure NumPy/SciPy (or `cv2.filter2D`) and display all three side-by-side.

> [!check]- Solution — Ex 1
> ```python
> import cv2, numpy as np, matplotlib.pyplot as plt
> cap = cv2.VideoCapture(0)
> ok, bgr = cap.read(); cap.release()
> assert ok, "Webcam capture failed"
> gray = cv2.cvtColor(bgr, cv2.COLOR_BGR2GRAY).astype(np.float32)
> sobel_x = np.array([[-1, 0, 1], [-2, 0, 2], [-1, 0, 1]], dtype=np.float32)
> sobel_y = sobel_x.T
> gauss_3 = np.array([[1, 2, 1], [2, 4, 2], [1, 2, 1]], dtype=np.float32) / 16.0
> gx = np.abs(cv2.filter2D(gray, -1, sobel_x))
> gy = np.abs(cv2.filter2D(gray, -1, sobel_y))
> blur = cv2.filter2D(gray, -1, gauss_3)
> fig, axes = plt.subplots(1, 3, figsize=(12, 3.8))
> for ax, img, title in zip(axes, [gx, gy, blur], ["Sobel X (vertical edges)", "Sobel Y (horizontal edges)", "Gaussian Blur"]):
>     ax.imshow(img, cmap="gray"); ax.set_title(title); ax.axis("off")
> plt.tight_layout(); plt.show()
> ```
> `sobel_x` catches vertical edges, `sobel_y` horizontal edges, Gaussian blur smooths noise.

- [ ] **Ex 2 (Spatial Math Check):** For an input `(B, 3, 224, 224)`, compute output shapes after `Conv2d(3, 32, k=7, s=2, p=3)` → `MaxPool2d(2)` → `Conv2d(32, 64, k=3, s=1, p=1)`. Verify in PyTorch!

> [!check]- Solution — Ex 2
> Using $H_{\text{out}} = \lfloor (H + 2p - k) / s \rfloor + 1$: `(B, 32, 112, 112)` → `(B, 32, 56, 56)` → **`(B, 64, 56, 56)`**.
> ```python
> import torch, torch.nn as nn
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
> Output: `(4, 32, 112, 112)` → `(4, 32, 56, 56)` → `(4, 64, 56, 56)`.

- [ ] **Ex 3 (Feature Map Peek):** Register a PyTorch forward hook on a pretrained `resnet18` layer and plot the top 16 activation channels on an image of a mug or your hand.

> [!check]- Solution — Ex 3
> ```python
> import torch, torchvision.models as models, matplotlib.pyplot as plt
> model = models.resnet18(weights=models.ResNet18_Weights.DEFAULT).eval()
> feats = {}
> hook = model.layer1.register_forward_hook(lambda m, inp, out: feats.setdefault("act", out.detach()))
> img = torch.randn(1, 3, 224, 224)  # swap with normalized webcam tensor
> with torch.no_grad():
>     _ = model(img)
> hook.remove()
> act = feats["act"][0]  # (64, 56, 56)
> top16 = act.mean(dim=(1, 2)).topk(16).indices
> fig, axes = plt.subplots(4, 4, figsize=(7, 7))
> for ax, ch in zip(axes.flat, top16):
>     ax.imshow(act[ch].cpu(), cmap="viridis")
>     ax.set_title(f"ch {ch.item()}", fontsize=8); ax.axis("off")
> plt.tight_layout(); plt.show()
> ```
> `layer1` fires on edges/textures; `layer3`/`layer4` fire on object parts at `14×14`/`7×7`.

---

← [[Backprop & Neural Nets (micrograd)]]  |  **Next:** [[Transformers & Attention]] — Move from convolutions to attention across images, text, and robot states.
