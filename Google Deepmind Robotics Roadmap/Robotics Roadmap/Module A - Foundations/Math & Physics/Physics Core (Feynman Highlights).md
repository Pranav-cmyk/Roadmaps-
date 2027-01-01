# Physics Core (Feynman High-ROI Highlights)

*1-Week Module · Module A (Math & Physics) · Goal: Apply torque, inertia, momentum, and CoM balance directly to humanoid design*

## 1. Introduction

Skip non-mechanics Vol. 1 chapters for now and focus only on the physics that governs moving robots: **torques, inertia, balance, impacts, and vibrations**.

**How this builds toward Sim → Humanoid:** A 1 kg motor at the **hip** ($r = 0.05\,\text{m}$) adds $mr^2 = 0.0025\,\text{kg}\cdot\text{m}^2$. At the **ankle** ($r = 0.7\,\text{m}$), it jumps to $0.49\,\text{kg}\cdot\text{m}^2$ — **196× harder to swing**. That's why humanoids mount motors near the hips with belt/tendon/linkage drives and keep their `CoM` inside the `support polygon`.

> Carried over from green notes: `Atoms in motion`, `Basic Physics`, `The relation of physics to other sciences`, `Conservation of energy`, and active Week 7 `Gravitation` / `Probability`.

**High-ROI Chapters:**

- [x] Vol 1 Ch. 1–4: Atoms, Basic Physics, Energy Conservation
- [ ] **Vol 1 Ch. 9 — Newton's Laws of Dynamics:** $F = ma$ (`F` = force, `m` = mass, `a` = acceleration), numerical stepping!
- [ ] **Vol 1 Ch. 10 — Conservation of Momentum:** Impacts, foot-strike impulses, rocket/thruster intuition
- [ ] **Vol 1 Ch. 18–20 — Rotation in 2D/3D & Moment of Inertia:** Why heavy `distal` (far-from-hip) legs kill humanoid agility!
- [ ] **Vol 1 Ch. 21–24 — Harmonic Oscillator, Resonance & Transients:** Why robot frames shake and how `PID` (feedback control) avoids exciting structural resonance
- [ ] **Vol 2 (Later, with Module C) — Electromagnetism & Motors:** Inductance, `back-EMF` (opposing voltage), torque = $K_t \cdot I$ (`K_t` = torque constant, `I` = current)

**Read / clone:** [The Feynman Lectures on Physics (Online, Free)](https://www.feynmanlectures.caltech.edu/) · [Your Legacy Complete Feynman Folder](../../Foundations/Feynman's%20Lectures/)

---

## 2. Quickstart — Jump Straight to What We're Building

See in 5 lines why a 0.5 kg motor moved from hip (`0.1 m`) to ankle (`0.6 m`) takes **36× more torque** to swing:

```python
m, alpha = 0.5, 20.0  # kg, rad/s^2
for name, r in [("hip", 0.1), ("ankle", 0.6)]:
    I = m * r**2
    print(f"{name:5s}: I={I:.4f} kg*m^2 | torque={I * alpha:.3f} N*m")
```

**Expected output:** `hip  : I=0.0050 kg*m^2 | torque=0.100 N*m` · `ankle: I=0.1800 kg*m^2 | torque=3.600 N*m`

---

## 3. Daily Milestones (1-Week Module)

### Day 1 (~40 min) — Newton & Momentum

- [ ] Watch [MIT 8.01SC Intro](https://www.youtube.com/watch?v=F3N5EkMX_ks) and skim Part 1 (<= 25 min) of [Week 1](https://www.youtube.com/watch?v=i4u7SZjoAs4)
- [ ] Read Vol 1 Ch. 9–10 ([Feynman Online](https://www.feynmanlectures.caltech.edu/), [Archive](../../Foundations/Feynman's%20Lectures/))
- [ ] Check off Ch. 9–10 above

> **Why it matters:** Explains discrete $F=ma$ stepping and impulse $J = F\Delta t = \Delta p$ (`J` = impulse, `Δt` = impact time, `Δp` = momentum change) behind foot strikes and collisions.

---

### Day 2 (~40 min) — Torque & Inertia

- [ ] Watch key parts (<= 30 min) of [Week 3](https://www.youtube.com/watch?v=dlJtUvRaGdE)
- [ ] Read Vol 1 Ch. 18–20 highlights
- [ ] Solve & verify **Ex 1** below

> **Why it matters:** Shows why $\tau = r \times F$ (`τ` = torque) and $I = \sum m_i r_i^2$ (`I` = moment of inertia) push humanoid designers to mount heavy motors at the hip.

**Try it:**

- [ ] **Ex 1 (Swing Inertia Calc):** Calculate $I = mr^2$ (`I` = moment of inertia) for a 0.5 kg motor at 0.1 m vs 0.6 m from the hip joint. How much extra torque is needed for the same angular acceleration $\ddot{\theta} = 20\,\text{rad/s}^2$ (`θ̈` = angular acceleration)?

> [!check]- Solution — Ex 1
> With $I = mr^2$, $\tau = I\ddot{\theta}$ ($m = 0.5\,\text{kg}$, $\ddot{\theta} = 20\,\text{rad/s}^2$):
> - **Hip ($r = 0.1\,\text{m}$):** $I = 0.0050\,\text{kg}\cdot\text{m}^2$, $\tau = \mathbf{0.100\,\text{N}\cdot\text{m}}$
> - **Ankle ($r = 0.6\,\text{m}$):** $I = 0.1800\,\text{kg}\cdot\text{m}^2$, $\tau = \mathbf{3.600\,\text{N}\cdot\text{m}}$
> Moving 6× farther increases $I$ and $\tau$ by **$36\times$** (**`+3.500 N·m`** extra).

---

### Day 3 (~45 min) — Oscillations & Balance

- [ ] Read Vol 1 Ch. 21–24 highlights
- [ ] Watch Part 1 (0:00–0:30, <= 55 min) of [MIT 6.832 Lec 2](https://www.youtube.com/watch?v=-RRYZ-b9NpI)
- [ ] Run **Ex 2** and watch the `CoM` (center of mass) cross the foot edge

> **Why it matters:** Connects structural resonance and keeping the `CoM` inside the `support polygon` (foot footprint) so robots stay balanced instead of wobbling or tipping.

**Try it:**

- [ ] **Ex 2 (Center of Mass):** Compute the 2D Center of Mass (`CoM`) of a simplified 3-link stick-figure humanoid (torso + thigh + shin) in Python and draw the `support polygon` (foot footprint) beneath its feet. Watch when it tips over!

> [!check]- Solution — Ex 2
> ```python
> import numpy as np, matplotlib.pyplot as plt
> def compute_com(links):
>     total_m = sum(m for _, m, _, _ in links)  # sum of all link masses
>     return sum(m * x for _, m, x, _ in links) / total_m, sum(m * y for _, m, _, y in links) / total_m, total_m
> foot_min, foot_max = -0.10, 0.12  # support polygon bounds (m)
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

## 4. Key Terms Used

| Term / Symbol | Plain-English meaning |
|---|---|
| `ROI` | Return on Investment (highest-value chapters for robotics right now) |
| `F`, `m`, `a` | Force (N), mass (kg), and linear acceleration (m/s²) |
| `J`, `Δt`, `Δp` | Impulse (`F·Δt`), impact duration, and change in momentum (`p = m·v`) |
| `τ` / `r × F` | Torque (twisting force, N·m) = lever arm `r` crossed with force `F` |
| `I` / `mr²` | Moment of inertia (resistance to spinning; grows with distance squared) |
| `θ̈` | Angular acceleration (how fast spin speed changes, in rad/s²) |
| `K_t` / `I` (motor) | Motor torque constant / electric current (`τ = K_t · I`) |
| `back-EMF` | Opposing voltage generated by a spinning motor |
| `PID` | Proportional-Integral-Derivative feedback controller |
| `CoM` | Center of Mass (average balance point of all robot link masses) |
| `support polygon` | Ground footprint under the feet (stays upright while `CoM` stays inside) |
| `distal` | Far from the body/hip (e.g., ankle or wrist — hurts agility if heavy) |

---

## 5. Next Module

← [[Probability & Estimation]]  |  **Next:** [[Statistics & ML Math (ISLP)]] — Use statistics to tell real policy improvements apart from random noise.
