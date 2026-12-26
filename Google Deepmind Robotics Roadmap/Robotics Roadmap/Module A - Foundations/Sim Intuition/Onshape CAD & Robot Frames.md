# Onshape CAD & Robot Frames

Every real robot — including **Berkeley Humanoid Lite** and **SO-101** — is modeled in CAD first, then exported directly to **URDF / MJCF / USD** for ROS 2, MuJoCo, and Isaac Sim. **Onshape** runs 100% free in your browser (zero GPU load!).

### Why Mass & Inertia Matter in CAD

A hollow 3D-printed robot shin and a solid aluminum shin look identical on screen—but their **mass** and **inertia tensor** differ by 10×. In Onshape, assigning material density (`PLA`, `PETG`, `6061 Aluminum`) gives you exact mass & center-of-mass before printing a single gram!

**Read / clone:** [Onshape Learning Center (Free Official Courses)](https://learn.onshape.com/) · [Berkeley Humanoid Lite Assets (Onshape → URDF → MJCF/USD pipeline!)](https://github.com/HybridRobotics/Berkeley-Humanoid-Lite-Assets)

### Daily milestones

- [ ] **Day 1 (~40 min) — Parametric Sketches & Part Studios:** Watch [The Best Beginner Onshape Tutorial for Robotics (Onshape4FTC Pt. 1)](https://www.youtube.com/watch?v=UHU5yu860gc) and complete the Sketches + Extrude lessons in the [Onshape Learning Center (Free Official Courses)](https://learn.onshape.com/).
	- **Learn specifically:** Fully-constrained sketches (black lines vs blue lines!), design dimensions driving hole patterns, and extrude/fillet basics in the browser.
	- **Done when:** Your 2D link sketch is 100% black (fully constrained) and resizes cleanly when you change link length `L`.
- [ ] **Day 2 (~45 min) — Assemblies, Mates & Mass Properties:** Watch [Onshape Tutorial for Absolute Beginners: Part 2](https://www.youtube.com/watch?v=CbCQCB2ts28) and the layout-sketch + assembly sections of [Onshape Robot Arm Tutorial — Layout Sketch to Full Assembly](https://www.youtube.com/watch?v=BM-IX82N-C0).
	- **Learn specifically:** Placing Mate Connectors at exact joint origins, using Revolute Mates (1 DOF hinge), and assigning real material density (`PLA` / `6061 Aluminum`) to read Mass + CoM + Inertia tensor.
	- **Done when:** **Ex 1 and Ex 2** are finished with Mass Properties recorded for your 2-DOF arm.
- [ ] **Day 3 (~35 min) — CAD → URDF / MJCF Pipeline:** Skim [Onshape Prototwin Tutorial for Beginners](https://www.youtube.com/watch?v=BQ3qsnO2RfY) (first 20 min) and inspect the directory layout of [Berkeley Humanoid Lite Assets (Onshape → URDF → MJCF/USD pipeline!)](https://github.com/HybridRobotics/Berkeley-Humanoid-Lite-Assets).
	- **Learn specifically:** How Mate Connectors map straight to `<joint origin>` frames, how collision meshes differ from visual meshes (simplified primitives = 10× faster sim!), and how one CAD export feeds ROS 2, MuJoCo, and Isaac Sim.
	- **Done when:** **Ex 3** is completed and you can trace a link's mass/inertia from CAD into MJCF XML.

### Try it

- [ ] **Ex 1 (Browser Mastery):** Complete Onshape's *CAD Basics* path (Sketches, Extrude, Constraints, Assemblies, Revolute Mates).

> [!check]- Solution — Ex 1 (Verification Checklist)
> Before moving to Ex 2, confirm you can hit all 5 checkpoints inside a single Onshape Document:
> 1. **Sketch fully constrained:** zero blue geometry left (use `Equal`, `Symmetric`, `Coincident`, and `Dimension`).
> 2. **Origin intentional:** place the base hole at the sketch origin `(0, 0)` so exported frames don't sit at random offsets.
> 3. **Parametric edit test:** change link length variable `#L` from `150 mm` → `200 mm` — the part regenerates without red errors.
> 4. **Mate discipline:** fix the base part (`Fix`), connect moving links with **Revolute Mate** (not `Fastened`!), and verify smooth dragging.
> 5. **Joint limits enabled:** set `Min = -90°`, `Max = +90°` inside the Revolute Mate dialog.

- [ ] **Ex 2 (Design a 2-DOF Arm):** Model a simple 2-link arm with two revolute joints, assign materials, and inspect the **Mass Properties** panel (CoM + moments of inertia).

> [!check]- Solution — Ex 2 (Reference Dimensions & Inertia Sanity Check)
> Build two identical rounded-rectangle links (`L = 200 mm`, `width = 24 mm`, `thickness = 12 mm`, pivot holes `Ø6 mm` at ends):
> - Right-click each Part → **Assign material**: compare `6061 Aluminum` (~2,700 kg/m³) vs `ABS/PLA` (~1,040–1,240 kg/m³).
> - Click the **Display mass properties** scale icon (bottom-right) and record:
>   - **Mass** (should be ~2.2–2.6× heavier in Aluminum than plastic!)
>   - **Center of mass** (near `(100 mm, 0, 0)` — midpoint of a symmetric link)
>   - **Moments of inertia** taken about the **output coordinate system** / **Mate Connector at the joint**, *not* just the centroid, if pasting directly into URDF/MJCF.
> **Quick hand check:** Solid bar of mass `m = 0.15 kg`, length `L = 0.20 m` pivoted at one end has $I_z \approx \frac{1}{3}mL^2 = \frac{1}{3}(0.15)(0.04) = \mathbf{0.0020\,\text{kg}\cdot\text{m}^2}$.

- [ ] **Ex 3 (Study Real Humanoid CAD):** Inspect the repo structure of `Berkeley-Humanoid-Lite-Assets` to see how a real open-source humanoid converts Onshape assemblies into **URDF & MJCF** files for MuJoCo and Isaac Sim.

> [!check]- Solution — Ex 3 (What to Look For in `Berkeley-Humanoid-Lite-Assets`)
> Open these 3 pieces in order and jot a 1-line note on each:
> 1. **Config / export mapping:** Notice how `onshape-to-robot` JSON maps Onshape assembly joints/Mate Connectors → robot link hierarchy and joint names.
> 2. **Visual vs Collision meshes:** Visual meshes are high-detail STLs/OBJs for rendering; collision geoms are simplified/decimated meshes (or cylinders/boxes) so MuJoCo/Isaac contact solvers run cleanly without snagging.
> 3. **Format trifecta (same robot, 3 runtimes):**
>    - **URDF** (`robots/`): consumed by **ROS 2** (`robot_state_publisher`, RViz2, MoveIt 2).
>    - **MJCF** (`.xml`): consumed by **MuJoCo** / `mujoco_playground` (adds `<actuator>`, `<sensor>`, `<option>` solver settings).
>    - **USD** (`.usd`): consumed by **NVIDIA Isaac Sim / Isaac Lab** for GPU-parallel RL.

---

← [[Procedural Physics & Neural Nets (Sebastian Lague)]]  |  **Next:** [[Perceptron & Gradient Descent]] — Begin coding the learning side from a single perceptron and gradient descent.
