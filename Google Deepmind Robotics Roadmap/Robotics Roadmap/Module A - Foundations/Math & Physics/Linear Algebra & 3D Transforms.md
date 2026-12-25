# Linear Algebra & 3D Transforms (SO(3) / SE(3))

In robotics, *everything* is coordinate frames: "Where is the cup in the **camera** frame → converted to **head** frame → converted to **torso** frame → converted to **right gripper** frame?" If you master 4×4 transforms and Jacobians, 50% of robotics clicks instantly.

### Chaining Robot Frames

Suppose the camera sees a mug at $p_{\text{cam}} = [0.2, 0.0, 0.5]^\top$, and you have homogeneous 4×4 transforms $T_{\text{world}\leftarrow\text{torso}}$ and $T_{\text{torso}\leftarrow\text{cam}}$.
$$p_{\text{world}} = T_{\text{world}\leftarrow\text{torso}} \cdot T_{\text{torso}\leftarrow\text{cam}} \cdot \begin{bmatrix}p_{\text{cam}} \\ 1\end{bmatrix}$$
Notice the **chain rule of subscripts**: `cam` cancels `cam`, `torso` cancels `torso`, leaving `world`!

**Why quaternions beat Euler angles:** Euler angles suffer **gimbal lock** (two axes align and lose a degree of freedom). Unit quaternions `[w, x, y, z]` (used everywhere in MuJoCo, Unity, ROS 2) never lock and interpolate smoothly with SLERP.

**Read / clone:** [3Blue1Brown — Essence of Linear Algebra](https://www.youtube.com/watch?v=fNk_zzaMoSs&list=PLZHQObOWTQDPD3MizzM2xVFitgF8hE_ab) · [Modern Robotics (Lynch & Park, Ch. 3 — Rigid Body Motions)](https://hades.mech.northwestern.edu/index.php/Modern_Robotics) · [Robotics Toolbox for Python](https://github.com/petercorke/robotics-toolbox-python)

### Watch & learn

1. **Geometric Intuition First:** Watch the [Essence of Linear Algebra — 3Blue1Brown](https://www.youtube.com/watch?v=fNk_zzaMoSs) playlist so matrices, determinants, and eigenvectors feel like moving 3D space.
2. **University Rigor (Selective):** Dive into [MIT 18.06 Linear Algebra — Lecture 1 (Gilbert Strang)](https://www.youtube.com/watch?v=J7DzL2_Na80) (and the [18.06SC Course Intro](https://www.youtube.com/watch?v=YeyrH-Oc2p4)) for column spaces, SVD, and least squares.
3. **Robotics Frame Tie-In:** Immediately connect matrices to rigid-body motion with Kevin Wood's [Kinematics & Dynamics (Theory → ROS 2 Python, 2h 17m)](https://www.youtube.com/watch?v=oMwpsOjmWRM) and [Modern Robotics, Ch. 3: Rigid-Body Motions (Kevin Lynch)](https://www.youtube.com/watch?v=29LhXWjn7Pc).

### Try it

- [ ] **Ex 1 (Verify Orthogonality):** Write a NumPy function `Rz(theta)` returning a 3×3 rotation matrix. Verify `R.T @ R == I` and `det(R) == +1` for 5 random angles.
- [ ] **Ex 2 (Frame Chain):** Build a 2D chain: `world → base (x=1, y=0.5, yaw=30°) → arm_tip (length=0.8, angle=45°)`. Compute the tip position using matrix multiplication and verify it visually with `matplotlib`!
- [ ] **Ex 3 (Gimbal Lock Demo):** Rotate a vector by `(roll=0°, pitch=90°, yaw=θ)` for different values of `θ` using Euler matrices and prove that changing `roll` and `yaw` collapses into the same axis!
- [ ] **Ex 4 (Eigenvalues Intuition):** Plot the unit circle transformed by `[[2, 1], [1, 2]]` alongside its eigenvectors—see why eigenvectors only stretch and never rotate (which is literally how inertia tensors and PCA work).

---

← [[Calculus II & Differential Eqs]]  |  **Next:** [[Probability & Estimation]] — Account for noisy sensors using Bayesian belief and Kalman filters.
