# TAPNet Point Tracking (`google-deepmind/tapnet`)

Instead of tracking coarse bounding boxes, **TAPNet** (Google DeepMind) lets you click *any single pixel* on a mug handle, cloth corner, or fingertip and track that exact 3D/2D surface point across an entire video — **even behind obstacles and occlusions!** That's gold for dexterous manipulation & learning from video.

### Why Boxes Fail on Deformable Objects

Put a cloth or rope in front of a robot. Its bounding box barely changes while its corners twist completely! **Point tracking** tells the robot *literally where each corner went* — enabling cloth folding, cable routing, and dense visual feedback.

**Read / clone:** [TAPNet (`google-deepmind/tapnet`)](https://github.com/google-deepmind/tapnet)

### Daily milestones

- [ ] **Day 1 (~40 min) — Dense Correspondence Intuition:** Skim the optical flow / vision architecture sections of [Stanford CS231N (Spring 2025)](https://www.youtube.com/watch?v=Edr4uZFh4EE) and the tracking demos in [Advanced Computer Vision with Python — 5 Projects](https://www.youtube.com/watch?v=01sAkU_NvOY).
	- **Learn specifically:** Why sparse optical flow (Lucas-Kanade) loses a point permanently after occlusion, whereas TAPNet/TAPIR compares learned feature descriptors across frames to **predict occlusion and re-identify** the point when it returns.
	- **Done when:** You record your 5-second occlusion test clip (**Ex 1**).
- [ ] **Day 2 (~45 min) — Foundation Video Trackers (TAPIR & SAM 2):** Watch [Segment Videos Using SAM 2 + Python](https://www.youtube.com/watch?v=E0dErcGdyhU) to compare mask propagation vs point tracking, then run **Ex 2**.
	- **Learn specifically:** Exact shapes of TAPIR inputs/outputs (`video: [T, H, W, 3]`, `query_points: [N, 3]` as `(t, y, x)`, `tracks: [N, T, 2]` as `(x, y)`, `occluded: [N, T]` bool/logits).
	- **Done when:** You run **Ex 2** and save an annotated video showing 10 tracked points crossing behind the book.
- [ ] **Day 3 (~25 min) — Occlusion & Re-Lock Audit:** Run the analysis script in **Ex 3** over your saved tracks.
	- **Learn specifically:** How to inspect predicted `occluded` flags and compute pixel recovery drift before vs after occlusion — essential before trusting point tracks as robot control feedback.
	- **Done when:** You complete **Ex 3** and record % frames occluded + re-lock accuracy.

### Try it

- [ ] **Ex 1 (Record a Test Clip):** Use your laptop webcam to record a 5-second video waving your hand or moving a mug **briefly behind a book** (occlusion test!).

> [!check]- Solution — Ex 1
> Save as `record_clip.py` (records 5 s at 20 FPS, `640×360` — crisp and fast for TAPIR/Colab!):
> ```python
> import time
> import cv2
>
> OUT_PATH = "occlusion_test.mp4"
> FPS, DURATION_S = 20, 5
> W, H = 640, 360
>
> cap = cv2.VideoCapture(0)
> cap.set(cv2.CAP_PROP_FRAME_WIDTH, W)
> cap.set(cv2.CAP_PROP_FRAME_HEIGHT, H)
> writer = cv2.VideoWriter(OUT_PATH, cv2.VideoWriter_fourcc(*"mp4v"), FPS, (W, H))
>
> print("Recording in 2 seconds... move your mug smoothly behind a book and back out!")
> time.sleep(2.0)
> n_frames = FPS * DURATION_S
> for i in range(n_frames):
>     ok, frame = cap.read()
>     if not ok:
>         break
>     frame = cv2.resize(frame, (W, H))
>     writer.write(frame)
>     cv2.imshow("Recording (5s)", frame)
>     cv2.waitKey(1)
>
> cap.release()
> writer.release()
> cv2.destroyAllWindows()
> print(f"Saved {OUT_PATH} ({n_frames} frames @ {FPS} FPS)")
> ```
> Run `python3 record_clip.py` and verify frame count:
> ```bash
> python3 -c "import cv2; c=cv2.VideoCapture('occlusion_test.mp4'); print('frames:', int(c.get(7)), 'shape:', int(c.get(3)), 'x', int(c.get(4)))"
> ```
> **Expected output:** `frames: 100 shape: 640 x 360`.

- [ ] **Ex 2 (Run TAPNet / TAPIR Demo):** Run the official `tapnet` Colab notebook (or local RTX 4060 GPU if VRAM fits) on your clip, tracking 10 query points (mug handle, rim, fingertips).

> [!check]- Solution — Ex 2
> ```bash
> # Option A (fastest, zero local JAX headaches): upload occlusion_test.mp4 to the
> # official TAPIR / BootsTAPIR Colab notebook linked in google-deepmind/tapnet README!
>
> # Option B (local install + script for saving tracks.npz):
> git clone https://github.com/google-deepmind/tapnet
> pip install "jax[cuda12]" mediapy opencv-python numpy
> pip install ./tapnet
> # Download checkpoint per tapnet README (e.g. bootstapir_checkpoint_v2.npy)
> ```
> Minimal local/Colab inference script `run_tapir.py`:
> ```python
> import cv2
> import numpy as np
> import jax
> from tapnet.torch import tapir_model  # PyTorch port works cleanly on LOQ RTX 4060!
> import torch
>
> # Load video -> [T, H, W, 3] uint8 RGB
> cap = cv2.VideoCapture("occlusion_test.mp4")
> frames = []
> while True:
>     ok, bgr = cap.read()
>     if not ok:
>         break
>     frames.append(cv2.cvtColor(bgr, cv2.COLOR_BGR2RGB))
> cap.release()
> video = np.stack(frames, axis=0)
> T, H, W, _ = video.shape
>
> # Pick 10 query points on frame 0 interactively or as a structured grid on your mug:
> clicked = []
> def on_click(event, x, y, flags, param):
>     if event == cv2.EVENT_LBUTTONDOWN and len(clicked) < 10:
>         clicked.append((0, y, x))  # TAPIR expects (t, y, x)!
>         print(f"Point {len(clicked)}/10: (t=0, y={y}, x={x})")
>
> cv2.imshow("Click 10 points on mug/hand", cv2.cvtColor(video[0], cv2.COLOR_RGB2BGR))
> cv2.setMouseCallback("Click 10 points on mug/hand", on_click)
> while len(clicked) < 10:
>     if cv2.waitKey(20) & 0xFF == ord("q"):
>         break
> cv2.destroyAllWindows()
> query_points = np.array(clicked, dtype=np.float32)  # [N, 3]
>
> # Run PyTorch BootsTAPIR (checkpoint from google-deepmind/tapnet releases)
> device = "cuda" if torch.cuda.is_available() else "cpu"
> model = tapir_model.TAPIR(pyramid_level=1, use_casual_conv=False).to(device)
> model.load_state_dict(torch.load("bootstapir_checkpoint_v2.pt", map_location=device))
> model.eval()
>
> with torch.no_grad():
>     vid_t = torch.from_numpy(video).to(device).float()[None] / 127.5 - 1.0  # [1, T, H, W, 3]
>     qp_t = torch.from_numpy(query_points).to(device)[None]
>     out = model(vid_t, qp_t)
>     tracks = out["tracks"][0].cpu().numpy()                 # [N, T, 2] as (x, y)
>     occ_logits = out["occlusion"][0].cpu().numpy()          # [N, T]
>     exp_dist = out["expected_dist"][0].cpu().numpy()        # [N, T]
>     visibles = (1 - torch.sigmoid(torch.from_numpy(occ_logits)).numpy()) * (
>         1 - torch.sigmoid(torch.from_numpy(exp_dist)).numpy()
>     ) > 0.5
>
> np.savez("tapir_tracks.npz", tracks=tracks, visibles=visibles, query_points=query_points)
> print("Saved tapir_tracks.npz | tracks shape:", tracks.shape, "visibles shape:", visibles.shape)
> ```
> **Key gotcha:** `query_points` is ordered **`(t, y, x)`** while output `tracks` is ordered **`(x, y)`** — swapping `x` and `y` is the #1 bug when rendering overlays!

- [ ] **Ex 3 (Analyze Occlusion):** Check what happens during the frames the book hides the mug — did TAPNet predict `occluded=True` cleanly and re-lock when the mug reappeared?

> [!check]- Solution — Ex 3
> Save as `analyze_occlusion.py` to inspect visibility dips, render color-coded overlays, and verify re-lock:
> ```python
> import cv2
> import numpy as np
>
> data = np.load("tapir_tracks.npz")
> tracks = data["tracks"]       # [N, T, 2] (x, y)
> visibles = data["visibles"]   # [N, T] bool (True = visible, False = occluded)
> N, T, _ = tracks.shape
>
> print(f"Analyzed {N} points across {T} frames:")
> for i in range(N):
>     occ_frames = np.where(~visibles[i])[0]
>     pct_occ = 100.0 * len(occ_frames) / T
>     if len(occ_frames) > 0:
>         f_start, f_end = occ_frames[0], occ_frames[-1]
>         # Check if point re-appeared cleanly after occlusion gap
>         relocked = bool(visibles[i, min(f_end + 1, T - 1):].any())
>         print(f"  pt {i:2d}: occluded {pct_occ:5.1f}%  gap=[{f_start}..{f_end}]  re-locked={relocked}")
>     else:
>         print(f"  pt {i:2d}: occluded   0.0%  (never hidden)")
>
> # Render green=visible, red X=occluded onto occlusion_overlay.mp4
> cap = cv2.VideoCapture("occlusion_test.mp4")
> fps = cap.get(cv2.CAP_PROP_FPS) or 20
> w, h = int(cap.get(3)), int(cap.get(4))
> writer = cv2.VideoWriter("occlusion_overlay.mp4", cv2.VideoWriter_fourcc(*"mp4v"), fps, (w, h))
>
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
>
> cap.release()
> writer.release()
> print("Saved occlusion_overlay.mp4 — scrub frame-by-frame to verify re-lock!")
> ```
> **Expected result:** Dots turn into red crosses **right as the book crosses the mug**, then snap straight back to solid green dots on the exact same handle/rim pixels once the mug reappears! Note any drift on featureless white mug walls (textureless surfaces confuse every point tracker).

---

← [[YOLO Real-Time Detection]]  |  **Next:** [[Vision Foundation Models & Depth]] — Lift 2D pixels into metric 3D targets with vision foundation models and depth.
