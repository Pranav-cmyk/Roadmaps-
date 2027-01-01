# MR Part 1 — C-Space, Frames & FK (Ch. 2–4 + RTB) — Solutions
*Back to note: [[MR Part 1 — C-Space, Frames & FK (Ch. 2–4 + RTB)]] · Rule: spend 30 min first, then close this file and rewrite from memory.*

## Example + Solution — Ch. 2 (DOF & Workspace)

> [!check]- Example + Solution — Ch. 2 (DOF & Workspace)
> ```python
> import numpy as np
> import matplotlib.pyplot as plt
> import roboticstoolbox as rtb
>
> # 1) Every Panda joint adds 1 DOF -> C-space is 7-dimensional
> panda = rtb.models.Panda()
> print("Panda DOF:", panda.n)            # 7
> print("Joint 1 limits (rad):", panda.qlim[:, 0].round(2))
>
> # 2) 2-link arm workspace = every (x, y) the fingertip can reach
> q1 = np.random.uniform(-np.pi / 2, np.pi / 2, 1500)
> q2 = np.random.uniform(0, np.deg2rad(150), 1500)
> x = 0.6 * np.cos(q1) + 0.4 * np.cos(q1 + q2)
> y = 0.6 * np.sin(q1) + 0.4 * np.sin(q1 + q2)
> plt.scatter(x, y, s=3, alpha=0.4); plt.axis("equal"); plt.grid(True)
> plt.title("2R Workspace (limited joints)"); plt.show()
> ```
> **What you see:** `Panda DOF: 7`, plus a crescent-shaped reachable area (task space = `(x, y)` plane; workspace = just the dots the arm can actually touch).


## Example + Solution — Ch. 3 (Frames, Exp & Twists)

> [!check]- Example + Solution — Ch. 3 (Frames, Exp & Twists)
> ```python
> import numpy as np
> import roboticstoolbox as rtb
> from spatialmath import SO3, SE3
>
> # 3.2.3: Matrix exponential e^([w] * theta) builds a rotation directly
> R = SO3.Exp([0, 0, np.pi / 2])          # 90 deg around Z
> print("Is valid SO(3)?", np.allclose(R.R.T @ R.R, np.eye(3)))
>
> # 3.3.1: Chain transforms left-to-right (world -> torso -> camera)
> T_world_torso = SE3.Trans(0, 0, 1.0) * SE3.Rz(90, unit="deg")
> T_torso_cam = SE3.Trans(0.2, 0, 0.4)
> T_world_cam = T_world_torso * T_torso_cam
> print("Camera position in world:", T_world_cam.t.round(3))  # [0, 0.2, 1.4]
>
> # 3.3.2: Real screw axes (twists) of a 6-axis robot arm
> puma = rtb.models.DH.Puma560()
> tw, T0 = puma.twists()
> print("Joint 1 twist (v, w):", tw[0].v.round(2), tw[0].w.round(2))
> ```
> **What you see:** `T_world_torso * T_torso_cam` cancels the middle `torso` frame automatically, and `puma.twists()` prints each joint's screw axis.


## Example + Solution — Ch. 4 (Build & Move an Arm)

> [!check]- Example + Solution — Ch. 4 (Build & Move an Arm)
> ```python
> import roboticstoolbox as rtb
> from roboticstoolbox import ET, Robot
>
> # Chain elementary transforms: go up 0.3m, rotate Z, tilt Y, go 0.4m, tilt Y, go 0.3m
> e = ET.tz(0.3) * ET.Rz() * ET.Ry() * ET.tx(0.4) * ET.Ry() * ET.tx(0.3)
> arm = Robot(e, name="My3R")
>
> T_tip = arm.fkine([0.0, 0.5, -0.5])
> print("My3R hand position (m):", T_tip.t.round(3))
>
> # Same fkine() call works on real robot models:
> panda = rtb.models.Panda()
> print("Panda ready pos (m):  ", panda.fkine(panda.qr).t.round(3))
> # Uncomment to view it in 3D locally:
> # arm.plot([0.0, 0.5, -0.5], backend="pyplot", block=True)
> ```
> **What you see:** `arm.fkine(q)` returns the exact 4×4 hand pose for any joint angles you pass in.

