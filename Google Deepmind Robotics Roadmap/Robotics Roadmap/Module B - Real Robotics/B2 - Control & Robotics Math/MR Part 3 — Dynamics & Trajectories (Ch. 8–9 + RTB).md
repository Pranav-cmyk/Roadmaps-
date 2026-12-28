# MR Part 3 — Dynamics & Trajectories (Ch. 8–9 + RTB)

> **How to use:** Check off **each lecture video** as you go, then run the short `robotics-toolbox-python` (`RTB`) follow-up to compute real motor torques and smooth arm paths.

---

## Chapter 8 — Dynamics of Open Chains

*Big idea: How hard must the motors push to move a real heavy arm? $\tau = M(q)\ddot{q} + C(q,\dot{q})\dot{q} + g(q)$.*

- [ ] [Chapter 8 Autoplay](https://modernrobotics.northwestern.edu/nu-gm-book-resource/chapter-8-autoplay/) *(optional playlist view)*
- [ ] [8.1. Lagrangian Formulation of Dynamics (Part 1 of 2)](https://modernrobotics.northwestern.edu/nu-gm-book-resource/chapter-8-1-lagrangian-formulation-of-dynamics-part-1-of-2/)
- [ ] [8.1. Lagrangian Formulation of Dynamics (Part 2 of 2)](https://modernrobotics.northwestern.edu/nu-gm-book-resource/8-1-lagrangian-formulation-of-dynamics-part-2-of-2/)
- [ ] [8.1.3. Understanding the Mass Matrix](https://modernrobotics.northwestern.edu/nu-gm-book-resource/8-1-3-understanding-the-mass-matrix/)
- [ ] [8.2. Dynamics of a Single Rigid Body (Part 1 of 2)](https://modernrobotics.northwestern.edu/nu-gm-book-resource/8-2-dynamics-of-a-single-rigid-body-part-1-of-2/)
- [ ] [8.2. Dynamics of a Single Rigid Body (Part 2 of 2)](https://modernrobotics.northwestern.edu/nu-gm-book-resource/chapter-8-autoplay/) *(in Ch. 8 Autoplay)*
- [ ] [8.3. Newton-Euler Inverse Dynamics](https://modernrobotics.northwestern.edu/nu-gm-book-resource/8-3-newton-euler-inverse-dynamics/)
- [ ] [8.5. Forward Dynamics of Open Chains](https://modernrobotics.northwestern.edu/nu-gm-book-resource/8-5-forward-dynamics-of-open-chains/)
- [ ] [8.6. Dynamics in the Task Space](https://modernrobotics.northwestern.edu/nu-gm-book-resource/chapter-8-autoplay/) *(in Ch. 8 Autoplay)*
- [ ] [8.7. Constrained Dynamics](https://modernrobotics.northwestern.edu/nu-gm-book-resource/8-7-constrained-dynamics/)
- [ ] [8.9. Actuation, Gearing, and Friction](https://modernrobotics.northwestern.edu/nu-gm-book-resource/chapter-8-autoplay/) *(in Ch. 8 Autoplay)*

### Practical Follow-Up — Ch. 8 (`RTB`)
*Why a robot cares:* Tells you how strong a motor you need to buy so the arm doesn't sag under its own weight (or overheat lifting a mug).
- [ ] **Run it:** Load `Puma560` (ships with full link masses & inertias), print the torques needed just to **hold still against gravity**, and confirm `M·q̈ + C·q̇ + g == rne`.

> [!check]- Example + Solution — Ch. 8 (Gravity, Mass Matrix & `rne`)
> ```python
> import numpy as np
> import roboticstoolbox as rtb
>
> puma = rtb.models.DH.Puma560().nofriction()
> q = puma.qn
> qd = np.array([0.2, -0.3, 0.4, -0.1, 0.2, 0.0])
> qdd = np.array([0.5, 0.1, -0.2, 0.3, -0.1, 0.2])
>
> g = puma.gravload(q)          # torque just to resist gravity
> tau_eq = puma.inertia(q) @ qdd + puma.coriolis(q, qd) @ qd + g
> tau_rne = puma.rne(q, qd, qdd)
> print("Gravity hold torque (Nm):", np.round(g, 2))
> print("Match |eq - rne|:", f"{np.max(np.abs(tau_eq - tau_rne)):.2e}")
>
> # Bonus (8.5): Drop the arm with zero motor torque for 1 second!
> sim = puma.fdyn(1.0, q, dt=0.02)
> print("Simulated steps:", len(sim.t), "| final J2 (deg):", round(np.rad2deg(sim.q[-1, 1]), 1))
> ```
> **What you see:** `J2` (shoulder) works hardest against gravity, and the slow Lagrangian sum matches fast recursive Newton-Euler (`rne`)!

---

## Chapter 9 — Trajectory Generation

*Big idea: Turn "start here, end there" into a smooth curve with gentle speed and acceleration so motors don't jerk.*

- [ ] [Chapter 9 Autoplay](https://modernrobotics.northwestern.edu/nu-gm-book-resource/chapter-9-autoplay/) *(optional playlist view)*
- [ ] [9.1 and 9.2. Point-to-Point Trajectories (Part 1 of 2)](https://modernrobotics.northwestern.edu/nu-gm-book-resource/9-1-and-9-2-point-to-point-trajectories-part-1-of-2/)
- [ ] [9.1 and 9.2. Point-to-Point Trajectories (Part 2 of 2)](https://modernrobotics.northwestern.edu/nu-gm-book-resource/9-1-and-9-2-point-to-point-trajectories-part-2-of-2/)
- [ ] [9.3. Polynomial Via Point Trajectories](https://modernrobotics.northwestern.edu/nu-gm-book-resource/chapter-9-autoplay/) *(in Ch. 9 Autoplay)*
- [ ] [9.4. Time-Optimal Time Scaling (Part 1 of 3)](https://modernrobotics.northwestern.edu/nu-gm-book-resource/9-4-time-optimal-time-scaling-part-1-of-3/)
- [ ] [9.4. Time-Optimal Time Scaling (Part 2 of 3)](https://modernrobotics.northwestern.edu/nu-gm-book-resource/9-4-time-optimal-time-scaling-part-2-of-3/)
- [ ] [9.4. Time-Optimal Time Scaling (Part 3 of 3)](https://modernrobotics.northwestern.edu/nu-gm-book-resource/chapter-9-autoplay/) *(in Ch. 9 Autoplay)*

### Practical Follow-Up — Ch. 9 (`RTB`)
- [ ] **Run it:** Compare `rtb.jtraj` (smooth bell-shaped joint curve) with `rtb.ctraj` (straight-line hand path). *(See also `quintic_polynomials_planner.py` in [[PythonRobotics Algorithms]]!)*

> [!check]- Example + Solution — Ch. 9 (`jtraj` vs `ctraj`)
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
> jt = rtb.jtraj(q0, q1, 50)                        # joint-space quintic
> p_joint = np.array([panda.fkine(q).t for q in jt.q])
> p_cart = np.array([T.t for T in rtb.ctraj(T0, T1, 50)])  # straight screw path
>
> plt.plot(p_joint[:, 0], p_joint[:, 1], "o-", ms=3, label="jtraj (curved hand)")
> plt.plot(p_cart[:, 0], p_cart[:, 1], "--", lw=2, label="ctraj (straight hand)")
> plt.axis("equal"); plt.grid(True); plt.legend(); plt.title("jtraj vs ctraj"); plt.show()
> ```
> **What you see:** `jtraj` curves outward but keeps every joint smooth; `ctraj` draws a ruler-straight line (great for welding/wiping).

---

← [[MR Part 2 — Jacobians, IK & Closed Chains (Ch. 5–7 + RTB)]]  |  **Next:** [[MR Part 4 — Planning, Control, Grasping & Mobile (Ch. 10–13 + RTB)]]
