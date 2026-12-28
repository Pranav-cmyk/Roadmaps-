# MR Part 2 — Jacobians, IK & Closed Chains (Ch. 5–7 + RTB)

> **How to use:** Check off **each lecture video** one at a time, then run the short `robotics-toolbox-python` (`RTB`) follow-up to see velocities, forces, singularities, and IK in action.

---

## Chapter 5 — Velocity Kinematics and Statics

*Big idea: The Jacobian $J(\theta)$ links joint speeds to hand speed ($\dot{x} = J\dot{\theta}$), and $J^\top$ turns hand force into motor torques ($\tau = J^\top F$).*

- [ ] [Chapter 5 Autoplay](https://modernrobotics.northwestern.edu/nu-gm-book-resource/chapter-5-autoplay/) *(optional playlist view)*
- [ ] [Velocity Kinematics and Statics](https://modernrobotics.northwestern.edu/nu-gm-book-resource/velocity-kinematics-and-statics/)
- [ ] [5.1.1. Space Jacobian](https://modernrobotics.northwestern.edu/nu-gm-book-resource/5-1-1-space-jacobian/)
- [ ] [5.1.2. Body Jacobian](https://modernrobotics.northwestern.edu/nu-gm-book-resource/chapter-5-autoplay/) *(in Ch. 5 Autoplay)*
- [ ] [5.2. Statics of Open Chains](https://modernrobotics.northwestern.edu/nu-gm-book-resource/5-2-statics-of-open-chains/)
- [ ] [5.3. Singularities](https://modernrobotics.northwestern.edu/nu-gm-book-resource/5-3-singularities/)
- [ ] [5.4. Manipulability](https://modernrobotics.northwestern.edu/nu-gm-book-resource/5-4-manipulability/)

### Practical Follow-Up — Ch. 5 (`RTB`)
- [ ] **Run it:** Ask `Panda` how hard each motor must push to press down with `10 N`, and compare `manipulability()` folded (`qr`) vs fully straight (`qz`).

> [!check]- Example + Solution — Ch. 5 (`J`, `τ = JᵀF` & Singularities)
> ```python
> import numpy as np
> import roboticstoolbox as rtb
>
> panda = rtb.models.Panda()
> J = panda.jacob0(panda.qr)                 # 6x7: rows are [vx, vy, vz, wx, wy, wz]
> F_down = np.array([0, 0, -10.0, 0, 0, 0])  # push straight down with 10 N
> tau = J.T @ F_down                         # motor torques required
> print("Torques (Nm):", np.round(tau, 2))
>
> # Higher manipulability = easier to move in every direction
> print("Ready pose manip:   ", round(panda.manipulability(panda.qr), 4))
> print("Straight pose manip:", round(panda.manipulability(panda.qz), 4))
> ```
> **What you see:** One line `J.T @ F_down` gives all 7 motor torques, and stretching the arm straight (`qz`) kills manipulability (near a singularity!).

---

## Chapter 6 — Inverse Kinematics

*Big idea: The reverse of FK — pick where you want the hand (`T`), and solve for the joint angles (`q`) that get it there.*

- [ ] [Chapter 6 Autoplay](https://modernrobotics.northwestern.edu/nu-gm-book-resource/chapter-6-autoplay/) *(optional playlist view)*
- [ ] [Inverse Kinematics of Open Chains](https://modernrobotics.northwestern.edu/nu-gm-book-resource/inverse-kinematics-of-open-chains/)
- [ ] [6.2. Numerical Inverse Kinematics (Part 1 of 2)](https://modernrobotics.northwestern.edu/nu-gm-book-resource/6-2-numerical-inverse-kinematics-part-1-of-2/)
- [ ] [6.2. Numerical Inverse Kinematics (Part 2 of 2)](https://modernrobotics.northwestern.edu/nu-gm-book-resource/6-2-numerical-inverse-kinematics-part-2-of-2/)

### Practical Follow-Up — Ch. 6 (`RTB`)
- [ ] **Run it:** Pick a target pose pointing straight down, solve it numerically on `Panda` (`ik_LM`), and solve it analytically (exact formula!) on `Puma560` (`ikine_a`).

> [!check]- Example + Solution — Ch. 6 (Numerical vs Analytic IK)
> ```python
> import numpy as np
> import roboticstoolbox as rtb
> from spatialmath import SE3
>
> # Numerical IK on 7-DOF Panda (Levenberg-Marquardt = damped Newton-Raphson)
> panda = rtb.models.Panda()
> goal = SE3.Trans(0.6, -0.3, 0.1) * SE3.OA([0, 1, 0], [0, 0, -1])
> sol = panda.ik_LM(goal)
> err_mm = np.linalg.norm(panda.fkine(sol.q).t - goal.t) * 1000
> print(f"Panda IK success={sol.success} | error={err_mm:.3f} mm")
>
> # Analytic (closed-form) IK on 6-DOF Puma560 — choose elbow/wrist branch "lun"
> puma = rtb.models.DH.Puma560()
> T = puma.fkine([0.1, 0.2, 0.3, 0.4, 0.5, 0.6])
> sol_a = puma.ikine_a(T, config="lun")
> print(f"Puma analytic success={sol_a.success}")
> ```
> **What you see:** `ik_LM` converges on any arm in a few iterations; `ikine_a` computes an exact closed-form pose for arms with a spherical wrist.

---

## Chapter 7 — Kinematics of Closed Chains

*Big idea: Some robots form loops (4-bar linkages, Stewart platforms, parallel humanoid ankles) so their joints must obey a loop-closure equation `f(q) = 0`.*

- [ ] [Chapter 7 Autoplay](https://modernrobotics.northwestern.edu/nu-gm-book-resource/kinematics-of-closed-chains/) *(single video)*
- [ ] [Kinematics of Closed Chains](https://modernrobotics.northwestern.edu/nu-gm-book-resource/kinematics-of-closed-chains/)

### Practical Follow-Up — Ch. 7 (NumPy/SciPy)
*Why a robot cares:* Humanoid ankles and quadruped knees use closed loops — `scipy.optimize.root` is just a tiny solver that nudges angles until the loop gap hits zero (`RTB` only models open/branched trees).
- [ ] **Run it:** Solve a classic 4-bar linkage loop equation in 10 lines with `scipy.optimize.root`.

> [!check]- Example + Solution — Ch. 7 (4-Bar Loop Closure)
> ```python
> import numpy as np
> from scipy.optimize import root
>
> d, a, b, c = 4.0, 2.0, 4.0, 3.0   # base, crank, coupler, rocker lengths
> th1 = np.deg2rad(40.0)            # input motor angle
>
> def gap(angles):
>     th2, th3 = angles
>     return np.array([
>         a * np.cos(th1) + b * np.cos(th2) - (d + c * np.cos(th3)),
>         a * np.sin(th1) + b * np.sin(th2) - c * np.sin(th3),
>     ])
>
> res = root(gap, x0=np.deg2rad([30, 90]))
> print("Closed! th2, th3 (deg):", np.round(np.rad2deg(res.x), 2))
> print("Tip gap (m):", f"{np.linalg.norm(res.fun):.2e}")
> ```
> **What you see:** When the gap hits `~0`, the loop closes — the exact idea behind parallel humanoid ankles (and MuJoCo equality constraints later in B4!).

---

← [[MR Part 1 — C-Space, Frames & FK (Ch. 2–4 + RTB)]]  |  **Next:** [[MR Part 3 — Dynamics & Trajectories (Ch. 8–9 + RTB)]]
