# CNNs & Visual Features (Lean Robotics Pass)

You don't need to train VGGNet, GoogleNet, and SqueezeNet on ImageNet from scratch. What robotics engineers actually need: how **spatial feature maps, strides, receptive fields, and pretrained vision backbones** extract actionable geometry from camera pixels.

### Translation Equivariance

A 3×3 convolution kernel sliding across an image acts like a tiny flashlight searching for the same pattern (say, the rim of a coffee mug) everywhere in the image. Shift the mug 40 pixels right → the activation map shifts 40 pixels right — dramatically more sample-efficient than a flattened MLP!

**Read / clone:** [Learn PyTorch — Module 03: Computer Vision](https://www.learnpytorch.io/03_pytorch_computer_vision/)

### Watch & learn

1. **Fast Visual Intuition:** Start with [StatQuest — Image Classification with CNNs](https://www.youtube.com/watch?v=HGwBXDKFk9I) and [Computerphile — CNNs Explained](https://www.youtube.com/watch?v=py5byOOHZM8) so kernels, pooling, and feature maps click in under 30 minutes.
2. **Full University Course:** Follow [Stanford CS231N: Deep Learning for Computer Vision (Spring 2025)](https://www.youtube.com/watch?v=Edr4uZFh4EE) for the complete CNN → ViT → CLIP → Diffusion progression.
3. **PyTorch Transfer Learning:** Watch [PyTorch Transfer Learning — Daniel Bourke](https://www.youtube.com/watch?v=ueLolShyFqs) to fine-tune pretrained vision backbones on your own images.

### Try it

- [ ] **Ex 1 (Hand-Code a Filter):** Take a photo from your laptop webcam. Apply a horizontal Sobel kernel, vertical Sobel kernel, and Gaussian blur using pure NumPy/SciPy (or `cv2.filter2D`) and display all three side-by-side.
- [ ] **Ex 2 (Spatial Math Check):** For an input `(B, 3, 224, 224)`, compute output shapes after `Conv2d(3, 32, k=7, s=2, p=3)` → `MaxPool2d(2)` → `Conv2d(32, 64, k=3, s=1, p=1)`. Verify in PyTorch!
- [ ] **Ex 3 (Feature Map Peek):** Register a PyTorch forward hook on a pretrained `resnet18` layer and plot the top 16 activation channels on an image of a mug or your hand.

---

← [[Backprop & Neural Nets (micrograd)]]  |  **Next:** [[Transformers & Attention]] — Move from convolutions to attention across images, text, and robot states.
