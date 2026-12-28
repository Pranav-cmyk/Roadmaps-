# MR Part 2 — Jacobians, IK & Closed Chains (Ch. 5–7 + RTB)

> **Intuition:** The Jacobian $J(\theta)$ is the gear ratio between joint speed and hand speed — and its transpose $J^\top$ turns desired hand forces straight into motor torques.

### Daily milestones (4 days · ~40–50 min/day)

- [ ] **Day 5 — Ch. 5A: Space/Body Jacobian & Statics:** Watch [Ch. 5 Autoplay](https://modernrobotics.northwestern.edu/nu-gm-book-resource/chapter-5-autoplay/) (focus on [5.2 Statics](https://modernrobotics.northwestern.edu/nu-gm-book-resource/5-2-statics-of-open-chains/)). *Focus:* `V = J(θ)θ̇`, `τ = JᵀF` (power in = power out). *Done:* **Ex 1** (`jacob0`/`jacobe` + downward push torque on `Panda`).
- [ ] **Day 6 — Ch. 5B: Singularities & Manipulability:** Watch 5.3 Singularities & 5.4 Manipulability inside [Ch. 5 Autoplay](https://modernrobotics.northwestern.edu/nu-gm-book-resource/chapter-5-autoplay/). *Focus:* straight-out arm loses reach direction → `det(J)` / `manipulability` collapses to `0`. *Done:* **Ex 2** (compare `manipulability` folded vs straight).
- [ ] **Day 7 — Ch. 6: Analytic & Numerical Inverse Kinematics:** Watch [Ch. 6 Autoplay](https://modernrobotics.northwestern.edu/nu-gm-book-resource/chapter-6-autoplay/) ([6.2 Numerical IK Part 2](https://modernrobotics.northwestern.edu/nu-gm-book-resource/6-2-numerical-inverse-kinematics-part-2-of-2/)). *Focus:* `ik_LM` (damped Newton / Levenberg-Marquardt) vs `ikine_a` (exact closed-form for spherical wrist), multiple seeds & joint limits. *Done:* **Ex 3** (`Panda` pick pose + `Puma560` analytic check).
- [ ] **Day 8 — Ch. 7: Closed Chains (Why Ankles & Quadrupeds Loop):** Watch [Kinematics of Closed Chains](https://modernrobotics.northwestern.edu/nu-gm-book-resource/kinematics-of-closed-chains/). *Focus:* loop-closure constraints `f(q) = 0`; *note:* `RTB` models open/branched trees (not closed loops), so real parallel ankles / humanoids use numerical loop constraints here (and MuJoCo equality constraints later in B4). *Done:* **Ex 4** (solve a 4-bar linkage numerically).

### Try it

- [ ] **Ex 1 (Ch. 5A — Hand Velocity & Force Duality):** Compute `jacob0(q)` and `jacobe(q)` on `Panda`, then find the joint torques needed to push straight **down** with `10 N` (`F = [0, 0, -10, 0, 0, 0]`, remembering `RTB`'s `[v, ω]` order!).

> [!check]- Solution — Ex 1
> ```python
> import numpy as np
> import roboticstoolbox as rtb
>
> panda = rtb.models.Panda()
> q = panda.qr
> J0 = panda.jacob0(q)      # 6x7, rows = [vx, vy, vz, wx, wy, wz]
> Je = panda.jacobe(q)      # 6x7 in end-effector frame
> F_world = np.array([0.0, 0.0, -10.0, 0.0, 0.0, 0.0])  # push down 10 N
> tau = J0.T @ F_world
> print("J0 shape:", J0.shape, "| Je shape:", Je.shape)
> print("Joint torques (Nm):", np.round(tau, 3))
> # Sanity check: if hand moves at V = J0 @ qd, motor power == hand power
> qd = np.array([0.1, -0.2, 0.0, 0.15, 0.0, 0.1, 0.0])
> print("Power check | motor:", round(float(tau @ qd), 5), "hand:", round(float(F_world @ (J0 @ qd)), 5))
> ```
> **Expected:** Motor power `tau @ qd` matches hand power `F_world @ (J0 @ qd)` to floating-point precision — that's the entire proof of `τ = JᵀF`.

- [ ] **Ex 2 (Ch. 5B — Singularity Detector):** Measure `panda.manipulability(q)` at the ready pose `panda.qr` vs the straight-up singular pose `panda.qz`, and check the smallest singular value of `jacob0`.

> [!check]- Solution — Ex 2
> ```python
> import numpy as np
> import roboticstoolbox as rtb
>
> panda = rtb.models.Panda()
> for name, q in [("qr (ready)", panda.qr), ("qz (straight)", panda.qz)]:
>     m = panda.manipulability(q)
>     s = np.linalg.svd(panda.jacob0(q), compute_uv=False)
>     print(f"{name:14s} | manip={m:.4f} | min_sv={s[-1]:.4e}")
> ```
> **Expected:** `qr` has healthy manipulability and non-zero `min_sv`; `qz` drops near zero — that's why naive `pinv(J)` blows up on straight arms.

- [ ] **Ex 3 (Ch. 6 — `Panda` Numerical IK + `Puma560` Analytic IK):** Command `Panda` to reach `(0.6, -0.3, 0.1)` pointing straight down using `ik_LM`, then verify with `fkine`. Also compare `Puma560.ikine_LM` vs exact `ikine_a`!

> [!check]- Solution — Ex 3
> ```python
> import numpy as np
> import roboticstoolbox as rtb
> from spatialmath import SE3
>
> panda = rtb.models.Panda()
> Tep = SE3.Trans(0.6, -0.3, 0.1) * SE3.OA([0, 1, 0], [0, 0, -1])
> sol = panda.ik_LM(Tep)
> print("Panda IK ok:", sol.success, "| pos err (mm):", round(float(np.linalg.norm(panda.fkine(sol.q).t - Tep.t) * 1000), 4))
>
> puma = rtb.models.DH.Puma560()
> q_true = np.array([0.1, 0.2, 0.3, 0.4, 0.5, 0.6])
> T = puma.fkine(q_true)
> sol_a = puma.ikine_a(T, config="lun")
> print("Puma analytic ok:", sol_a.success, "| FK err:", f"{np.linalg.norm(puma.fkine(sol_a.q).A - T.A):.2e}")
> ```
> **Expected:** Both succeed with sub-millimeter error (`ik_LM` solves redundant 7-DOF arms fast; `ikine_a` jumps straight to a chosen elbow/wrist branch `"lun"`).

- [ ] **Ex 4 (Ch. 7 — Planar 4-Bar Loop Closure):** Given crank angle `θ1 = 40°` and link lengths `(d=4, a=2, b=4, c=3)`, solve the closed-loop equation $a e^{i\theta_1} + b e^{i\theta_2} = d + c e^{i\theta_3}$ for `(θ2, θ3)` with `scipy.optimize.root`.

> [!check]- Solution — Ex 4
> ```python
> import numpy as np
> from scipy.optimize import root
>
> d, a, b, c = 4.0, 2.0, 4.0, 3.0
> th1 = np.deg2rad(40.0)
>
> def loop_err(angles):
>     th2, th3 = angles
>     return np.array([
>         a * np.cos(th1) + b * np.cos(th2) - d - c * np.cos(th3),
>         a * np.sin(th1) + b * np.sin(th2) - c * np.sin(th3),
>     ])
>
> res = root(loop_err, x0=np.deg2rad([30.0, 90.0]))
> assert res.success and np.linalg.norm(res.fun) < 1e-10
> print("th2, th3 (deg):", np.round(np.rad2deg(res.x), 2), "| residual:", f"{np.linalg.norm(res.fun):.2e}")
> ```
> **Expected:** Converges in a few iterations with loop-closure residual `< 1e-10` — the exact same pattern used for parallel humanoid ankles!

---

← [[MR Part 1 — C-Space, Frames & FK (Ch. 2–4 + RTB)]]  |  **Next:** [[MR Part 3 — Dynamics & Trajectories (Ch. 8–9 + RTB)]]
