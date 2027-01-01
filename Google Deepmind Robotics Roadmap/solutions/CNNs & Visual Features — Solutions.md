# CNNs & Visual Features — Solutions
*Back to note: [[CNNs & Visual Features]] · Rule: spend 30 min first, then close this file and rewrite from memory.*

## Solution — Ex 1

> [!check]- Solution — Ex 1
> ```python
> import cv2, numpy as np, matplotlib.pyplot as plt
> cap = cv2.VideoCapture(0)
> ok, bgr = cap.read(); cap.release()
> assert ok, "Webcam capture failed"
> gray = cv2.cvtColor(bgr, cv2.COLOR_BGR2GRAY).astype(np.float32)
> sobel_x = np.array([[-1, 0, 1], [-2, 0, 2], [-1, 0, 1]], dtype=np.float32)  # vertical-edge filter
> sobel_y = sobel_x.T  # horizontal-edge filter
> gauss_3 = np.array([[1, 2, 1], [2, 4, 2], [1, 2, 1]], dtype=np.float32) / 16.0  # smoothing filter
> gx = np.abs(cv2.filter2D(gray, -1, sobel_x))
> gy = np.abs(cv2.filter2D(gray, -1, sobel_y))
> blur = cv2.filter2D(gray, -1, gauss_3)
> fig, axes = plt.subplots(1, 3, figsize=(12, 3.8))
> for ax, img, title in zip(axes, [gx, gy, blur], ["Sobel X (vertical edges)", "Sobel Y (horizontal edges)", "Gaussian Blur"]):
>     ax.imshow(img, cmap="gray"); ax.set_title(title); ax.axis("off")
> plt.tight_layout(); plt.show()
> ```
> `sobel_x` catches vertical edges, `sobel_y` horizontal edges, Gaussian blur smooths noise.


## Solution — Ex 2

> [!check]- Solution — Ex 2
> Using $H_{\text{out}} = \lfloor (H + 2p - k) / s \rfloor + 1$: `(B, 32, 112, 112)` → `(B, 32, 56, 56)` → **`(B, 64, 56, 56)`**.
> ```python
> import torch, torch.nn as nn
> x = torch.randn(4, 3, 224, 224)  # (B=4, C=3, H=224, W=224)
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


## Solution — Ex 3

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
> act = feats["act"][0]  # (64, 56, 56) -> 64 feature maps
> top16 = act.mean(dim=(1, 2)).topk(16).indices
> fig, axes = plt.subplots(4, 4, figsize=(7, 7))
> for ax, ch in zip(axes.flat, top16):
>     ax.imshow(act[ch].cpu(), cmap="viridis")
>     ax.set_title(f"ch {ch.item()}", fontsize=8); ax.axis("off")
> plt.tight_layout(); plt.show()
> ```
> `layer1` fires on edges/textures; `layer3`/`layer4` fire on object parts at `14×14`/`7×7`.

