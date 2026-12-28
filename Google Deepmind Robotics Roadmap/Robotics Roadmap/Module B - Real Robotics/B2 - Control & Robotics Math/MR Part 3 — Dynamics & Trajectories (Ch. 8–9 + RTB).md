# MR Part 3 — Dynamics & Trajectories (Ch. 8–9 + RTB)

> **Intuition:** Kinematics says *where* the arm can go; **dynamics** (Ch. 8) tells you *how hard the motors must push* (`τ = M(q)q̈ + C(q,q̇)q̇ + g(q)`), and **trajectories** (Ch. 9) smooth the trip so the motors don't snap or shake.

### Daily milestones (3 days · ~40–50 min/day)

- [ ] **Day 9 — Ch. 8A: Mass, Coriolis, Gravity & `rne`:** Watch [Ch. 8 Autoplay](https://modernrobotics.northwestern.edu/nu-gm-book-resource/chapter-8-autoplay/) (Euler-Lagrange & Recursive Newton-Euler). *Focus:* `M(q)` changes with posture (straight arm is heavier to swing!), `g(q)` holds the arm up against gravity, `rne(q, qd, qdd)` computes inverse dynamics in $O(n)$. *Done:* **Ex 1** (verify `M·qdd + C·qd + g == rne` on `Puma560`).
- [ ] **Day 10 — Ch. 8B: Forward Dynamics & Energy Check:** Watch [8.5 Forward Dynamics](https://modernrobotics.northwestern.edu/nu-gm-book-resource/8-5-forward-dynamics-of-open-chains/). *Focus:* forward dynamics turns motor torque into acceleration (`q̈ = M⁻¹(τ - Cq̇ - g)`), and a frictionless zero-torque arm must conserve total energy `KE + PE = const`! *Done:* **Ex 2** (verify energy conservation on `Puma560`).
- [ ] **Day 11 — Ch. 9: Paths, Time Scaling & `jtraj`/`ctraj`:** Watch [Ch. 9 Autoplay](https://modernrobotics.northwestern.edu/nu-gm-book-resource/chapter-9-autoplay/) ([9.1–9.2 Part 1](https://modernrobotics.northwestern.edu/nu-gm-book-resource/9-1-and-9-2-point-to-point-trajectories-part-1-of-2/), [Part 2](https://modernrobotics.northwestern.edu/nu-gm-book-resource/9-1-and-9-2-point-to-point-trajectories-part-2-of-2/)). *Focus:* joint-space quintic (`jtraj`, curved hand path, smooth jerk) vs Cartesian screw path (`ctraj`, straight hand line). *Done:* **Ex 3** (plot both side-by-side).

### Try it

- [ ] **Ex 1 (Ch. 8A — Verify the Manipulator Equation):** On `Puma560` (which ships with full inertial parameters), confirm that `M(q) @ qdd + C(q, qd) @ qd + g(q)` equals `puma.rne(q, qd, qdd)` (using `nofriction()` so viscous/Coulomb terms don't muddy the comparison).

> [!check]- Solution — Ex 1
> ```python
> import numpy as np
> import roboticstoolbox as rtb
>
> puma = rtb.models.DH.Puma560().nofriction()
> q = puma.qn
> qd = np.array([0.2, -0.3, 0.4, -0.1, 0.2, 0.0])
> qdd = np.array([0.5, 0.1, -0.2, 0.3, -0.1, 0.2])
>
> M = puma.inertia(q)
> C = puma.coriolis(q, qd)
> g = puma.gravload(q)
> tau_eq = M @ qdd + C @ qd + g
> tau_rne = puma.rne(q, qd, qdd)
> print("Gravity hold torque (Nm):", np.round(g, 3))
> print("Max |eq - rne| (Nm):     ", f"{np.max(np.abs(tau_eq - tau_rne)):.2e}")
> assert np.allclose(tau_eq, tau_rne, atol=1e-4)
> ```
> **Expected:** Gravity torque dominates shoulder/elbow (`J2` largest), and `M·qdd + C·qd + g` matches `rne` cleanly!

- [ ] **Ex 2 (Ch. 8B — Forward Dynamics & Energy Check):** Integrate a frictionless, zero-torque `Puma560` swing for `1.5 s` using `fdyn` and confirm kinetic + potential energy (`½ q̇ᵀ M(q) q̇`) stays roughly constant — the #1 simulator sanity test from Lecture 8.5!

> [!check]- Solution — Ex 2
> ```python
> import numpy as np
> import roboticstoolbox as rtb
>
> puma = rtb.models.DH.Puma560().nofriction()
> q0 = np.array([0.0, 0.6, -0.8, 0.0, 0.2, 0.0])
> sim = puma.fdyn(1.5, q0, dt=0.01)
>
> def ke(q, qd):
>     return 0.5 * float(qd @ puma.inertia(q) @ qd)
>
> # Compare KE + work done by gravity torque along the trajectory
> E_kin = np.array([ke(q, qd) for q, qd in zip(sim.q, sim.qd)])
> W_grav = np.zeros(len(sim.t))
> for i in range(1, len(sim.t)):
>     dq = sim.q[i] - sim.q[i - 1]
>     g_mid = 0.5 * (puma.gravload(sim.q[i - 1]) + puma.gravload(sim.q[i]))
>     W_grav[i] = W_grav[i - 1] + float(g_mid @ dq)
> E_tot = E_kin + W_grav
> print(f"KE range: {E_kin.min():.2f}..{E_kin.max():.2f} J | Total E drift: {np.ptp(E_tot):.3f} J")
> ```
> **Expected:** Kinetic energy surges as the arm drops and slows as it climbs, while `KE + PE` drifts only slightly from integration step size.

- [ ] **Ex 3 (Ch. 9 — `jtraj` vs `ctraj`):** Move `Panda` from `panda.qr` to a shifted pose `T1 = T0 * SE3.Trans(0.0, 0.35, -0.15)` in 50 steps using both `rtb.jtraj` (joint space) and `rtb.ctraj` (straight Cartesian screw path), and measure the max straight-line deviation of `jtraj`!

> [!check]- Solution — Ex 3
> ```python
> import numpy as np
> import matplotlib.pyplot as plt
> import roboticstoolbox as rtb
> from spatialmath import SE3
>
> panda = rtb.models.Panda()
> q0 = panda.qr
> T0 = panda.fkine(q0)
> T1 = SE3.Trans(0.0, 0.35, -0.15) * T0
> q1 = panda.ik_LM(T1, q0=q0).q
>
> jt = rtb.jtraj(q0, q1, 50)
> p_joint = np.array([panda.fkine(q).t for q in jt.q])
> p_cart = np.array([T.t for T in rtb.ctraj(T0, T1, 50)])
> print("Max joint-vs-straight gap (cm):", round(float(np.max(np.linalg.norm(p_joint - p_cart, axis=1)) * 100), 2))
>
> plt.plot(p_joint[:, 0], p_joint[:, 1], "o-", ms=3, label="jtraj (joint quintic)")
> plt.plot(p_cart[:, 0], p_cart[:, 1], "--", lw=2, label="ctraj (screw line)")
> plt.axis("equal"); plt.grid(True); plt.legend()
> plt.xlabel("x (m)"); plt.ylabel("y (m)"); plt.title("jtraj vs ctraj (Top View)")
> plt.show()
> ```
> **Expected:** `ctraj` traces a ruler-straight line; `jtraj` curves outward by several centimeters (and produces smooth bell-shaped `jt.qd` with zero start/end jerk).

---

← [[MR Part 2 — Jacobians, IK & Closed Chains (Ch. 5–7 + RTB)]]  |  **Next:** [[MR Part 4 — Planning, Control, Grasping & Mobile (Ch. 10–13 + RTB)]]
