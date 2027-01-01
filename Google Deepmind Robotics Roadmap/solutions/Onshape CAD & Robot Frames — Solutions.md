# Onshape CAD & Robot Frames — Solutions
*Back to note: [[Onshape CAD & Robot Frames]] · Rule: spend 30 min first, then close this file and rewrite from memory.*

## Solution — Ex 1 (Verification Checklist)

> [!check]- Solution — Ex 1 (Verification Checklist)
> 1. **Fully constrained:** zero blue geometry (`Equal`, `Symmetric`, `Coincident`, `Dimension`).
> 2. **Origin:** base hole at `(0, 0)` (clean exported frame).
> 3. **Parametric:** change `#L` `150 → 200 mm` with zero red errors.
> 4. **Mates:** `Fix` base, moving links on **Revolute Mate** (not `Fastened`).
> 5. **Limits:** `Min = -90°`, `Max = +90°`.


## Solution — Ex 2 (Reference Dimensions & Inertia Sanity Check)

> [!check]- Solution — Ex 2 (Reference Dimensions & Inertia Sanity Check)
> Two links: `L = 200 mm`, `width = 24 mm`, `thickness = 12 mm`, pivot holes `Ø6 mm`. Compare `6061 Aluminum` (~2,700 kg/m³) vs `ABS/PLA` (~1,040–1,240 kg/m³) in **Display mass properties** (mass ~2.2–2.6× heavier; CoM near `(100 mm, 0, 0)`; take inertia about the **joint Mate Connector**). Hand check (`m=0.15 kg`, `L=0.20 m` pivoted at end): $I_z \approx \frac{1}{3}mL^2 = \mathbf{0.0020\,\text{kg}\cdot\text{m}^2}$.


## Solution — Ex 3 (What to Look For in `Berkeley-Humanoid-Lite-Assets`)

> [!check]- Solution — Ex 3 (What to Look For in `Berkeley-Humanoid-Lite-Assets`)
> 1. **`onshape-to-robot` JSON:** maps Mate Connectors → link tree & joint names.
> 2. **Visual vs Collision meshes:** detailed STLs/OBJs vs simplified primitives (fast, snag-free contacts).
> 3. **Format trifecta:** **URDF** (ROS 2 / RViz2 / MoveIt 2) · **MJCF `.xml`** (MuJoCo / `mujoco_playground`) · **USD** (Isaac Sim / Isaac Lab).

