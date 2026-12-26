# Physics Core (Feynman High-ROI Highlights)

Skip non-mechanics Vol. 1 chapters for now. Focus on **torques, inertia, balance, impacts, and vibrations**.

> Carried over from green notes: `Atoms in motion`, `Basic Physics`, `The relation of physics to other sciences`, `Conservation of energy`, and active Week 7 `Gravitation` / `Probability`.

## High-ROI Chapters

- [x] Vol 1 Ch. 1–4: Atoms, Basic Physics, Energy Conservation
- [ ] **Vol 1 Ch. 9 — Newton's Laws of Dynamics:** $F = ma$, numerical stepping!
- [ ] **Vol 1 Ch. 10 — Conservation of Momentum:** Impacts, foot-strike impulses, rocket/thruster intuition
- [ ] **Vol 1 Ch. 18–20 — Rotation in 2D/3D & Moment of Inertia:** Why heavy distal legs kill humanoid agility!
- [ ] **Vol 1 Ch. 21–24 — Harmonic Oscillator, Resonance & Transients:** Why robot frames shake and how PID avoids exciting structural resonance
- [ ] **Vol 2 (Later, with Module C) — Electromagnetism & Motors:** Inductance, back-EMF, torque = $K_t \cdot I$

### Moment of Inertia & Humanoid Legs

A 1 kg motor at the **hip** ($r = 0.05\,\text{m}$) adds $mr^2 = 0.0025\,\text{kg}\cdot\text{m}^2$. At the **ankle** ($r = 0.7\,\text{m}$), it jumps to $0.49\,\text{kg}\cdot\text{m}^2$ — **196× harder to swing**. That's why humanoids mount motors near the hips with belt/tendon/linkage drives.

**Read / clone:** [The Feynman Lectures on Physics (Online, Free)](https://www.feynmanlectures.caltech.edu/) · [Your Legacy Complete Feynman Folder](../../Foundations/Feynman's%20Lectures/)

### Daily milestones

- [ ] **Day 1 (~40 min) — Newton & Momentum:** [MIT 8.01SC Intro](https://www.youtube.com/watch?v=F3N5EkMX_ks) + skim [Week 1](https://www.youtube.com/watch?v=i4u7SZjoAs4) + Vol 1 Ch. 9–10 ([Feynman Online](https://www.feynmanlectures.caltech.edu/), [Archive](../../Foundations/Feynman's%20Lectures/)). *Focus:* discrete $F=ma$ stepping & impulse $J = F\Delta t = \Delta p$. *Done:* Ch. 9–10 checked off.
- [ ] **Day 2 (~40 min) — Torque & Inertia:** Key parts of [Week 3](https://www.youtube.com/watch?v=dlJtUvRaGdE) + Vol 1 Ch. 18–20. *Focus:* $\tau = r \times F$, $I = \sum m_i r_i^2$, hip-mounted motors. *Done:* **Ex 1** solved & verified.
- [ ] **Day 3 (~45 min) — Oscillations & Balance:** Vol 1 Ch. 21–24 highlights + first 30m of [MIT 6.832 Lec 2](https://www.youtube.com/watch?v=-RRYZ-b9NpI). *Focus:* resonance & CoM inside support polygon. *Done:* **Ex 2** shows CoM crossing foot edge.

### Try it

- [ ] **Ex 1 (Swing Inertia Calc):** Calculate $I = mr^2$ for a 0.5 kg motor at 0.1 m vs 0.6 m from the hip joint. How much extra torque is needed for the same angular acceleration $\ddot{\theta} = 20\,\text{rad/s}^2$?

> [!check]- Solution — Ex 1
> With $I = mr^2$, $\tau = I\ddot{\theta}$ ($m = 0.5\,\text{kg}$, $\ddot{\theta} = 20\,\text{rad/s}^2$):
> - **Hip ($r = 0.1\,\text{m}$):** $I = 0.0050\,\text{kg}\cdot\text{m}^2$, $\tau = \mathbf{0.100\,\text{N}\cdot\text{m}}$
> - **Ankle ($r = 0.6\,\text{m}$):** $I = 0.1800\,\text{kg}\cdot\text{m}^2$, $\tau = \mathbf{3.600\,\text{N}\cdot\text{m}}$
> Moving 6× farther increases $I$ and $\tau$ by **$36\times$** (**`+3.500 N·m`** extra).

- [ ] **Ex 2 (Center of Mass):** Compute the 2D Center of Mass (CoM) of a simplified 3-link stick-figure humanoid (torso + thigh + shin) in Python and draw the support polygon beneath its feet. Watch when it tips over!

> [!check]- Solution — Ex 2
> ```python
> import numpy as np, matplotlib.pyplot as plt
> def compute_com(links):
>     total_m = sum(m for _, m, _, _ in links)
>     return sum(m * x for _, m, x, _ in links) / total_m, sum(m * y for _, m, _, y in links) / total_m, total_m
> foot_min, foot_max = -0.10, 0.12
> upright = [("torso", 10.0, 0.05, 0.90), ("thigh", 3.0, 0.02, 0.50), ("shin", 1.5, 0.00, 0.20)]
> tilted  = [("torso", 10.0, 0.20, 0.85), ("thigh", 3.0, 0.02, 0.50), ("shin", 1.5, 0.00, 0.20)]
> for name, pose in [("upright", upright), ("tilted", tilted)]:
>     cx, cy, M = compute_com(pose)
>     print(f"{name:8s}: M={M:.1f} kg  CoM=({cx:.4f}, {cy:.4f}) m  -> {'STABLE' if foot_min <= cx <= foot_max else 'TIPS OVER!'}")
> fig, ax = plt.subplots()
> ax.hlines(0, foot_min, foot_max, colors="green", linewidth=6, label="support polygon")
> for label, pose, col in [("upright", upright, "tab:blue"), ("tilted", tilted, "tab:red")]:
>     xs, ys = [0.0] + [p[2] for p in reversed(pose)], [0.0] + [p[3] for p in reversed(pose)]
>     cx, cy, _ = compute_com(pose)
>     ax.plot(xs, ys, "o-", color=col, label=label); ax.plot([cx, cx], [cy, 0], "--", color=col); ax.scatter([cx], [cy], s=120, color=col, marker="X")
> ax.set_aspect("equal"); ax.grid(True); ax.legend(); ax.set_title("Humanoid CoM vs Support Polygon"); plt.show()
> ```
> Output: `upright` `CoM=(0.0386, 0.7448)` → `STABLE` · `tilted` `CoM=(0.1421, 0.7103)` → `TIPS OVER!` (past `+0.12 m`).

---

← [[Probability & Estimation]]  |  **Next:** [[Statistics & ML Math (ISLP)]] — Use statistics to tell real policy improvements apart from random noise.
