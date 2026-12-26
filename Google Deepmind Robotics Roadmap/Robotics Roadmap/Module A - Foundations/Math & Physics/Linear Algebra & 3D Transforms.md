# Linear Algebra & 3D Transforms (SO(3) / SE(3))

In robotics, *everything* is coordinate frames: "Where is the cup in the **camera** frame → converted to **head** frame → converted to **torso** frame → converted to **right gripper** frame?" If you master 4×4 transforms and Jacobians, 50% of robotics clicks instantly.

### Chaining Robot Frames

Suppose the camera sees a mug at $p_{\text{cam}} = [0.2, 0.0, 0.5]^\top$, and you have homogeneous 4×4 transforms $T_{\text{world}\leftarrow\text{torso}}$ and $T_{\text{torso}\leftarrow\text{cam}}$.
$$p_{\text{world}} = T_{\text{world}\leftarrow\text{torso}} \cdot T_{\text{torso}\leftarrow\text{cam}} \cdot \begin{bmatrix}p_{\text{cam}} \\ 1\end{bmatrix}$$
Notice the **chain rule of subscripts**: `cam` cancels `cam`, `torso` cancels `torso`, leaving `world`!

**Why quaternions beat Euler angles:** Euler angles suffer **gimbal lock** (two axes align and lose a degree of freedom). Unit quaternions `[w, x, y, z]` (used everywhere in MuJoCo, Unity, ROS 2) never lock and interpolate smoothly with SLERP.

**Read / clone:** [3Blue1Brown — Essence of Linear Algebra](https://www.youtube.com/watch?v=fNk_zzaMoSs&list=PLZHQObOWTQDPD3MizzM2xVFitgF8hE_ab) · [Modern Robotics (Lynch & Park, Ch. 3 — Rigid Body Motions)](https://hades.mech.northwestern.edu/index.php/Modern_Robotics) · [Robotics Toolbox for Python](https://github.com/petercorke/robotics-toolbox-python)

### Daily milestones

- [ ] **Day 1 (~35 min) — Vectors, Matrices & Rotations:** Watch [Essence of Linear Algebra — 3Blue1Brown](https://www.youtube.com/watch?v=fNk_zzaMoSs) Ch. 1–4 (*Vectors*, *Linear combinations/span*, *Matrices as transformations*, *Matrix multiplication*).
	- **Learn specifically:** Why matrix columns are where basis vectors $\hat{i}, \hat{j}$ land; why `A @ B` applies `B` *first*, then `A`; why rotation matrices preserve lengths (`R.T @ R == I`, `det(R) == +1`).
	- **Done when:** You can solve **Ex 1** from scratch without peeking.
- [ ] **Day 2 (~40 min) — 3D Spaces, Determinants & Inverses:** Watch 3B1B Ch. 5–7 (*3D transformations*, *Determinant*, *Inverse / column space*). Optional deeper math: [MIT 18.06 Lecture 1 — Gilbert Strang](https://www.youtube.com/watch?v=J7DzL2_Na80) ([18.06SC Intro](https://www.youtube.com/watch?v=YeyrH-Oc2p4)).
	- **Learn specifically:** What `det == +1` vs `det == -1` (mirroring!) vs `det == 0` (collapsed/singular) means physically; why `R.T == R⁻¹` is cheaper & more stable than `np.linalg.inv(R)`.
	- **Done when:** You can invert a 4×4 rigid transform on paper as $T^{-1} = \begin{bmatrix} R^\top & -R^\top p \\ 0 & 1 \end{bmatrix}$.
- [ ] **Day 3 (~45 min) — Eigenvalues, SVD & Frame Chaining:** Watch 3B1B Ch. 14 (*Eigenvectors and eigenvalues*) + [Modern Robotics, Ch. 3: Rigid-Body Motions (Kevin Lynch)](https://www.youtube.com/watch?v=29LhXWjn7Pc) + the transform-matrix section of Kevin Wood's [Kinematics & Dynamics (2h 17m)](https://www.youtube.com/watch?v=oMwpsOjmWRM).
	- **Learn specifically:** Homogeneous 4×4 transforms $SE(3)$, subscript chain cancellation, gimbal lock in ZYX Euler angles, and geometric meaning of eigenvectors (axes that only scale, never rotate).
	- **Done when:** You finish **Ex 2, Ex 3, and Ex 4** and can explain gimbal lock in 1 sentence.

### Try it

- [ ] **Ex 1 (Verify Orthogonality):** Write a NumPy function `Rz(theta)` returning a 3×3 rotation matrix. Verify `R.T @ R == I` and `det(R) == +1` for 5 random angles.

> [!check]- Solution — Ex 1
> ```python
> import numpy as np
>
> def Rz(theta: float) -> np.ndarray:
>     c, s = np.cos(theta), np.sin(theta)
>     return np.array([
>         [c, -s, 0.0],
>         [s,  c, 0.0],
>         [0.0, 0.0, 1.0],
>     ])
>
> rng = np.random.default_rng(42)
> for ang in rng.uniform(-np.pi, np.pi, 5):
>     R = Rz(ang)
>     assert np.allclose(R.T @ R, np.eye(3)), "Not orthogonal!"
>     assert np.isclose(np.linalg.det(R), 1.0), "det != +1!"
>     print(f"theta={np.rad2deg(ang):6.1f}°  det={np.linalg.det(R):.6f}  max_err={np.max(np.abs(R.T @ R - np.eye(3))):.2e}")
> ```
> **Expected output:** Every angle prints `det=1.000000` and `max_err` around `1e-16` (floating-point precision). Use `np.allclose` — never `==` — for floats!

- [ ] **Ex 2 (Frame Chain):** Build a 2D chain: `world → base (x=1, y=0.5, yaw=30°) → arm_tip (length=0.8, angle=45°)`. Compute the tip position using matrix multiplication and verify it visually with `matplotlib`!

> [!check]- Solution — Ex 2
> ```python
> import numpy as np
> import matplotlib.pyplot as plt
>
> def T2d(x: float, y: float, theta: float) -> np.ndarray:
>     c, s = np.cos(theta), np.sin(theta)
>     return np.array([
>         [c, -s, x],
>         [s,  c, y],
>         [0.0, 0.0, 1.0],
>     ])
>
> # world -> base (translate + yaw 30°)
> T_wb = T2d(1.0, 0.5, np.deg2rad(30))
> # base -> joint rotated 45° -> translate 0.8 along rotated x-axis
> T_bt = T2d(0.0, 0.0, np.deg2rad(45)) @ T2d(0.8, 0.0, 0.0)
> T_wt = T_wb @ T_bt
>
> p_base = (T_wb @ np.array([0.0, 0.0, 1.0]))[:2]
> p_tip  = (T_wt @ np.array([0.0, 0.0, 1.0]))[:2]
> print("p_base:", np.round(p_base, 4))  # [1.0, 0.5]
> print("p_tip: ", np.round(p_tip, 4))   # [1.2071, 1.2727]
>
> # Quick sanity check: 30° + 45° = 75° global angle
> assert np.allclose(p_tip, [1.0 + 0.8 * np.cos(np.deg2rad(75)), 0.5 + 0.8 * np.sin(np.deg2rad(75))])
>
> plt.plot([0, p_base[0], p_tip[0]], [0, p_base[1], p_tip[1]], "o-", linewidth=2)
> plt.scatter([0], [0], s=80, label="world (0,0)")
> plt.axis("equal"); plt.grid(True); plt.legend()
> plt.title("2D Chain: world → base → arm_tip")
> plt.show()
> ```
> **Key result:** `p_tip = [1.2071, 1.2727]`. Notice rotating at the base then translating `(0.8, 0)` puts the link at global angle `30° + 45° = 75°`.

- [ ] **Ex 3 (Gimbal Lock Demo):** Rotate a vector by `(roll=0°, pitch=90°, yaw=θ)` for different values of `θ` using Euler matrices and prove that changing `roll` and `yaw` collapses into the same axis!

> [!check]- Solution — Ex 3
> ```python
> import numpy as np
>
> def Rx(a):
>     c, s = np.cos(a), np.sin(a)
>     return np.array([[1, 0, 0], [0, c, -s], [0, s, c]], dtype=float)
>
> def Ry(a):
>     c, s = np.cos(a), np.sin(a)
>     return np.array([[c, 0, s], [0, 1, 0], [-s, 0, c]], dtype=float)
>
> def Rz(a):
>     c, s = np.cos(a), np.sin(a)
>     return np.array([[c, -s, 0], [s, c, 0], [0, 0, 1]], dtype=float)
>
> def euler_zyx(roll, pitch, yaw):
>     return Rz(yaw) @ Ry(pitch) @ Rx(roll)
>
> v = np.array([1.0, 2.0, 3.0])
> for deg in [15, 40, 75]:
>     t = np.deg2rad(deg)
>     via_yaw  = euler_zyx(0.0, np.pi / 2, t) @ v
>     via_roll = euler_zyx(-t,  np.pi / 2, 0.0) @ v
>     print(f"θ={deg:2d}°  yaw={np.round(via_yaw, 4)}  roll={np.round(via_roll, 4)}")
>     assert np.allclose(via_yaw, via_roll)
> ```
> **Expected output:**
> - `θ=15°`: `[2.3801, 2.7083, -1.0]` for **both**
> - `θ=40°`: `[1.0126, 3.4605, -1.0]` for **both**
> - `θ=75°`: `[-1.1554, 3.4154, -1.0]` for **both**
>
> At `pitch = +90°`, changing `yaw` by `+θ` and changing `roll` by `-θ` produce the **exact same 3D orientation** — you lost 1 degree of freedom! That's why ROS 2, MuJoCo, and Isaac Sim use quaternions internally.

- [ ] **Ex 4 (Eigenvalues Intuition):** Plot the unit circle transformed by `[[2, 1], [1, 2]]` alongside its eigenvectors—see why eigenvectors only stretch and never rotate (which is literally how inertia tensors and PCA work).

> [!check]- Solution — Ex 4
> ```python
> import numpy as np
> import matplotlib.pyplot as plt
>
> A = np.array([[2.0, 1.0], [1.0, 2.0]])
> vals, vecs = np.linalg.eig(A)
> print("Eigenvalues: ", vals)                # [3. 1.]
> print("Eigenvectors (cols):\n", np.round(vecs, 4))  # [±0.7071, 0.7071]
>
> t = np.linspace(0, 2 * np.pi, 200)
> circle = np.vstack([np.cos(t), np.sin(t)])
> ellipse = A @ circle
>
> plt.plot(circle[0], circle[1], "--", label="unit circle")
> plt.plot(ellipse[0], ellipse[1], label="A @ circle (ellipse)")
> for lam, v in zip(vals, vecs.T):
>     Av = A @ v
>     plt.quiver(0, 0, v[0], v[1], angles="xy", scale_units="xy", scale=1, color="black")
>     plt.quiver(0, 0, Av[0], Av[1], angles="xy", scale_units="xy", scale=1, color="red", alpha=0.6)
>     print(f"λ={lam:.1f}: v={np.round(v, 3)} → A@v={np.round(Av, 3)} (exact {lam:.1f}× scale, zero rotation!)")
>
> plt.axis("equal"); plt.grid(True); plt.legend()
> plt.title("Eigenvectors = Principal Axes of the Ellipse")
> plt.show()
> ```
> **Takeaway:** Along `[1, 1]/√2`, `A` stretches by `λ = 3` with zero rotation; along `[-1, 1]/√2`, it scales by `λ = 1`. Same math gives principal axes of inertia for humanoid links and data spread directions in PCA!

---

← [[Calculus II & Differential Eqs]]  |  **Next:** [[Probability & Estimation]] — Account for noisy sensors using Bayesian belief and Kalman filters.
