# Physics Core (Feynman High-ROI Highlights)

You **do NOT** need all 51 Vol. 1 lectures (skip Special Relativity, Color Vision, Kinetic Theory for now!). Keep only the mechanics lectures that explain **torques, inertia, balance, impacts, and vibrations** in real robots.

> Carried over from your completed green notes: `Atoms in motion`, `Basic Physics`, `The relation of physics to other sciences`, `Conservation of energy`, and active Week 7 work on `Gravitation` / `Probability`.

## Only the High-ROI Robotics Chapters

- [x] Vol 1 Ch. 1–4: Atoms, Basic Physics, Energy Conservation
- [ ] **Vol 1 Ch. 9 — Newton's Laws of Dynamics:** $F = ma$, numerical stepping!
- [ ] **Vol 1 Ch. 10 — Conservation of Momentum:** Impacts, foot-strike impulses, rocket/thruster intuition
- [ ] **Vol 1 Ch. 18–20 — Rotation in 2D/3D & Moment of Inertia:** Why heavy distal legs kill humanoid agility!
- [ ] **Vol 1 Ch. 21–24 — Harmonic Oscillator, Resonance & Transients:** Why robot frames shake and how PID avoids exciting structural resonance
- [ ] **Vol 2 (Later, with Module C) — Electromagnetism & Motors:** Inductance, back-EMF, torque = $K_t \cdot I$

### Moment of Inertia & Humanoid Legs

Suppose a humanoid leg weighs 5 kg. If you put a 1 kg motor at the **hip** ($r = 0.05\,\text{m}$), its inertia contribution is $mr^2 = 0.0025\,\text{kg}\cdot\text{m}^2$.
Put that *same* 1 kg motor at the **ankle** ($r = 0.7\,\text{m}$), and its inertia jumps to $0.49\,\text{kg}\cdot\text{m}^2$ — **196× harder to swing fast!** That's why Figure, Tesla Optimus, Unitree G1, and Berkeley Humanoid Lite mount motors near the hips and use belt/tendon/linkage drives.

**Read / clone:** [The Feynman Lectures on Physics (Online, Free)](https://www.feynmanlectures.caltech.edu/) · [Your Legacy Complete Feynman Folder](../../Foundations/Feynman's%20Lectures/) *(archived safely — browse anytime for curiosity)*

### Daily milestones

- [ ] **Day 1 (~40 min) — Newton's Laws, Forces & Momentum:** Watch [MIT 8.01SC Classical Mechanics — Intro](https://www.youtube.com/watch?v=F3N5EkMX_ks) and skim [Week 1 (Kinematics & Vectors)](https://www.youtube.com/watch?v=i4u7SZjoAs4) (vector decomposition) + read Vol 1 Ch. 9–10 at [The Feynman Lectures on Physics (Online, Free)](https://www.feynmanlectures.caltech.edu/) (your archive copy is at [Your Legacy Complete Feynman Folder](../../Foundations/Feynman's%20Lectures/)).
	- **Learn specifically:** How Feynman derives discrete time-stepping from $F = ma$, and how impulse $J = F\Delta t = \Delta p$ governs robot foot-strike impacts.
	- **Done when:** Vol 1 Ch. 9–10 are checked off above.
- [ ] **Day 2 (~40 min) — Rotation, Torque & Inertia:** Watch key segments of [Week 3 (Forces & Momentum)](https://www.youtube.com/watch?v=dlJtUvRaGdE) and read Vol 1 Ch. 18–20 on torque $\tau = r \times F$ and moment of inertia $I = \sum m_i r_i^2$.
	- **Learn specifically:** Why placing heavy actuators near the hip instead of the ankle drops rotational inertia quadratically ($r^2$).
	- **Done when:** **Ex 1** is solved on paper and verified in Python.
- [ ] **Day 3 (~45 min) — Oscillations & Robot Dynamics Bridge:** Read Vol 1 Ch. 21–24 highlights (resonance intuition) and watch the first 30 min of [MIT 6.832 Underactuated Robotics — Lecture 2 (Simple Pendulum)](https://www.youtube.com/watch?v=-RRYZ-b9NpI).
	- **Learn specifically:** How Center of Mass (CoM) projection relative to the support polygon dictates static balance and tip-over in humanoids.
	- **Done when:** **Ex 2** runs cleanly and you can visually show the CoM crossing the foot edge.

### Try it

- [ ] **Ex 1 (Swing Inertia Calc):** Calculate $I = mr^2$ for a 0.5 kg motor at 0.1 m vs 0.6 m from the hip joint. How much extra torque is needed for the same angular acceleration $\ddot{\theta} = 20\,\text{rad/s}^2$?

> [!check]- Solution — Ex 1
> Using $I = mr^2$ and $\tau = I\ddot{\theta}$ with $m = 0.5\,\text{kg}$ and $\ddot{\theta} = 20\,\text{rad/s}^2$:
> - **At hip ($r = 0.1\,\text{m}$):**
>   - $I_{\text{hip}} = 0.5 \times (0.1)^2 = \mathbf{0.0050\,\text{kg}\cdot\text{m}^2}$
>   - $\tau_{\text{hip}} = 0.0050 \times 20 = \mathbf{0.100\,\text{N}\cdot\text{m}}$
> - **At ankle ($r = 0.6\,\text{m}$):**
>   - $I_{\text{ankle}} = 0.5 \times (0.6)^2 = \mathbf{0.1800\,\text{kg}\cdot\text{m}^2}$
>   - $\tau_{\text{ankle}} = 0.1800 \times 20 = \mathbf{3.600\,\text{N}\cdot\text{m}}$
>
> **Result:** Moving the motor 6× farther out increases inertia & required torque by **$6^2 = 36\times$** — you need **`+3.500 N·m` extra torque** for the exact same leg swing acceleration!

- [ ] **Ex 2 (Center of Mass):** Compute the 2D Center of Mass (CoM) of a simplified 3-link stick-figure humanoid (torso + thigh + shin) in Python and draw the support polygon beneath its feet. Watch when it tips over!

> [!check]- Solution — Ex 2
> ```python
> import numpy as np
> import matplotlib.pyplot as plt
>
> def compute_com(links):
>     total_m = sum(m for _, m, _, _ in links)
>     cx = sum(m * x for _, m, x, _ in links) / total_m
>     cy = sum(m * y for _, m, _, y in links) / total_m
>     return cx, cy, total_m
>
> foot_min, foot_max = -0.10, 0.12  # support polygon along floor (m)
> upright = [("torso", 10.0, 0.05, 0.90), ("thigh", 3.0, 0.02, 0.50), ("shin", 1.5, 0.00, 0.20)]
> tilted  = [("torso", 10.0, 0.20, 0.85), ("thigh", 3.0, 0.02, 0.50), ("shin", 1.5, 0.00, 0.20)]
>
> for name, pose in [("upright", upright), ("tilted", tilted)]:
>     cx, cy, M = compute_com(pose)
>     status = "STABLE" if foot_min <= cx <= foot_max else "TIPS OVER!"
>     print(f"{name:8s}: M={M:.1f} kg  CoM=({cx:.4f}, {cy:.4f}) m  -> {status}")
>
> # Plot both poses against support polygon
> fig, ax = plt.subplots()
> ax.hlines(0, foot_min, foot_max, colors="green", linewidth=6, label="support polygon")
> for label, pose, col in [("upright", upright, "tab:blue"), ("tilted", tilted, "tab:red")]:
>     xs = [0.0] + [p[2] for p in reversed(pose)]
>     ys = [0.0] + [p[3] for p in reversed(pose)]
>     cx, cy, _ = compute_com(pose)
>     ax.plot(xs, ys, "o-", color=col, label=label)
>     ax.plot([cx, cx], [cy, 0], "--", color=col)
>     ax.scatter([cx], [cy], s=120, color=col, marker="X")
> ax.set_aspect("equal"); ax.grid(True); ax.legend(); ax.set_title("Humanoid CoM vs Support Polygon")
> plt.show()
> ```
> **Expected output:**
> - `upright`: `M = 14.5 kg`, `CoM = (0.0386, 0.7448) m` → **`STABLE`** (inside `[-0.10, +0.12]`)
> - `tilted`: `M = 14.5 kg`, `CoM = (0.1421, 0.7103) m` → **`TIPS OVER!`** (past the toe edge `+0.12 m`)

---

← [[Probability & Estimation]]  |  **Next:** [[Statistics & ML Math (ISLP)]] — Use statistics to tell real policy improvements apart from random noise.
