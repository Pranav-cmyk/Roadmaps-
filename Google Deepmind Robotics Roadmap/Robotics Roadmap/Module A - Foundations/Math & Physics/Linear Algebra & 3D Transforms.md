# Linear Algebra & 3D Transforms (SO(3) / SE(3))

*1-Week Module · Module A (Math & Physics) · Goal: Chain 3D coordinate frames cleanly without stretching, mirroring, or gimbal lock*

## 1. Introduction

Linear algebra is how a robot translates positions and orientations between different frames—like turning what a wrist camera sees into coordinates its shoulder can reach. Matrix chains do the conversion, while rotation matrices and quaternions keep 3D spins smooth and distortion-free.

**How this builds toward Sim → Humanoid:** A camera sees a mug 30 cm away *from the lens*. Matrix multiplication translates that into coordinates the **shoulder** can reach:

$$p_{\text{world}} = T_{\text{world}\leftarrow\text{torso}} \cdot T_{\text{torso}\leftarrow\text{cam}} \cdot \begin{bmatrix}p_{\text{cam}} \\ 1\end{bmatrix}$$

Adjacent names cancel (`cam`↔`cam`, `torso`↔`torso`). And **quaternions** `[w, x, y, z]` (4-number rotations) avoid **gimbal lock** (where two Euler axes collapse together).

> **First time using `NumPy` or `Matplotlib`?** Skim [[NumPy & Matplotlib — Bare-Minimum Toolkit]] (~15 min) — it's just Python's matrix calculator and graph paper. No separate course needed!

**Watch:** [3Blue1Brown — Essence of Linear Algebra](https://www.youtube.com/watch?v=fNk_zzaMoSs&list=PLZHQObOWTQDPD3MizzM2xVFitgF8hE_ab) · Next step after this note: [[MR Part 1 — C-Space, Frames & FK (Ch. 2–4 + RTB)]]

---

## 2. Quickstart — Jump Straight to What We're Building

Chain two 2D transforms (`world → base → arm_tip`) in 6 lines to find where a robot's hand lands:

```python
import numpy as np
T = lambda x, y, a: np.array([[np.cos(a), -np.sin(a), x], [np.sin(a), np.cos(a), y], [0, 0, 1]])
T_wb = T(1.0, 0.5, np.deg2rad(30))
T_bt = T(0.0, 0.0, np.deg2rad(45)) @ T(0.8, 0.0, 0.0)
p_tip = (T_wb @ T_bt @ np.array([0.0, 0.0, 1.0]))[:2]
print("p_tip:", np.round(p_tip, 4))
```

**Expected output:** `p_tip: [1.2071 1.2727]` (arm automatically points at `30° + 45° = 75°`!).

---

## 3. Daily Milestones (1-Week Module)

### Day 1 (~35 min, <= 55 min video) — Vectors, Matrices & Rotations

- [x] Watch [3B1B — Ch. 1: Vectors](https://www.youtube.com/watch?v=fNk_zzaMoSs) · [Ch. 3: Linear Transformations](https://www.youtube.com/watch?v=kYB8IZa5AuE) · [Ch. 4: Matrix Multiplication as Composition](https://www.youtube.com/watch?v=XkY2DOUCWMU)
- [x] Run **Ex 1** below (`R.T @ R = I`, `det = +1`)

> **Why it matters:** Every rotation is a matrix `R`; if it isn't orthogonal (`R.T` = transpose that undoes `R`, `@` = matrix multiply, `I` = identity matrix, `det` = determinant check), rotating an arm accidentally stretches or mirrors it.

**Try it:**

- [x] **Ex 1 (Verify Orthogonality):** Write a NumPy function `Rz(theta)` returning a 3×3 rotation matrix `R`. Verify `R.T @ R == I` (`R.T` = transpose, `@` = matrix multiply, `I` = identity) and `det(R) == +1` (`det` = determinant) for 5 random angles.

> **Why a robot cares:** Proves rotating around Z never stretches or mirrors your robot link.

> **Solution (Solution — Ex 1):** [[Linear Algebra & 3D Transforms — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

---

### Day 2 (~40 min, <= 55 min video) — 3D, Determinants & Inverses

- [x] Watch 3B1B Ch. 5–7 + [Ch. 9: Dot Products and Duality](https://www.youtube.com/watch?v=LyGKycYT2v0) *(dot products power `Q·K` attention scores in Transformers later; optional deeper dive: [MIT 18.06 Lec 1](https://www.youtube.com/watch?v=J7DzL2_Na80))*
- [x] Write $T^{-1} = \begin{bmatrix} R^\top & -R^\top p \\ 0 & 1 \end{bmatrix}$ (`T⁻¹` = matrix inverse, `p` = position vector) on paper once and verify `T @ T⁻¹ == I`

> **Why it matters:** Flipping a transform (`T⁻¹`) reverses the question — from "where is the camera from the base?" to "where is the base from the camera?"

---

### Day 3 (~40 min) — Eigenvectors & Chaining Frames

- [x] Watch [3B1B — Ch. 14: Eigenvectors and Eigenvalues (~17 min)](https://www.youtube.com/watch?v=PFDu9oVAE-g)
- [ ] Play with **Ex 2–4** below
- [ ] Open [[MR Part 1 — C-Space, Frames & FK (Ch. 2–4 + RTB)]] to put this on real robots with `RTB` (Robotics Toolbox for Python)!

> **Why it matters:** Chaining `T` connects joints to cameras; gimbal lock shows why Euler angles break; eigenvectors (`v`) show a rigid link's natural spin axes.

**Try it:**

- [ ] **Ex 2 (Frame Chain):** Build a 2D chain: `world → base (x=1, y=0.5, yaw=30°) → arm_tip (length=0.8, angle=45°)`. Find the tip position with `@` (matrix multiply) and plot it!

> **Why a robot cares:** Exact same math a mobile robot arm uses to turn a joint angle into a world `(x, y)` point.

> **Solution (Solution — Ex 2):** [[Linear Algebra & 3D Transforms — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

- [ ] **Ex 3 (Gimbal Lock Demo):** Rotate a vector `v` with `pitch = 90°` and watch changing `roll` and `yaw` do the **exact same thing**.

> **Why a robot cares:** Proves why Euler angles trap robot wrists and drones — and why real stacks use rotation matrices or quaternions.

> **Solution (Solution — Ex 3):** [[Linear Algebra & 3D Transforms — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

- [ ] **Ex 4 (Eigenvalues Intuition):** Transform a circle by `[[2, 1], [1, 2]]` and plot the two arrows that **only stretch and never rotate**.

> **Why a robot cares:** Those stretch directions are the exact same math as a robot link's principal spin axes (inertia) and `PCA` (principal component analysis) on sensor data.

> **Solution (Solution — Ex 4):** [[Linear Algebra & 3D Transforms — Solutions|Open in solutions/]] *(try 30 min first, then rewrite from memory)*

---

## 4. Key Terms Used

| Term / Symbol | Plain-English meaning |
|---|---|
| `SO(3)` / `SE(3)` | Spaces of 3D rotations (`SO(3)`) and 3D poses: rotation + position (`SE(3)`) |
| `R` | 3×3 rotation matrix (spins directions without stretching or flipping) |
| `.T` / `ᵀ` | Transpose (swaps rows and columns; for rotations, undoes the spin) |
| `T` | 4×4 (or 3×3 in 2D) transform matrix (combines rotation + position) |
| `T⁻¹` | Matrix inverse (reverses a transform, e.g. camera→base to base→camera) |
| `@` | Matrix multiplication in NumPy (never use `*` for matrices) |
| `det(R)` | Determinant (checks scaling / mirror flip; `+1` = pure rotation) |
| `I` | Identity matrix ("do nothing" matrix; `np.eye(3)` in NumPy) |
| `p` | Position vector (`[x, y, z]`, plus `1` at the end for matrix transforms) |
| `[w, x, y, z]` | Quaternion (4-number 3D rotation that avoids gimbal lock) |
| `DOF` / `FK` / `RTB` | Degrees of Freedom / Forward Kinematics / Robotics Toolbox for Python |
| `λ`, `v` / `PCA` | Eigenvalue (stretch factor) & eigenvector (stretch axis) / Principal Component Analysis |

---

## 5. Next Module

← [[NumPy & Matplotlib — Bare-Minimum Toolkit]] · [[Calculus II & Differential Eqs]]  |  **Next:** [[MR Part 1 — C-Space, Frames & FK (Ch. 2–4 + RTB)]] · [[Probability & Estimation]]
