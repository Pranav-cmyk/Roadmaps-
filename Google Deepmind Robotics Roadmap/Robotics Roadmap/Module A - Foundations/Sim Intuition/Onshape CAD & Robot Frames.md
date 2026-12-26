# Onshape CAD & Robot Frames

Robots (**Berkeley Humanoid Lite**, **SO-101**) start in CAD and export to **URDF / MJCF / USD**. **Onshape** runs free in-browser (zero GPU load). Assigning real material density (`PLA`, `PETG`, `6061 Aluminum`) gives exact mass, CoM, and inertia before printing.

**Read / clone:** [Onshape Learning Center (Free Official Courses)](https://learn.onshape.com/) · [Berkeley Humanoid Lite Assets (Onshape → URDF → MJCF/USD pipeline!)](https://github.com/HybridRobotics/Berkeley-Humanoid-Lite-Assets)

### Daily milestones

- [ ] **Day 1 (~40 min) — Sketches & Parts:** [Onshape4FTC Pt. 1](https://www.youtube.com/watch?v=UHU5yu860gc) + Sketches/Extrude in [Onshape Learning Center](https://learn.onshape.com/). *Focus:* fully constrained (black) sketches, parametric dims, extrude/fillet. *Done:* link sketch resizes cleanly with `L`.
- [ ] **Day 2 (~45 min) — Assemblies & Inertia:** [Onshape Pt. 2](https://www.youtube.com/watch?v=CbCQCB2ts28) + layout/assembly in [Robot Arm Tutorial](https://www.youtube.com/watch?v=BM-IX82N-C0). *Focus:* Mate Connectors at joint origins, Revolute Mates, material density → Mass/CoM/Inertia. *Done:* **Ex 1–2** done w/ Mass Properties logged.
- [ ] **Day 3 (~35 min) — CAD → URDF/MJCF:** First 20m of [Onshape Prototwin](https://www.youtube.com/watch?v=BQ3qsnO2RfY) + browse [Berkeley Humanoid Lite Assets](https://github.com/HybridRobotics/Berkeley-Humanoid-Lite-Assets). *Focus:* Mate Connectors → `<joint origin>`, simplified collision meshes, URDF/MJCF/USD. *Done:* **Ex 3** traces CAD → MJCF XML.

### Try it

- [ ] **Ex 1 (Browser Mastery):** Complete Onshape's *CAD Basics* path (Sketches, Extrude, Constraints, Assemblies, Revolute Mates).

> [!check]- Solution — Ex 1 (Verification Checklist)
> 1. **Fully constrained:** zero blue geometry (`Equal`, `Symmetric`, `Coincident`, `Dimension`).
> 2. **Origin:** base hole at `(0, 0)` (clean exported frame).
> 3. **Parametric:** change `#L` `150 → 200 mm` with zero red errors.
> 4. **Mates:** `Fix` base, moving links on **Revolute Mate** (not `Fastened`).
> 5. **Limits:** `Min = -90°`, `Max = +90°`.

- [ ] **Ex 2 (Design a 2-DOF Arm):** Model a simple 2-link arm with two revolute joints, assign materials, and inspect the **Mass Properties** panel (CoM + moments of inertia).

> [!check]- Solution — Ex 2 (Reference Dimensions & Inertia Sanity Check)
> Two links: `L = 200 mm`, `width = 24 mm`, `thickness = 12 mm`, pivot holes `Ø6 mm`. Compare `6061 Aluminum` (~2,700 kg/m³) vs `ABS/PLA` (~1,040–1,240 kg/m³) in **Display mass properties** (mass ~2.2–2.6× heavier; CoM near `(100 mm, 0, 0)`; take inertia about the **joint Mate Connector**). Hand check (`m=0.15 kg`, `L=0.20 m` pivoted at end): $I_z \approx \frac{1}{3}mL^2 = \mathbf{0.0020\,\text{kg}\cdot\text{m}^2}$.

- [ ] **Ex 3 (Study Real Humanoid CAD):** Inspect the repo structure of `Berkeley-Humanoid-Lite-Assets` to see how a real open-source humanoid converts Onshape assemblies into **URDF & MJCF** files for MuJoCo and Isaac Sim.

> [!check]- Solution — Ex 3 (What to Look For in `Berkeley-Humanoid-Lite-Assets`)
> 1. **`onshape-to-robot` JSON:** maps Mate Connectors → link tree & joint names.
> 2. **Visual vs Collision meshes:** detailed STLs/OBJs vs simplified primitives (fast, snag-free contacts).
> 3. **Format trifecta:** **URDF** (ROS 2 / RViz2 / MoveIt 2) · **MJCF `.xml`** (MuJoCo / `mujoco_playground`) · **USD** (Isaac Sim / Isaac Lab).

---

← [[Procedural Physics & Neural Nets (Sebastian Lague)]]  |  **Next:** [[Perceptron & Gradient Descent]] — Begin coding the learning side from a single perceptron and gradient descent.
