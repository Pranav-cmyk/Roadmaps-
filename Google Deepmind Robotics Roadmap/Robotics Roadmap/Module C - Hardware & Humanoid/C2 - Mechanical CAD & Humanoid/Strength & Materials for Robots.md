# Strength & Materials for Robots

### Stiffness-to-Weight Wins Dynamic Robots

Doubling a beam's **thickness** increases bending stiffness by **$2^3 = 8\times$** (because $I = bh^3/12$) while only doubling mass! That's why robot limbs use **hollow tubes, I-beams, and ribbed pockets** instead of solid blocks.

**Read / clone:** *Strength of Materials* (Ugural) & *Materials Science & Engineering* (Callister) — parked from your existing folder

### Daily milestones

- [ ] **Day 1 (~40 min) — Axial Stress & Safety Factors:** Watch Jeff Hanson's [Lesson 1: Intro to Solids & Statics Review](https://www.youtube.com/watch?v=Y8tXHk3irqE) and [Lesson 2: Normal Stress (σ = P/A)](https://www.youtube.com/watch?v=_muJSo9l18A).
	- **Learn specifically:** Free-body equilibrium, axial normal stress $\sigma = P/A$, yield strength $\sigma_y$ vs ultimate strength, and sizing factor of safety (`SF ≥ 2.0–3.0` for dynamic robot impact loads).
	- **Done when:** You can compute `σ` and `SF` for a tensile bracket bolt ear and explain why stress concentrates at sharp inner corners.
- [ ] **Day 2 (~45 min) — Beam Bending & Moments of Inertia:** Watch [Lesson 28: Beam Bending & Shear-Moment](https://www.youtube.com/watch?v=fN5np4KzIBE) and read the beam-bending chapter in *Strength of Materials* (Ugural).
	- **Learn specifically:** Cantilever bending moment $M = F \cdot L$, flexure formula $\sigma = Mc/I$, hollow-tube second moment $I = \frac{\pi}{64}(D_o^4 - D_i^4)$, and tip deflection $\delta = \frac{FL^3}{3EI}$.
	- **Done when:** You solve **Ex 1** comparing a hollow 6061-T6 tube against a solid PETG rod (both same OD and same mass!).
- [ ] **Day 3 (~35 min) — Combined Loading & FDM Anisotropy:** Watch [Lesson 45: Combined Loading](https://www.youtube.com/watch?v=AR5QCtCSQ14) and review polymer anisotropy notes in *Materials Science & Engineering* (Callister).
	- **Learn specifically:** Combining bending + shear + torsion at joint bosses, and why FDM 3D prints are ~2× weaker across Z-layer boundaries than along continuous XY extrusion lines.
	- **Done when:** You complete **Ex 2** and can orient any robot clevis/bracket on a slicer bed before hitting Print.

### Try it (Hand Calc, ₹0)

- [ ] **Ex 1 (Knee Bending Check):** Calculate bending stress on a 30 cm hollow aluminum tube vs solid PETG rod supporting a 150 N impact load at the foot.

> [!check]- Solution — Ex 1
> **Load case (cantilever shin, `L = 0.30 m`, `F = 150 N` foot impact):**
> $$M = F \cdot L = 150\text{ N} \times 0.30\text{ m} = \mathbf{45.0\text{ N}\cdot\text{m}}$$
> $$\sigma_{\max} = \frac{M \cdot c}{I} \quad\left(c = \frac{D_o}{2}\right), \qquad \delta_{\text{tip}} = \frac{F L^3}{3 E I}$$
>
> **Material properties:** `6061-T6 Al` ($E = 69\text{ GPa}$, $\sigma_y = 276\text{ MPa}$, $\rho = 2700\text{ kg/m}^3$) vs `PETG` ($E = 2.1\text{ GPa}$, $\sigma_y \approx 50\text{ MPa}$, $\rho = 1270\text{ kg/m}^3$).
>
> | Cross-Section (`L = 30 cm`) | Mass | Area $A$ | Inertia $I$ | Bending Stress $\sigma_{\max}$ | Safety Factor ($\sigma_y/\sigma$) | Tip Deflection $\delta$ |
> |---|---|---|---|---|---|---|
> | **Hollow Al tube** (`OD 25 mm`, `ID 21 mm`, `t = 2 mm`) | **`117.1 g`** | `144.5 mm²` | `9,628 mm⁴` | **`58.42 MPa`** | **`4.72`** *(PASS!)* | **`2.03 mm`** |
> | **Solid PETG rod** (same `OD = 25 mm`) | `187.0 g` (`1.6×` heavier) | `490.9 mm²` | `19,175 mm⁴` | `29.34 MPa` | `1.70` *(marginal)* | **`33.53 mm`** (`16.5×` flex!) |
> | **Solid PETG rod** (same mass `117.1 g` → `OD 19.78 mm`) | `117.1 g` | `307.2 mm²` | `7,511 mm⁴` | **`59.24 MPa`** | **`0.84`** *(**FAILS!**)* | **`85.58 mm`** (`42.1×` flex!) |
>
> **Takeaways:**
> - Even at **same outer diameter**, the hollow aluminum tube is **`37%` lighter**, has **`2.8×` better safety factor**, and is **`16.5×` stiffer** ($E I$ ratio)!
> - At **equal mass**, the hollow aluminum tube is **`42.1×` stiffer** (`26.4×` higher specific stiffness $EI/m$) while the solid PETG rod **yields/snaps** under the exact same `150 N` impact! *(This is why Berkeley Humanoid Lite uses aluminum extrusions & carbon-fiber tubes for long links and saves 3D printing for complex compact housings!)*

- [ ] **Ex 2 (Print Direction Rule):** For a 3D-printed robot bracket, explain which axis must lie flat on the print bed so layer lines don't shear apart under tensile load!

> [!check]- Solution — Ex 2
> **The Golden Rule:** **Orient the bracket so the primary tensile and bending-stress vectors lie *parallel* to the print bed (`X–Y` plane), never along the vertical build axis (`Z`).**
>
> - **Why (FDM anisotropy):** Continuous extruded polymer strands in `X–Y` achieve **`~100%`** of datasheet filament tensile strength, whereas fused bonds *between* stacked `Z` layers only achieve **`~40–60%`** strength (even worse if cooled too fast or under-extruded!). A bracket standing upright splits cleanly like a deck of cards (`delamination`).
> - **Concrete example (L-bracket holding a leg/arm joint):**
>   - **WRONG:** Bottom flat flange sitting on the build plate (`U` or `L` rising vertically in `Z`). The inner corner experiences peak bending tension **straight across `Z` layer seams** → snaps right at the bend!
>   - **RIGHT:** Lay the **L-profile flat on its side** on the build plate so every perimeter loop wraps **continuously** around both legs and through the corner fillet!
> - **3 extra durability multipliers for robot prints:**
>   1. **Add generous inner fillets** (`R ≥ 3–5 mm`) to kill stress-concentration notches at L-corners.
>   2. **Use `4–6` perimeters/walls** instead of high infill — outer skins carry nearly all bending stress ($I$ scales with $r^4$!).
>   3. **Preload with through-bolts or brass heat-set inserts** crossing layer lines (exact trick used by Berkeley Humanoid Lite to clamp 3D-printed actuator housings in compression instead of tension!).

---

← [[Kinematic Design & Fusion 360]]  |  **Next:** [[SO-ARM100 & SO-101 Build]] — Put everything together on a safe, low-cost desktop arm first.
