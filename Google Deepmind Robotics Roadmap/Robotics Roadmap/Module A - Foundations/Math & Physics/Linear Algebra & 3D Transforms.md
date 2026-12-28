# Linear Algebra & 3D Transforms (SO(3) / SE(3))

Master 4×4 transforms and Jacobians and half of robotics clicks instantly.

### Chaining Robot Frames

$$p_{\text{world}} = T_{\text{world}\leftarrow\text{torso}} \cdot T_{\text{torso}\leftarrow\text{cam}} \cdot \begin{bmatrix}p_{\text{cam}} \\ 1\end{bmatrix}$$
Adjacent subscripts cancel (`cam`↔`cam`, `torso`↔`torso`).
**Quaternions `[w, x, y, z]` vs Euler:** Euler suffers **gimbal lock**; unit quaternions never lock and support smooth SLERP.

**Read / clone:** [3Blue1Brown — Essence of Linear Algebra](https://www.youtube.com/watch?v=fNk_zzaMoSs&list=PLZHQObOWTQDPD3MizzM2xVFitgF8hE_ab) · [Modern Robotics Ch. 2–3 (Northwestern)](https://modernrobotics.northwestern.edu/nu-gm-book-resource/) · [Robotics Toolbox for Python (`RTB`)](https://github.com/petercorke/robotics-toolbox-python)

### Daily milestones

- [ ] **Day 1 (~35 min) — Vectors, Matrices & Rotations:** [3B1B — Linear Algebra](https://www.youtube.com/watch?v=fNk_zzaMoSs) Ch. 1–4. *Focus:* columns = basis landing, `A @ B` applies `B` first, `R.T @ R == I`, `det(R) == +1`. *Done:* **Ex 1** from scratch.
- [ ] **Day 2 (~40 min) — 3D, Determinants & Inverses:** 3B1B Ch. 5–7 (optional: [MIT 18.06 Lec 1](https://www.youtube.com/watch?v=J7DzL2_Na80), [18.06SC Intro](https://www.youtube.com/watch?v=YeyrH-Oc2p4)). *Focus:* `det` = `+1`/`-1`/`0`, `R.T == R⁻¹`. *Done:* invert $T^{-1} = \begin{bmatrix} R^\top & -R^\top p \\ 0 & 1 \end{bmatrix}$ on paper.
- [ ] **Day 3 (~45 min) — Eigenvectors, SE(3) & `spatialmath`:** 3B1B Ch. 14 + [MR Intro to Rigid-Body Motions](https://modernrobotics.northwestern.edu/nu-gm-book-resource/introduction-to-rigid-body-motions/) + `pip install roboticstoolbox-python`. *Focus:* $SE(3)$ chaining, ZYX gimbal lock, eigenvectors, verifying hand math with `spatialmath.SE3`. *Done:* **Ex 2–5** + start [[MR Part 1 — C-Space, Frames & FK (Ch. 2–4 + RTB)]].

### Try it

- [ ] **Ex 1 (Verify Orthogonality):** Write a NumPy function `Rz(theta)` returning a 3×3 rotation matrix. Verify `R.T @ R == I` and `det(R) == +1` for 5 random angles.

> [!check]- Solution — Ex 1
> ```python
> import numpy as np
> def Rz(theta: float) -> np.ndarray:
>     c, s = np.cos(theta), np.sin(theta)
>     return np.array([[c, -s, 0.0], [s, c, 0.0], [0.0, 0.0, 1.0]])
> rng = np.random.default_rng(42)
> for ang in rng.uniform(-np.pi, np.pi, 5):
>     R = Rz(ang)
>     assert np.allclose(R.T @ R, np.eye(3)) and np.isclose(np.linalg.det(R), 1.0)
>     print(f"theta={np.rad2deg(ang):6.1f}°  det={np.linalg.det(R):.6f}  max_err={np.max(np.abs(R.T @ R - np.eye(3))):.2e}")
> ```
> Expect `det=1.000000` and `max_err ~1e-16` (always use `np.allclose`).

- [ ] **Ex 2 (Frame Chain):** Build a 2D chain: `world → base (x=1, y=0.5, yaw=30°) → arm_tip (length=0.8, angle=45°)`. Compute the tip position using matrix multiplication and verify it visually with `matplotlib`!

> [!check]- Solution — Ex 2
> ```python
> import numpy as np, matplotlib.pyplot as plt
> def T2d(x: float, y: float, theta: float) -> np.ndarray:
>     c, s = np.cos(theta), np.sin(theta)
>     return np.array([[c, -s, x], [s, c, y], [0.0, 0.0, 1.0]])
> T_wb = T2d(1.0, 0.5, np.deg2rad(30))
> T_bt = T2d(0.0, 0.0, np.deg2rad(45)) @ T2d(0.8, 0.0, 0.0)
> p_base = (T_wb @ np.array([0.0, 0.0, 1.0]))[:2]
> p_tip = (T_wb @ T_bt @ np.array([0.0, 0.0, 1.0]))[:2]
> print("p_base:", np.round(p_base, 4))  # [1.0, 0.5]
> print("p_tip: ", np.round(p_tip, 4))   # [1.2071, 1.2727]
> assert np.allclose(p_tip, [1.0 + 0.8 * np.cos(np.deg2rad(75)), 0.5 + 0.8 * np.sin(np.deg2rad(75))])
> plt.plot([0, p_base[0], p_tip[0]], [0, p_base[1], p_tip[1]], "o-", linewidth=2)
> plt.scatter([0], [0], s=80, label="world (0,0)")
> plt.axis("equal"); plt.grid(True); plt.legend(); plt.title("2D Chain: world → base → arm_tip"); plt.show()
> ```
> `p_tip = [1.2071, 1.2727]` (global angle `30° + 45° = 75°`).

- [ ] **Ex 3 (Gimbal Lock Demo):** Rotate a vector by `(roll=0°, pitch=90°, yaw=θ)` for different values of `θ` using Euler matrices and prove that changing `roll` and `yaw` collapses into the same axis!

> [!check]- Solution — Ex 3
> ```python
> import numpy as np
> def Rx(a): c, s = np.cos(a), np.sin(a); return np.array([[1, 0, 0], [0, c, -s], [0, s, c]], float)
> def Ry(a): c, s = np.cos(a), np.sin(a); return np.array([[c, 0, s], [0, 1, 0], [-s, 0, c]], float)
> def Rz(a): c, s = np.cos(a), np.sin(a); return np.array([[c, -s, 0], [s, c, 0], [0, 0, 1]], float)
> def euler_zyx(roll, pitch, yaw): return Rz(yaw) @ Ry(pitch) @ Rx(roll)
> v = np.array([1.0, 2.0, 3.0])
> for deg in [15, 40, 75]:
>     t = np.deg2rad(deg)
>     via_yaw, via_roll = euler_zyx(0.0, np.pi / 2, t) @ v, euler_zyx(-t, np.pi / 2, 0.0) @ v
>     print(f"θ={deg:2d}°  yaw={np.round(via_yaw, 4)}  roll={np.round(via_roll, 4)}")
>     assert np.allclose(via_yaw, via_roll)
> ```
> Output (`15°/40°/75°`): `[2.3801, 2.7083, -1.0]`, `[1.0126, 3.4605, -1.0]`, `[-1.1554, 3.4154, -1.0]` — identical! At `pitch=+90°`, `yaw(+θ)` == `roll(-θ)` (1 DOF lost).

- [ ] **Ex 4 (Eigenvalues Intuition):** Plot the unit circle transformed by `[[2, 1], [1, 2]]` alongside its eigenvectors—see why eigenvectors only stretch and never rotate (which is literally how inertia tensors and PCA work).

> [!check]- Solution — Ex 4
> ```python
> import numpy as np, matplotlib.pyplot as plt
> A = np.array([[2.0, 1.0], [1.0, 2.0]])
> vals, vecs = np.linalg.eig(A)
> print("Eigenvalues:", vals, "\nEigenvectors:\n", np.round(vecs, 4))
> t = np.linspace(0, 2 * np.pi, 200)
> circle = np.vstack([np.cos(t), np.sin(t)])
> plt.plot(circle[0], circle[1], "--", label="unit circle")
> plt.plot((A @ circle)[0], (A @ circle)[1], label="A @ circle (ellipse)")
> for lam, v in zip(vals, vecs.T):
>     Av = A @ v
>     plt.quiver(0, 0, v[0], v[1], angles="xy", scale_units="xy", scale=1, color="black")
>     plt.quiver(0, 0, Av[0], Av[1], angles="xy", scale_units="xy", scale=1, color="red", alpha=0.6)
>     print(f"λ={lam:.1f}: v={np.round(v, 3)} → A@v={np.round(Av, 3)}")
> plt.axis("equal"); plt.grid(True); plt.legend(); plt.title("Eigenvectors = Principal Axes of the Ellipse"); plt.show()
> ```
> Stretches `λ=3` along `[1,1]/√2` and `λ=1` along `[-1,1]/√2` with zero rotation — same math as principal axes of inertia & PCA.

- [ ] **Ex 5 (`spatialmath` Bridge to MR Ch. 3):** Recreate **Ex 2** in 3D using `SE3` from Peter Corke's `spatialmath` (installed with `roboticstoolbox-python`), inspect `T.inv()`, and compare a smooth quaternion `interp` (SLERP) with Euler interpolation!

> [!check]- Solution — Ex 5
> ```python
> import numpy as np
> from spatialmath import SE3, UnitQuaternion
>
> T_wb = SE3.Trans(1.0, 0.5, 0.0) * SE3.Rz(30, unit="deg")
> T_bt = SE3.Rz(45, unit="deg") * SE3.Trans(0.8, 0.0, 0.0)
> T_wt = T_wb * T_bt
> print("Tip (m):", np.round(T_wt.t, 4))             # [1.2071, 1.2727, 0.0]
> assert np.allclose((T_wt * T_wt.inv()).A, np.eye(4))
>
> q0 = UnitQuaternion.RPY(0, 0, 0, unit="deg")
> q1 = UnitQuaternion.RPY(20, 89, 45, unit="deg")
> print("Mid SLERP norm:", round(q0.interp(q1, 0.5).norm(), 6))
> ```
> **Expected:** `Tip (m): [1.2071 1.2727 0.]` (exact match to Ex 2), `T * T.inv() == I`, and unit quaternion midpoint stays norm `1.0` with no gimbal lock.

---

← [[Calculus II & Differential Eqs]]  |  **Next (Module B pair):** [[Modern Robotics (Kinematics & Dynamics)]] · **Next (Module A):** [[Probability & Estimation]]
