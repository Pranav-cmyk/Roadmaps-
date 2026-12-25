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

### Watch & learn

1. **Mechanics Lectures:** Pair your Feynman reading highlights with [MIT 8.01SC Classical Mechanics — Intro](https://www.youtube.com/watch?v=F3N5EkMX_ks) and [Week 1 (Kinematics & Vectors)](https://www.youtube.com/watch?v=i4u7SZjoAs4) through [Week 3 (Forces & Momentum)](https://www.youtube.com/watch?v=dlJtUvRaGdE).
2. **Robotics Dynamics Preview:** Once Newtonian force/torque feels intuitive, watch [MIT 6.832 Underactuated Robotics — Lecture 2 (Simple Pendulum)](https://www.youtube.com/watch?v=-RRYZ-b9NpI) to see the exact same physics turn into robot equations of motion.

### Try it

- [ ] **Ex 1 (Swing Inertia Calc):** Calculate $I = mr^2$ for a 0.5 kg motor at 0.1 m vs 0.6 m from the hip joint. How much extra torque is needed for the same angular acceleration $\ddot{\theta} = 20\,\text{rad/s}^2$?
- [ ] **Ex 2 (Center of Mass):** Compute the 2D Center of Mass (CoM) of a simplified 3-link stick-figure humanoid (torso + thigh + shin) in Python and draw the support polygon beneath its feet. Watch when it tips over!

---

← [[Probability & Estimation]]  |  **Next:** [[Statistics & ML Math (ISLP)]] — Use statistics to tell real policy improvements apart from random noise.
