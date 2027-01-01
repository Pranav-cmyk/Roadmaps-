# Onshape CAD & Robot Frames

*1-Week Module · Module A (Sim Intuition) · Goal: Model a parametric 2-DOF arm in Onshape and trace its CAD → URDF/MJCF/USD export*

## 1. Introduction

Real robots (**Berkeley Humanoid Lite**, **SO-101**) start in **CAD** (3D mechanical design software) and export to **URDF / MJCF / USD** simulator files. **Onshape** runs free in-browser with zero GPU load, and assigning real material density (`PLA`, `PETG`, `6061 Aluminum`) gives exact mass, center of mass, and inertia before you print a single part. This module links mechanical design straight to the simulator XML files used across Stages 2–5 of the **Sim → Humanoid** progression.

**Read / clone:** [Onshape Learning Center (Free Official Courses)](https://learn.onshape.com/) · [Berkeley Humanoid Lite Assets (Onshape → URDF → MJCF/USD pipeline!)](https://github.com/HybridRobotics/Berkeley-Humanoid-Lite-Assets)

## 2. Quickstart — Jump Straight to What We're Building

Sanity-check a 200 mm robot link's rotational inertia about its pivot joint before opening CAD:

```python
m, L = 0.15, 0.20  # 150 g link, 20 cm long
print(f"Pivot inertia Iz ≈ (1/3) * m * L^2 = {(1/3) * m * L**2:.4f} kg·m²")
```

**Expected output:** `Pivot inertia Iz ≈ (1/3) * m * L^2 = 0.0020 kg·m²`

## 3. Daily Milestones (1-Week Module)

### Day 1 (~40 min) — Sketches & Parts

- [ ] Watch [Onshape4FTC Pt. 1](https://www.youtube.com/watch?v=UHU5yu860gc) + Sketches/Extrude in [Onshape Learning Center](https://learn.onshape.com/).
- [ ] Practice fully constrained (black) sketches, parametric dimensions (`#L`), extrude, and fillet.
- [ ] Check done: your link sketch resizes cleanly when you change length `L`.

> **Why it matters:** Unconstrained blue sketches drift and break assemblies; parametric dimensions let you tune link lengths without redrawing.

### Day 2 (~45 min) — Assemblies & Inertia

- [ ] Watch [Onshape Pt. 2](https://www.youtube.com/watch?v=CbCQCB2ts28) + layout/assembly in [Robot Arm Tutorial](https://www.youtube.com/watch?v=BM-IX82N-C0) *(cap at `<= 45m` slice)*.
- [ ] Place Mate Connectors (coordinate frames) at joint origins, add Revolute Mates (hinges), and assign material density to inspect Mass, CoM (center of mass), and Inertia.
- [ ] Finish **Ex 1–2** with Mass Properties logged.

> **Why it matters:** Simulators behave wildly wrong if link mass or inertia is guessed — accurate CAD density transfers cleanly to sim-to-real.

**Try it:**

- [ ] **Ex 1 (Browser Mastery):** Complete Onshape's *CAD Basics* path (Sketches, Extrude, Constraints, Assemblies, Revolute Mates).

> [!check]- Solution — Ex 1 (Verification Checklist)
> 1. **Fully constrained:** zero blue geometry (`Equal`, `Symmetric`, `Coincident`, `Dimension`).
> 2. **Origin:** base hole at `(0, 0)` (clean exported frame).
> 3. **Parametric:** change `#L` `150 → 200 mm` with zero red errors.
> 4. **Mates:** `Fix` base, moving links on **Revolute Mate** (not `Fastened`).
> 5. **Limits:** `Min = -90°`, `Max = +90°`.

- [ ] **Ex 2 (Design a 2-DOF Arm):** Model a simple 2-link arm with two revolute (hinge) joints (`2-DOF` = 2 degrees of freedom), assign materials, and inspect the **Mass Properties** panel (CoM + moments of inertia).

> [!check]- Solution — Ex 2 (Reference Dimensions & Inertia Sanity Check)
> Two links: `L = 200 mm`, `width = 24 mm`, `thickness = 12 mm`, pivot holes `Ø6 mm`. Compare `6061 Aluminum` (~2,700 kg/m³) vs `ABS/PLA` (~1,040–1,240 kg/m³) in **Display mass properties** (mass ~2.2–2.6× heavier; CoM near `(100 mm, 0, 0)`; take inertia about the **joint Mate Connector**). Hand check (`m=0.15 kg`, `L=0.20 m` pivoted at end): $I_z \approx \frac{1}{3}mL^2 = \mathbf{0.0020\,\text{kg}\cdot\text{m}^2}$.

### Day 3 (~35 min) — CAD → URDF/MJCF

- [ ] Watch the first 20m of [Onshape Prototwin](https://www.youtube.com/watch?v=BQ3qsnO2RfY) + browse [Berkeley Humanoid Lite Assets](https://github.com/HybridRobotics/Berkeley-Humanoid-Lite-Assets).
- [ ] Map Mate Connectors → `<joint origin>`, simplified collision meshes (fast snag-free contact shapes), and the `URDF`/`MJCF`/`USD` trio.
- [ ] Finish **Ex 3** tracing CAD → MJCF XML.

> **Why it matters:** Understanding how mechanical assemblies turn into simulator XML saves hours when importing custom grippers or arms.

**Try it:**

- [ ] **Ex 3 (Study Real Humanoid CAD):** Inspect the repo structure of `Berkeley-Humanoid-Lite-Assets` to see how a real open-source humanoid converts Onshape assemblies into **URDF & MJCF** files for MuJoCo and Isaac Sim.

> [!check]- Solution — Ex 3 (What to Look For in `Berkeley-Humanoid-Lite-Assets`)
> 1. **`onshape-to-robot` JSON:** maps Mate Connectors → link tree & joint names.
> 2. **Visual vs Collision meshes:** detailed STLs/OBJs vs simplified primitives (fast, snag-free contacts).
> 3. **Format trifecta:** **URDF** (ROS 2 / RViz2 / MoveIt 2) · **MJCF `.xml`** (MuJoCo / `mujoco_playground`) · **USD** (Isaac Sim / Isaac Lab).

## 4. Key Terms Used

| Term / Symbol | Plain-English meaning |
|---|---|
| `CAD` | Computer-Aided Design: software for drawing exact 3D mechanical parts |
| `URDF` | Unified Robot Description Format (XML robot file for ROS 2 / RViz2 / MoveIt 2) |
| `MJCF` | MuJoCo XML format for fast physics simulation |
| `USD` | Universal Scene Description (scene/robot format for Isaac Sim / Isaac Lab) |
| `DOF` | Degrees of Freedom: number of independent joints/motions |
| `CoM` | Center of Mass: the balance point where a part's weight averages out |
| `I_z` / Inertia | Rotational inertia (`kg·m²`): how hard it is to spin a link around an axis |
| `Mate Connector` | Named coordinate frame attached to a part (becomes a joint origin on export) |
| `Revolute Mate` | Hinge-style joint allowing rotation around one axis |
| `STL` / `OBJ` | 3D triangle mesh files used for visual shapes and collision geometry |
| `Ø` | Diameter symbol (e.g., `Ø6 mm` means a 6 mm wide hole) |

## 5. Next Module

← [[Procedural Physics & Neural Nets (Sebastian Lague)]]  |  **Next:** [[Perceptron & Gradient Descent]] — Begin coding the learning side from a single perceptron and gradient descent.
