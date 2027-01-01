# TAPNet Point Tracking (`google-deepmind/tapnet`)

*1-Week Module · Module B3 (Perception — Laptop Cam) · Goal: Track surface points across occlusions and audit re-lock accuracy with TAPIR*

## 1. Introduction

**TAPNet** (from DeepMind) tracks *any clicked pixel* — like a mug handle, cloth corner, or fingertip — through every frame of a video, **even if it hides behind something and comes back**.

**How this builds toward Sim → Humanoid:** For cloth or rope (soft, bendy **deformable objects**), a bounding box barely moves while corners twist completely. **Point tracking** outputs exact per-corner trajectories and occlusion flags for folding, cable routing, and visual feedback — giving humanoid policies fine-grained tracking beyond coarse boxes.

**Read / clone:** [TAPNet (`google-deepmind/tapnet`)](https://github.com/google-deepmind/tapnet)

---

## 2. Quickstart — Jump Straight to What We're Building

Sanity-check your occlusion test clip dimensions (`100` frames at `640×360`) before feeding it to TAPIR:

```bash
python3 -c "import cv2; c=cv2.VideoCapture('occlusion_test.mp4'); print('frames:', int(c.get(7)), 'shape:', int(c.get(3)), 'x', int(c.get(4)))"
```

**Expected output:** `frames: 100 shape: 640 x 360`

---

## 3. Daily Milestones (1-Week Module)

### Day 1 (~40 min) — Dense Correspondence

- [ ] Skim optical flow (frame-to-frame pixel motion) in [CS231N (Spring 2025)](https://www.youtube.com/watch?v=Edr4uZFh4EE) *(Part 1, <= 20 min)* & tracking in [OpenCV 5 Projects](https://www.youtube.com/watch?v=01sAkU_NvOY) *(Part 1, <= 20 min)*.
- [ ] Focus on why classic `Lucas-Kanade` drops a point during occlusion (getting blocked), while `TAPNet`/`TAPIR` re-identify it using learned visual features.
- [ ] Done when **Ex 1** records a 5 s occlusion test clip.

> **Why it matters:** Real robot workspaces are messy — arms, cups, and hands constantly block each other. Knowing why classic trackers fail makes the power of learned point tracking click immediately.

**Try it:**

- [ ] **Ex 1 (Record a Test Clip):** Use your laptop webcam to record a 5-second video waving your hand or moving a mug **briefly behind a book** (an **occlusion** test where the object gets blocked from view!).

> [!check]- Solution — Ex 1
> `record_clip.py` (5 s @ 20 FPS, `640×360`):
> ```python
> import time
> import cv2
>
> OUT_PATH, FPS, DURATION_S, W, H = "occlusion_test.mp4", 20, 5, 640, 360
> cap = cv2.VideoCapture(0)
> cap.set(cv2.CAP_PROP_FRAME_WIDTH, W)
> cap.set(cv2.CAP_PROP_FRAME_HEIGHT, H)
> writer = cv2.VideoWriter(OUT_PATH, cv2.VideoWriter_fourcc(*"mp4v"), FPS, (W, H))
> print("Recording in 2s — move mug behind a book and back out.")
> time.sleep(2.0)
> n_frames = FPS * DURATION_S
> for _ in range(n_frames):
>     ok, frame = cap.read()
>     if not ok:
>         break
>     frame = cv2.resize(frame, (W, H))
>     writer.write(frame)
>     cv2.imshow("Recording (5s)", frame)
>     cv2.waitKey(1)
> cap.release()
> writer.release()
> cv2.destroyAllWindows()
> print(f"Saved {OUT_PATH} ({n_frames} frames)")
> ```
> Verify:
> ```bash
> python3 -c "import cv2; c=cv2.VideoCapture('occlusion_test.mp4'); print('frames:', int(c.get(7)), 'shape:', int(c.get(3)), 'x', int(c.get(4)))"
> ```
> **Expected:** `frames: 100 shape: 640 x 360`.

---

### Day 2 (~45 min) — TAPIR & SAM 2

- [ ] Watch [SAM 2 Video Segmentation](https://www.youtube.com/watch?v=E0dErcGdyhU) *(<= 45 min)* (mask tracking in video) + run **Ex 2**.
- [ ] Focus on array shapes & coordinate order: `video [T,H,W,3]`, `query_points [N,3] (t,y,x)`, `tracks [N,T,2] (x,y)`, `occlusion [N,T]`.
- [ ] Done when **Ex 2** saves `tapir_tracks.npz`.

> **Why it matters:** Coordinate-order mismatches (`(t, y, x)` going in vs `(x, y)` coming out) are the #1 silent bug in vision code — locking down the tensor shapes now saves hours of debugging later.

**Try it:**

- [ ] **Ex 2 (Run TAPNet / TAPIR Demo):** Run the official `tapnet` Colab notebook (or local RTX 4060 `GPU` if `VRAM`, i.e., graphics-card memory, fits) on your clip, tracking 10 query points (mug handle, rim, fingertips).

> [!check]- Solution — Ex 2
> Fastest: upload `occlusion_test.mp4` to the official Colab linked in `google-deepmind/tapnet`. Local PyTorch port:
> ```bash
> git clone https://github.com/google-deepmind/tapnet
> pip install "jax[cuda12]" mediapy opencv-python numpy ./tapnet
> # Download bootstapir_checkpoint_v2.pt per repo releases
> ```
> `run_tapir.py`:
> ```python
> import cv2
> import numpy as np
> import torch
> from tapnet.torch import tapir_model
>
> cap, frames = cv2.VideoCapture("occlusion_test.mp4"), []
> while True:
>     ok, bgr = cap.read()
>     if not ok:
>         break
>     frames.append(cv2.cvtColor(bgr, cv2.COLOR_BGR2RGB))
> cap.release()
> video = np.stack(frames, axis=0)
>
> clicked = []
> def on_click(event, x, y, flags, param):
>     if event == cv2.EVENT_LBUTTONDOWN and len(clicked) < 10:
>         clicked.append((0, y, x))  # (t, y, x)
>         print(f"pt {len(clicked)}/10: y={y}, x={x}")
>
> cv2.imshow("Click 10 points", cv2.cvtColor(video[0], cv2.COLOR_RGB2BGR))
> cv2.setMouseCallback("Click 10 points", on_click)
> while len(clicked) < 10:
>     if cv2.waitKey(20) & 0xFF == ord("q"):
>         break
> cv2.destroyAllWindows()
> query_points = np.array(clicked, dtype=np.float32)
>
> device = "cuda" if torch.cuda.is_available() else "cpu"
> model = tapir_model.TAPIR(pyramid_level=1, use_casual_conv=False).to(device)
> model.load_state_dict(torch.load("bootstapir_checkpoint_v2.pt", map_location=device))
> model.eval()
>
> with torch.no_grad():
>     out = model(
>         torch.from_numpy(video).to(device).float()[None] / 127.5 - 1.0,
>         torch.from_numpy(query_points).to(device)[None],
>     )
>     tracks = out["tracks"][0].cpu().numpy()  # (x, y)
>     occ_logits = out["occlusion"][0].cpu().numpy()
>     exp_dist = out["expected_dist"][0].cpu().numpy()
>     visibles = (1 - torch.sigmoid(torch.from_numpy(occ_logits)).numpy()) * (
>         1 - torch.sigmoid(torch.from_numpy(exp_dist)).numpy()
>     ) > 0.5
>
> np.savez("tapir_tracks.npz", tracks=tracks, visibles=visibles, query_points=query_points)
> print("Saved tapir_tracks.npz:", tracks.shape, visibles.shape)
> ```
> **Gotcha:** Inputs are **`(t, y, x)`**, outputs are **`(x, y)`**.

---

### Day 3 (~25 min) — Occlusion Audit

- [ ] Run **Ex 3** over your saved `tapir_tracks.npz` tracks.
- [ ] Focus on `occluded` flags and post-occlusion re-lock drift (does the dot snap back onto the handle or slide off?).
- [ ] Done when % occluded and re-lock status are logged for every point.

> **Why it matters:** A robot controller shouldn't blindly trust a guessed point while it's hidden. Checking visibility flags lets your policy wait, slow down, or re-observe when confidence drops.

**Try it:**

- [ ] **Ex 3 (Analyze Occlusion):** Check what happens during the frames the book hides the mug — did TAPNet predict `occluded=True` cleanly and re-lock (snap back onto the same spot) when the mug reappeared?

> [!check]- Solution — Ex 3
> `analyze_occlusion.py`:
> ```python
> import cv2
> import numpy as np
>
> data = np.load("tapir_tracks.npz")
> tracks, visibles = data["tracks"], data["visibles"]
> N, T, _ = tracks.shape
> for i in range(N):
>     occ = np.where(~visibles[i])[0]
>     pct = 100.0 * len(occ) / T
>     if len(occ) > 0:
>         relocked = bool(visibles[i, min(occ[-1] + 1, T - 1):].any())
>         print(f"pt {i:2d}: occ={pct:5.1f}%  gap=[{occ[0]}..{occ[-1]}]  re-locked={relocked}")
>     else:
>         print(f"pt {i:2d}: occ=  0.0%")
>
> cap = cv2.VideoCapture("occlusion_test.mp4")
> fps, w, h = cap.get(cv2.CAP_PROP_FPS) or 20, int(cap.get(3)), int(cap.get(4))
> writer = cv2.VideoWriter("occlusion_overlay.mp4", cv2.VideoWriter_fourcc(*"mp4v"), fps, (w, h))
> for t in range(T):
>     ok, frame = cap.read()
>     if not ok:
>         break
>     for i in range(N):
>         x, y = int(round(tracks[i, t, 0])), int(round(tracks[i, t, 1]))
>         if 0 <= x < w and 0 <= y < h:
>             if visibles[i, t]:
>                 cv2.circle(frame, (x, y), 5, (0, 255, 0), -1)
>             else:
>                 cv2.drawMarker(frame, (x, y), (0, 0, 255), cv2.MARKER_TILTED_CROSS, 10, 2)
>     writer.write(frame)
> cap.release()
> writer.release()
> print("Saved occlusion_overlay.mp4")
> ```
> **Expected:** Red X while hidden, snaps back to green dot on handle/rim once visible (expect minor drift on textureless surfaces).

---

## 4. Key Terms Used

| Term / Symbol | Plain-English meaning |
|---|---|
| `TAPNet` / `TAPIR` | DeepMind's "Track Any Point" neural networks (`TAPIR` is a faster, sharper upgraded version; `BootsTAPIR` is self-supervised) |
| `Deformable object` | Soft or bendy thing like cloth, rope, or cables whose shape changes as you move it |
| `Bounding box` | Simple rectangle around an object — hides rotation, twisting, and corner movement |
| `Occlusion` | When an object or pixel is temporarily blocked from the camera's view (e.g., behind a book) |
| `Dense correspondence` | Matching the same physical point across different video frames |
| `Optical flow` | Classic method that estimates how every pixel moved between two back-to-back frames |
| `Lucas-Kanade` | Classic optical-flow tracker that works for tiny moves but loses the point once it gets blocked |
| `SAM 2` | Segment Anything Model 2 — Meta's model that tracks object masks (exact pixel outlines) across video |
| `Query point` | A starting pixel you click and tell the model to follow |
| `video [T,H,W,3]` | Video array shape: `T` frames, height `H`, width `W`, `3` color channels (`RGB`) |
| `query_points [N,3]` | Array of `N` points to track, ordered **`(t, y, x)`** = `(frame_time, row, column)` |
| `tracks [N,T,2]` | Output trajectories for `N` points across `T` frames, ordered **`(x, y)`** = `(column, row)` |
| `occlusion [N,T]` | Per-point, per-frame raw score saying whether that point is currently hidden |
| `Logit` / `sigmoid` | Raw neural-net score (`logit`) squashed by `sigmoid` into a `0–1` probability |
| `expected_dist` | Model's predicted pixel error distance — combined with `occlusion` to decide visibility |
| `Re-lock` / `drift` | Snapping back onto the right spot after being hidden (`re-lock`), vs slowly sliding off target (`drift`) |
| `FPS` | Frames Per Second — how many video frames are captured or processed each second |
| `GPU` / `CUDA` | Graphics chip (`GPU`) and NVIDIA's compute platform (`CUDA`) used to run deep neural nets fast |
| `VRAM` | Video RAM — memory inside your GPU (RTX 4060 laptop has 8 GB) |
| `BGR` vs `RGB` | Blue-Green-Red (OpenCV default) vs Red-Green-Blue (expected by PyTorch/TAPIR) |
| `.npz` | NumPy compressed file storing multiple arrays (`tracks`, `visibles`, `query_points`) together |

---

## 5. Next Module

← [[YOLO Real-Time Detection]]  |  **Next:** [[Vision Foundation Models & Depth]] — Lift 2D pixels into metric 3D targets with vision foundation models and depth.
