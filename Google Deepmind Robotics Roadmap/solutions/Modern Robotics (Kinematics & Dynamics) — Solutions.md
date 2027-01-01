# Modern Robotics (Kinematics & Dynamics) — Solutions
*Back to note: [[Modern Robotics (Kinematics & Dynamics)]] · Rule: spend 30 min first, then close this file and rewrite from memory.*

## Solution — Sanity Check

> [!check]- Solution — Sanity Check
> ```python
> import roboticstoolbox as rtb
> from spatialmath import SE3
> panda = rtb.models.Panda()
> T = panda.fkine(panda.qr)
> print("Panda qr pose:\n", T)
> print("Position (m):", T.t.round(4))
> ```
> **Expected:** prints a 4×4 `SE3` matrix with position `[0.484, 0.0, 0.4126]` m (roughly half a meter in front of the base).

