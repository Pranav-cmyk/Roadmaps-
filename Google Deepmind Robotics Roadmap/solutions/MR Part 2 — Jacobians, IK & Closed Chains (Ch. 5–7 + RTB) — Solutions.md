# MR Part 2 — Jacobians, IK & Closed Chains (Ch. 5–7 + RTB) — Solutions
*Back to note: [[MR Part 2 — Jacobians, IK & Closed Chains (Ch. 5–7 + RTB)]] · Rule: spend 30 min first, then close this file and rewrite from memory.*

## Example + Solution — Ch. 5 (`J`, `τ = JᵀF` & Singularities)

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


## Example + Solution — Ch. 6 (Numerical vs Analytic IK)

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


## Example + Solution — Ch. 7 (4-Bar Loop Closure)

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

