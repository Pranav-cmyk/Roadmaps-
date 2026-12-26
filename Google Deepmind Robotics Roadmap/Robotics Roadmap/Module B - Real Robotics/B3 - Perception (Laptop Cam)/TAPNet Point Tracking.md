# TAPNet Point Tracking (`google-deepmind/tapnet`)

**TAPNet** (DeepMind) tracks *any clicked pixel* (mug handle, cloth corner, fingertip) across video — **even through occlusions**.

### Why Boxes Fail on Deformable Objects

For cloth or rope, a bounding box barely moves while corners twist completely. **Point tracking** outputs exact per-corner trajectories for folding, cable routing, and visual feedback.

**Read / clone:** [TAPNet (`google-deepmind/tapnet`)](https://github.com/google-deepmind/tapnet)

### Daily milestones

- [ ] **Day 1 (~40 min) — Dense Correspondence:** Skim optical flow in [CS231N (Spring 2025)](https://www.youtube.com/watch?v=Edr4uZFh4EE) & tracking in [OpenCV 5 Projects](https://www.youtube.com/watch?v=01sAkU_NvOY). *Focus:* why Lucas-Kanade drops on occlusion while TAPNet/TAPIR re-identifies via learned features. *Done:* **Ex 1** 5 s occlusion clip recorded.
- [ ] **Day 2 (~45 min) — TAPIR & SAM 2:** [SAM 2 Video Segmentation](https://www.youtube.com/watch?v=E0dErcGdyhU) + **Ex 2**. *Focus:* `video [T,H,W,3]`, `query_points [N,3] (t,y,x)`, `tracks [N,T,2] (x,y)`, `occlusion [N,T]`. *Done:* **Ex 2** saves `tapir_tracks.npz`.
- [ ] **Day 3 (~25 min) — Occlusion Audit:** Run **Ex 3** over saved tracks. *Focus:* `occluded` flags & post-occlusion re-lock drift. *Done:* % occluded + re-lock status logged.

### Try it

- [ ] **Ex 1 (Record a Test Clip):** Use your laptop webcam to record a 5-second video waving your hand or moving a mug **briefly behind a book** (occlusion test!).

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

- [ ] **Ex 2 (Run TAPNet / TAPIR Demo):** Run the official `tapnet` Colab notebook (or local RTX 4060 GPU if VRAM fits) on your clip, tracking 10 query points (mug handle, rim, fingertips).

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

- [ ] **Ex 3 (Analyze Occlusion):** Check what happens during the frames the book hides the mug — did TAPNet predict `occluded=True` cleanly and re-lock when the mug reappeared?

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

← [[YOLO Real-Time Detection]]  |  **Next:** [[Vision Foundation Models & Depth]] — Lift 2D pixels into metric 3D targets with vision foundation models and depth.
