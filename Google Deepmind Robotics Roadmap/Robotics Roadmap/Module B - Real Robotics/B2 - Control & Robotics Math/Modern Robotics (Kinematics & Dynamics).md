# Modern Robotics (Kinematics & Dynamics)

Screw theory, **Product of Exponentials (PoE)**, **Jacobians**, IK, and rigid-body dynamics are the core vocabulary of robotics control and physics engines.

### The Jacobian Links Joints ↔ Hand

$$\dot{x}_{\text{hand}} = J(\theta)\,\dot{\theta}, \qquad \tau = J(\theta)^\top F_{\text{hand}}$$
Want the hand to push down with `10 N`? Apply $J^\top [0, -10]^\top$ for joint torques.

**Read / clone:** [Modern Robotics — Free Textbook, Videos & Code (Northwestern)](https://hades.mech.northwestern.edu/index.php/Modern_Robotics) · [Robotics Toolbox for Python (Peter Corke)](https://github.com/petercorke/robotics-toolbox-python)

### Daily milestones

- [ ] **Day 1 (~50 min) — Frames, DOF & FK:** [MR Course 1](https://www.youtube.com/watch?v=zrDh66RQb-w), [Ch. 2.2 DOF](https://www.youtube.com/watch?v=PCeP30q795g) & [Ch. 3 Rigid-Body Motions](https://www.youtube.com/watch?v=29LhXWjn7Pc) with [Northwestern Ch. 3–4 Resources](https://modernrobotics.northwestern.edu/nu-gm-book-resource/). *Focus:* Grübler's DOF, `SE(3)` PoE screws, FK. *Done:* derive 2-link FK & `J(θ)` by hand.
- [ ] **Day 2 (~55 min) — Jacobians, IK & Singularities:** [Kevin Wood Kinematics Course](https://www.youtube.com/watch?v=oMwpsOjmWRM) (~50 min FK/IK/Jacobian). *Focus:* `pinv(J)` Newton-Raphson IK, `det(J) → 0` singularities, damped least squares (DLS). *Done:* **Ex 1** (square trace) & **Ex 2** (DLS past `L1 + L2`).
- [ ] **Day 3 (~45 min) — Trajectories & Dynamics:** [Ch. 9.1–9.2 Trajectories](https://www.youtube.com/watch?v=0ZqeBEa_MWo) + dynamics section of [Kevin Wood Kinematics Course](https://www.youtube.com/watch?v=oMwpsOjmWRM). *Focus:* cubic/quintic time scaling & `τ = JᵀF`. *Done:* **Ex 3** (Ch. 3–6 self-check).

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
>     return np.array([[-L1 * s1 - L2 * s12, -L2 * s12], [L1 * c1 + L2 * c12, L2 * c12]])
>
> def solve_ik(target, q_init, max_iters=100, tol=1e-4):
>     q = np.array(q_init, dtype=float)
>     for _ in range(max_iters):
>         err = target - fk_joints(q)[2]
>         if np.linalg.norm(err) < tol:
>             break
>         q += np.clip(np.linalg.pinv(jacobian(q)) @ err, -0.25, 0.25)
>     return q
>
> corners = np.array([[0.7, 0.2], [1.2, 0.2], [1.2, 0.7], [0.7, 0.7], [0.7, 0.2]])
> waypoints = np.vstack([np.linspace(corners[i], corners[i + 1], 25, endpoint=False) for i in range(4)])
> qs, q_curr = [], np.array([0.2, 0.8])
> for pt in waypoints:
>     q_curr = solve_ik(pt, q_curr)
>     qs.append(q_curr.copy())
>     assert np.linalg.norm(fk_joints(q_curr)[2] - pt) < 1e-3
> print(f"Solved {len(qs)} waypoints (<1 mm FK err)")
>
> fig, ax = plt.subplots()
> ax.set_xlim(-0.5, 1.9); ax.set_ylim(-0.5, 1.6); ax.set_aspect("equal"); ax.grid(True)
> ax.plot(corners[:, 0], corners[:, 1], "r--", alpha=0.5, label="target")
> link_line, = ax.plot([], [], "o-", lw=3, color="#1f77b4", label="arm")
> trace_line, = ax.plot([], [], "-", lw=1.5, color="#2ca02c", label="trace")
> ax.legend()
> tx, ty = [], []
>
> def update(i):
>     p0, p1, p2 = fk_joints(qs[i])
>     link_line.set_data([p0[0], p1[0], p2[0]], [p0[1], p1[1], p2[1]])
>     tx.append(p2[0]); ty.append(p2[1])
>     trace_line.set_data(tx, ty)
>     return link_line, trace_line
>
> ani = FuncAnimation(fig, update, frames=len(qs), interval=40, blit=True)
> plt.title("2-Link Planar Arm — Jacobian IK"); plt.show()
> ```
> **Expected:** 100 waypoints solved `<1 mm` FK error; smooth square trace.

- [ ] **Ex 2 (Singularities):** Move the target straight past full arm extension (`r = L1 + L2`). Watch `det(J) → 0` and see why `pinv` explodes — then fix it with **damped least squares** $(J^\top J + \lambda^2 I)^{-1} J^\top$!

> [!check]- Solution — Ex 2
> ```python
> import numpy as np
>
> L1, L2 = 1.0, 0.8
>
> def fk(q):
>     q1, q2 = q
>     return np.array([L1 * np.cos(q1) + L2 * np.cos(q1 + q2), L1 * np.sin(q1) + L2 * np.sin(q1 + q2)])
>
> def jacobian(q):
>     q1, q2 = q
>     s1, c1 = np.sin(q1), np.cos(q1)
>     s12, c12 = np.sin(q1 + q2), np.cos(q1 + q2)
>     return np.array([[-L1 * s1 - L2 * s12, -L2 * s12], [L1 * c1 + L2 * c12, L2 * c12]])
>
> def ik_compare(target, q_init, lam=None, steps=30):
>     q, max_step = np.array(q_init, dtype=float), 0.0
>     for _ in range(steps):
>         err, J = target - fk(q), jacobian(q)
>         dq = np.linalg.pinv(J) @ err if lam is None else np.linalg.solve(J.T @ J + lam**2 * np.eye(2), J.T @ err)
>         max_step = max(max_step, np.linalg.norm(dq))
>         q += dq
>     return q, np.linalg.norm(target - fk(q)), max_step
>
> q_near = np.array([0.0, 1e-3])
> print(f"det(J) @ q2=0.001: {np.linalg.det(jacobian(q_near)):.2e}")
> unreachable = np.array([2.2, 0.0])
> _, e_p, s_p = ik_compare(unreachable, q_near, lam=None)
> _, e_d, s_d = ik_compare(unreachable, q_near, lam=0.08)
> print(f"pinv     | max ||dq||={s_p:8.2f} rad  dist={e_p:.3f} m")
> print(f"DLS .08  | max ||dq||={s_d:8.2f} rad  dist={e_d:.3f} m")
> ```
> **Expected:** `det(J) = 8.00e-04`; raw `pinv` explodes (`1/σ_min`), DLS (`λ=0.08`) bounds `||dq||` and stops at `0.400 m`.

- [ ] **Ex 3 (Watch Key Lectures):** Watch *Modern Robotics* Ch. 3 (Rigid-Body Motions), Ch. 4 (FK), Ch. 5 (Velocity/Jacobian), and Ch. 6 (IK).

> [!check]- Solution — Ex 3
> Self-check via [Northwestern Modern Robotics Resource Page](https://modernrobotics.northwestern.edu/nu-gm-book-resource/):
> - **Ch. 3:** Skew-symmetric $[\omega]_\times$ and Rodrigues $R = e^{[\hat{\omega}]\theta} \in SO(3)$ vs Euler angles.
> - **Ch. 4:** PoE $T(\theta) = e^{[\mathcal{S}_1]\theta_1} \cdots e^{[\mathcal{S}_n]\theta_n} M$ from space-frame screw axes $\mathcal{S}_i$.
> - **Ch. 5:** Space $J_s(\theta)$ vs body $J_b(\theta)$ Jacobian and static duality $\tau = J^\top \mathcal{F}$.
> - **Ch. 6:** Newton-Raphson IK $\theta^{k+1} = \theta^k + J^\dagger(\theta^k)\,\mathcal{V}_b$ and multi-seed init for 6-DOF arms.

---

← [[Rerun, Foxglove & MoveIt 2]]  |  **Next:** [[PID, LQR & State-Space Control]] — Turn kinematic models into closed-loop feedback with PID and LQR.
