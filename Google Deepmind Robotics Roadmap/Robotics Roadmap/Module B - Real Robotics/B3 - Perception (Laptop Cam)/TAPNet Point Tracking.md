# TAPNet Point Tracking (`google-deepmind/tapnet`)

> [!note] Status: **Optional Side Quest** ([[2027-2028 Master Plan]])
> Not required for Phases 0–4 pass/fail gates — explore after shipping Phase 0.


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

> **Solution (Solution — Ex 1):** [[TAPNet Point Tracking — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

---

### Day 2 (~45 min) — TAPIR & SAM 2

- [ ] Watch [SAM 2 Video Segmentation](https://www.youtube.com/watch?v=E0dErcGdyhU) *(<= 45 min)* (mask tracking in video) + run **Ex 2**.
- [ ] Focus on array shapes & coordinate order: `video [T,H,W,3]`, `query_points [N,3] (t,y,x)`, `tracks [N,T,2] (x,y)`, `occlusion [N,T]`.
- [ ] Done when **Ex 2** saves `tapir_tracks.npz`.

> **Why it matters:** Coordinate-order mismatches (`(t, y, x)` going in vs `(x, y)` coming out) are the #1 silent bug in vision code — locking down the tensor shapes now saves hours of debugging later.

**Try it:**

- [ ] **Ex 2 (Run TAPNet / TAPIR Demo):** Run the official `tapnet` Colab notebook (or local RTX 4060 `GPU` if `VRAM`, i.e., graphics-card memory, fits) on your clip, tracking 10 query points (mug handle, rim, fingertips).

> **Solution (Solution — Ex 2):** [[TAPNet Point Tracking — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

---

### Day 3 (~25 min) — Occlusion Audit

- [ ] Run **Ex 3** over your saved `tapir_tracks.npz` tracks.
- [ ] Focus on `occluded` flags and post-occlusion re-lock drift (does the dot snap back onto the handle or slide off?).
- [ ] Done when % occluded and re-lock status are logged for every point.

> **Why it matters:** A robot controller shouldn't blindly trust a guessed point while it's hidden. Checking visibility flags lets your policy wait, slow down, or re-observe when confidence drops.

**Try it:**

- [ ] **Ex 3 (Analyze Occlusion):** Check what happens during the frames the book hides the mug — did TAPNet predict `occluded=True` cleanly and re-lock (snap back onto the same spot) when the mug reappeared?

> **Solution (Solution — Ex 3):** [[TAPNet Point Tracking — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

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
