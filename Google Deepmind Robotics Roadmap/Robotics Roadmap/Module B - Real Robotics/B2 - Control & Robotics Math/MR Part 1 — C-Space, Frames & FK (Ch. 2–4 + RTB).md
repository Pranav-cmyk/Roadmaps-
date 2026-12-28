# MR Part 1 — C-Space, Frames & FK (Ch. 2–4 + RTB)

> **Intuition:** Every robot pose is just a chain of 4×4 coordinate frames. Chapters 2–4 turn "where is each joint?" into "where is the hand in 3D space?"

> [!tip] Watch the vector order mismatch (saves hours!)
> *Modern Robotics* writes twists as `[ω, v]` (angular first). Peter Corke's `RTB` / `spatialmath` writes twists and Jacobians as `[v, ω]` (linear first). Same physics, swapped halves.

### Daily milestones (4 days · ~40–50 min/day)

- [ ] **Day 1 — Ch. 2: C-Space, DOF & Constraints:** Watch [Foundations of Robot Motion](https://modernrobotics.northwestern.edu/nu-gm-book-resource/foundations-of-robot-motion/), [2.4 Constraints](https://modernrobotics.northwestern.edu/nu-gm-book-resource/2-4-configuration-and-velocity-constraints/) & [2.5 Workspace](https://modernrobotics.northwestern.edu/nu-gm-book-resource/2-5-task-space-and-workspace/). *Focus:* Grübler DOF, holonomic (position) vs nonholonomic (car can't slide sideways), task space vs workspace. *Done:* **Ex 1** (count DOF + sample a 2-link workspace).
- [ ] **Day 2 — Ch. 3A: `SO(3)`, `SE(3)` & Exponential Coordinates:** Watch [Ch. 3 Intro](https://modernrobotics.northwestern.edu/nu-gm-book-resource/introduction-to-rigid-body-motions/) (3.2–3.3.1 on the [MR Resource Page](https://modernrobotics.northwestern.edu/nu-gm-book-resource/)). *Focus:* rotation matrix = axis columns, matrix exp `e^[ω̂]θ` turns an axis-angle into a rotation, `T⁻¹` flips a frame cleanly. *Done:* **Ex 2** (`SO3.Exp` + `SE3` camera-to-world chain).
- [ ] **Day 3 — Ch. 3B: Twists & Wrenches:** Watch [3.3.2 Twists (Part 1)](https://modernrobotics.northwestern.edu/nu-gm-book-resource/3-3-2-twists-part-1-of-2/) (plus 3.3.3 & 3.4 on the [MR Page 2](https://modernrobotics.northwestern.edu/nu-gm-book-resource/page/2/)). *Focus:* a screw motion = rotate + slide along one axis; wrench = torque + force. *Done:* **Ex 3** (inspect `Puma560().twists()`).
- [ ] **Day 4 — Ch. 4: Forward Kinematics (`PoE` & `ETS`):** Watch [Ch. 4 Autoplay](https://modernrobotics.northwestern.edu/nu-gm-book-resource/chapter-4-autoplay/) ([4.1.2 Body PoE](https://modernrobotics.northwestern.edu/nu-gm-book-resource/4-1-2-product-of-exponentials-formula-in-the-end-effector-frame/)). *Focus:* `T(θ) = e^[S₁]θ₁ ··· e^[Sₙ]θₙ M` vs `RTB`'s Elementary Transform Sequence (`ET` / `ETS`). *Done:* **Ex 4** (build a 3-DOF arm + compare with `Panda.fkine`).

### Try it

- [ ] **Ex 1 (Ch. 2 — Workspace Cloud):** Count Grübler DOF for a 3R planar arm (`N=4, J=3, f=1 → 3(3)-3(3)+3 = 3`). Sample 2,000 random joint pairs of a 2R arm (`L1=0.6, L2=0.4`) with `q2 ∈ [0, 150°]` and scatter its reachable workspace.

> [!check]- Solution — Ex 1
> ```python
> import numpy as np
> import matplotlib.pyplot as plt
>
> rng = np.random.default_rng(0)
> L1, L2 = 0.6, 0.4
> q1 = rng.uniform(-np.pi / 2, np.pi / 2, 2000)
> q2 = rng.uniform(0.0, np.deg2rad(150), 2000)
> x = L1 * np.cos(q1) + L2 * np.cos(q1 + q2)
> y = L1 * np.sin(q1) + L2 * np.sin(q1 + q2)
>
> plt.scatter(x, y, s=3, alpha=0.4)
> plt.axis("equal"); plt.grid(True)
> plt.title("2R Workspace (limited joints)")
> plt.xlabel("x (m)"); plt.ylabel("y (m)")
> plt.show()
> ```
> **Expected:** A crescent-shaped cloud bounded by outer radius `1.0 m` and inner hole from the `150°` elbow limit.

- [ ] **Ex 2 (Ch. 3A — `SO3.Exp` & Frame Chaining):** Rotate a camera pose by 90° around `Z` using `SO3.Exp`, chain `T_world_torso * T_torso_cam`, and verify a point at `[0, 0, 1]` in the camera frame lands where you expect in world coordinates.

> [!check]- Solution — Ex 2
> ```python
> import numpy as np
> from spatialmath import SO3, SE3
>
> R_z90 = SO3.Exp([0, 0, np.pi / 2])
> assert np.allclose(R_z90.R, SO3.Rz(np.pi / 2).R)
>
> T_wt = SE3.Trans(0.0, 0.0, 1.0) * SE3.Rz(90, unit="deg")
> T_tc = SE3.Trans(0.2, 0.0, 0.4)
> T_wc = T_wt * T_tc
> p_cam = np.array([0.0, 0.0, 1.0])
> p_world = (T_wc * p_cam).ravel()
> print("Camera origin (world):", T_wc.t.round(3))
> print("Point in world:       ", p_world.round(3))
> ```
> **Expected:** `Camera origin: [0. 0.2 1.4]` and `Point in world: [0. 0.2 2.4]` (because the torso rotated 90° left, turning local `+x` into world `+y`).

- [ ] **Ex 3 (Ch. 3B — Inspect Real Robot Twists):** Load `Puma560` in `RTB` and print its 6 joint screw axes (`twists()`). Verify the wrist joint screws point along intersecting axes.

> [!check]- Solution — Ex 3
> ```python
> import roboticstoolbox as rtb
>
> puma = rtb.models.DH.Puma560()
> tw, T0 = puma.twists()
> for i, t in enumerate(tw):
>     print(f"J{i+1}: v={t.v.round(3)}  w={t.w.round(3)}")
> print("Home pose T0 pos:", T0.t.round(4))
> ```
> **Expected:** Prints 6 `Twist3` screws (`v`, `w` per joint) plus the zero-configuration end-effector pose `T0` (`[0.4521, -0.15, 1.1036]`).

- [ ] **Ex 4 (Ch. 4 — Build a 3-DOF Arm with `ET` & Compare to `Panda`):** Construct a 3R arm (`L1=0.3, L2=0.4, L3=0.3`) with `ET`, run `fkine([0, 0.5, -0.5])`, and also check `Panda`'s pose at `panda.qr` (plus `panda.fkine(panda.qr, end="panda_link3")` for a mid-arm link).

> [!check]- Solution — Ex 4
> ```python
> import roboticstoolbox as rtb
> from roboticstoolbox import ET, Robot
>
> e = ET.tz(0.3) * ET.Rz() * ET.Ry() * ET.tx(0.4) * ET.Ry() * ET.tx(0.3)
> arm = Robot(e, name="Simple3R")
> print(arm)
> print("3R tip:\n", arm.fkine([0.0, 0.5, -0.5]).t.round(4))
>
> panda = rtb.models.Panda()
> print("Panda qr tip:  ", panda.fkine(panda.qr).t.round(4))
> print("Panda link3:   ", panda.fkine(panda.qr, end="panda_link3").t.round(4))
> # To view in 3D locally: arm.plot([0.0, 0.5, -0.5], backend="pyplot", block=True)
> ```
> **Expected:** `Simple3R` reports 3 joints (`RRR`), `Panda qr tip` is `[0.484, 0.0, 0.4126]`, and `link3` sits at the elbow height.

---

← [[Modern Robotics (Kinematics & Dynamics)]]  |  **Next:** [[MR Part 2 — Jacobians, IK & Closed Chains (Ch. 5–7 + RTB)]]
