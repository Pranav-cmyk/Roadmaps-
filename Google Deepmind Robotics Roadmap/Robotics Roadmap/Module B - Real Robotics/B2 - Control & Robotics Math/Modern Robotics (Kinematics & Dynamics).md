# Modern Robotics (Kinematics & Dynamics)

Screw theory, **Product of Exponentials (PoE)**, **Jacobians**, Inverse Kinematics, and rigid-body dynamics are the exact vocabulary used in every DeepMind/Figure control interview and physics engine.

### The Jacobian Links Joints ↔ Hand

Suppose a 2-link arm has joint velocities $\dot{\theta}$. The **Jacobian** $J(\theta)$ maps:
$$\dot{x}_{\text{hand}} = J(\theta)\,\dot{\theta}$$
And by virtual work, its **transpose** maps desired hand forces back to joint torques:
$$\tau = J(\theta)^\top F_{\text{hand}}$$
Want your robot hand to push down with `10 N`? Multiply $J^\top [0, -10]^\top$ — instant joint torques!

**Read / clone:** [Modern Robotics — Free Textbook, Videos & Code (Northwestern)](https://hades.mech.northwestern.edu/index.php/Modern_Robotics) · [Robotics Toolbox for Python (Peter Corke)](https://github.com/petercorke/robotics-toolbox-python)

### Daily milestones

- [ ] **Day 1 (~50 min) — Frames, DOF & Forward Kinematics:** Watch Prof. Kevin Lynch's [Modern Robotics Course 1 — Foundations of Robot Motion](https://www.youtube.com/watch?v=zrDh66RQb-w), [Ch. 2.2: DOF of a Robot](https://www.youtube.com/watch?v=PCeP30q795g), and [Ch. 3: Rigid-Body Motions](https://www.youtube.com/watch?v=29LhXWjn7Pc), keeping the [Northwestern Modern Robotics Resource Page](https://modernrobotics.northwestern.edu/nu-gm-book-resource/) open for Ch. 3–4 formulas.
	- **Learn specifically:** Grübler's DOF formula, `SE(3)` screw axes / Product of Exponentials (PoE), and why FK maps joint angles uniquely to end-effector pose.
	- **Done when:** You can compute the analytical 2-link FK and its 2×2 Jacobian `J(θ)` by hand on paper.
- [ ] **Day 2 (~55 min) — Jacobians, IK & Singularities:** Watch the FK/IK and Jacobian sections of Kevin Wood's [Robotics Course on Kinematics & Dynamics](https://www.youtube.com/watch?v=oMwpsOjmWRM) (~50 min of the 2h 17m course).
	- **Learn specifically:** How `np.linalg.pinv(J)` computes iterative Newton-Raphson IK steps, what happens physically when `det(J) → 0` (arm fully stretched / collinear links), and how damped least squares (DLS) fixes it.
	- **Done when:** You complete **Ex 1** (arm animates smoothly tracing a square) and **Ex 2** (DLS stays bounded past `r = L1 + L2`).
- [ ] **Day 3 (~45 min) — Trajectory Generation & Dynamics Bridge:** Watch [Ch. 9.1–9.2: Trajectory Generation](https://www.youtube.com/watch?v=0ZqeBEa_MWo) plus the dynamics/ROS 2 Python section of Kevin Wood's [Robotics Course on Kinematics & Dynamics](https://www.youtube.com/watch?v=oMwpsOjmWRM).
	- **Learn specifically:** Why cubic/quintic time scaling prevents infinite acceleration spikes when jumping between IK waypoints, and how `τ = JᵀF` links Cartesian forces to joint torques.
	- **Done when:** You finish **Ex 3** (checklist of Ch. 3–6 lectures).

### Try it

- [ ] **Ex 1 (2-Link FK & IK in Python):** Write analytical **forward kinematics** `(θ1, θ2) → (x, y)` AND **numerical Jacobian IK** `(x_target, y_target) → (θ1, θ2)` using `np.linalg.pinv(J)`. Animate the arm tracing a square!

> [!check]- Solution — Ex 1
> ```python
> import numpy as np
> import matplotlib.pyplot as plt
> from matplotlib.animation import FuncAnimation
>
> L1, L2 = 1.0, 0.8
>
> def fk_joints(q):
>     q1, q2 = q
>     elbow = np.array([L1 * np.cos(q1), L1 * np.sin(q1)])
>     tip = elbow + np.array([L2 * np.cos(q1 + q2), L2 * np.sin(q1 + q2)])
>     return np.zeros(2), elbow, tip
>
> def jacobian(q):
>     q1, q2 = q
>     s1, c1 = np.sin(q1), np.cos(q1)
>     s12, c12 = np.sin(q1 + q2), np.cos(q1 + q2)
>     return np.array([
>         [-L1 * s1 - L2 * s12, -L2 * s12],
>         [ L1 * c1 + L2 * c12,  L2 * c12],
>     ])
>
> def solve_ik(target, q_init, max_iters=100, tol=1e-4):
>     q = np.array(q_init, dtype=float)
>     for _ in range(max_iters):
>         err = target - fk_joints(q)[2]
>         if np.linalg.norm(err) < tol:
>             break
>         dq = np.linalg.pinv(jacobian(q)) @ err
>         q += np.clip(dq, -0.25, 0.25)
>     return q
>
> # Build square perimeter inside reachable workspace (radius < L1 + L2 = 1.8)
> corners = np.array([[0.7, 0.2], [1.2, 0.2], [1.2, 0.7], [0.7, 0.7], [0.7, 0.2]])
> waypoints = np.vstack([
>     np.linspace(corners[i], corners[i + 1], 25, endpoint=False)
>     for i in range(4)
> ])
>
> qs, q_curr = [], np.array([0.2, 0.8])
> for pt in waypoints:
>     q_curr = solve_ik(pt, q_curr)
>     qs.append(q_curr.copy())
>     assert np.linalg.norm(fk_joints(q_curr)[2] - pt) < 1e-3
> print(f"Solved {len(qs)} square waypoints with max FK error < 1 mm!")
>
> fig, ax = plt.subplots()
> ax.set_xlim(-0.5, 1.9); ax.set_ylim(-0.5, 1.6); ax.set_aspect("equal"); ax.grid(True)
> ax.plot(corners[:, 0], corners[:, 1], "r--", alpha=0.5, label="target square")
> link_line, = ax.plot([], [], "o-", lw=3, color="#1f77b4", label="2-link arm")
> trace_line, = ax.plot([], [], "-", lw=1.5, color="#2ca02c", label="traced path")
> ax.legend()
> traced_x, traced_y = [], []
>
> def update(i):
>     p0, p1, p2 = fk_joints(qs[i])
>     link_line.set_data([p0[0], p1[0], p2[0]], [p0[1], p1[1], p2[1]])
>     traced_x.append(p2[0]); traced_y.append(p2[1])
>     trace_line.set_data(traced_x, traced_y)
>     return link_line, trace_line
>
> ani = FuncAnimation(fig, update, frames=len(qs), interval=40, blit=True)
> plt.title("2-Link Planar Arm — Jacobian Pseudoinverse IK")
> plt.show()
> ```
> **Expected output:** Prints `Solved 100 square waypoints with max FK error < 1 mm!` and animates the elbow tracking the green traced square cleanly.

- [ ] **Ex 2 (Singularities):** Move the target straight past full arm extension (`r = L1 + L2`). Watch `det(J) → 0` and see why `pinv` explodes — then fix it with **damped least squares** $(J^\top J + \lambda^2 I)^{-1} J^\top$!

> [!check]- Solution — Ex 2
> ```python
> import numpy as np
>
> L1, L2 = 1.0, 0.8
>
> def fk(q):
>     q1, q2 = q
>     return np.array([
>         L1 * np.cos(q1) + L2 * np.cos(q1 + q2),
>         L1 * np.sin(q1) + L2 * np.sin(q1 + q2),
>     ])
>
> def jacobian(q):
>     q1, q2 = q
>     s1, c1 = np.sin(q1), np.cos(q1)
>     s12, c12 = np.sin(q1 + q2), np.cos(q1 + q2)
>     return np.array([
>         [-L1 * s1 - L2 * s12, -L2 * s12],
>         [ L1 * c1 + L2 * c12,  L2 * c12],
>     ])
>
> def ik_compare(target, q_init, lam=None, steps=30):
>     q = np.array(q_init, dtype=float)
>     max_step = 0.0
>     for _ in range(steps):
>         err = target - fk(q)
>         J = jacobian(q)
>         if lam is None:
>             dq = np.linalg.pinv(J) @ err
>         else:
>             dq = np.linalg.solve(J.T @ J + (lam ** 2) * np.eye(2), J.T @ err)
>         max_step = max(max_step, np.linalg.norm(dq))
>         q += dq
>     return q, np.linalg.norm(target - fk(q)), max_step
>
> q_near = np.array([0.0, 1e-3])  # nearly stretched straight!
> print(f"det(J) at q2=0.001 rad: {np.linalg.det(jacobian(q_near)):.2e}  (analytic L1*L2*sin(q2))")
>
> unreachable = np.array([2.2, 0.0])  # r = 2.2 > L1 + L2 = 1.8
> _, err_pinv, step_pinv = ik_compare(unreachable, q_near, lam=None)
> _, err_dls,  step_dls  = ik_compare(unreachable, q_near, lam=0.08)
>
> print(f"Raw pinv | max ||dq|| = {step_pinv:8.2f} rad   final dist = {err_pinv:.3f} m")
> print(f"DLS λ=.08| max ||dq|| = {step_dls:8.2f} rad   final dist = {err_dls:.3f} m")
> ```
> **Expected output:**
> - `det(J) at q2=0.001 rad: 8.00e-04` (approaches `0` smoothly as `q2 → 0`).
> - Raw `pinv` produces huge wild joint jumps (`||dq||` explodes!) because `1 / σ_min` blows up near the singularity.
> - Damped least squares (`λ = 0.08`) caps `||dq||` smoothly and parks the arm straight toward `[2.2, 0.0]` at the closest reachable distance (`0.400 m`).

- [ ] **Ex 3 (Watch Key Lectures):** Watch *Modern Robotics* Ch. 3 (Rigid-Body Motions), Ch. 4 (FK), Ch. 5 (Velocity/Jacobian), and Ch. 6 (IK).

> [!check]- Solution — Ex 3
> Self-check notes to verify you truly absorbed Ch. 3–6 (all accessible via the [Northwestern Modern Robotics Resource Page](https://modernrobotics.northwestern.edu/nu-gm-book-resource/)):
> - **Ch. 3 (Rigid-Body Motions):** Can write the skew-symmetric matrix $[\omega]_\times$ and explain why $R = e^{[\hat{\omega}]\theta} \in SO(3)$ (Rodrigues' formula) beats Euler angles.
> - **Ch. 4 (Forward Kinematics):** Can build the Product of Exponentials (PoE) formula $T(\theta) = e^{[\mathcal{S}_1]\theta_1} \cdots e^{[\mathcal{S}_n]\theta_n} M$ from screw axes $\mathcal{S}_i$ expressed in the fixed space frame.
> - **Ch. 5 (Velocity & Jacobian):** Can distinguish the **space Jacobian** $J_s(\theta)$ vs **body Jacobian** $J_b(\theta)$ and verify the static force duality $\tau = J^\top \mathcal{F}$.
> - **Ch. 6 (Inverse Kinematics):** Can derive the Newton-Raphson IK update $\theta^{k+1} = \theta^k + J^\dagger(\theta^k)\,\mathcal{V}_b$ and explain why multiple initial guesses matter for non-convex 6-DOF arms.

---

← [[Rerun, Foxglove & MoveIt 2]]  |  **Next:** [[PID, LQR & State-Space Control]] — Turn kinematic models into closed-loop feedback with PID and LQR.
