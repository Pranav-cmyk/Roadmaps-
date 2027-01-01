# Strength & Materials for Robots

*1-Week Module · Module C2 — Mechanical CAD & Humanoid · Goal: Run fast hand calculations for leg bending stress, stiffness-to-weight, and FDM layer orientation before printing or machining parts.*

---

## 1. Introduction

This module teaches why cross-section shape, material stiffness, and 3D-print layer direction decide whether a robot limb stays rigid and light — or bends and snaps on its first landing impact.

Doubling beam thickness gives **$2^3 = 8\times$** bending stiffness ($I = bh^3/12$, cross-section shape stiffness) at `2×` mass — hence **hollow tubes, I-beams, and ribbed pockets**.

**How this builds toward Sim → Humanoid:** Simulation assumes rigid links unless you tell it otherwise. Calculating real safety factors (`SF ≥ 2–3`) and tip deflection keeps your humanoid's legs light enough for dynamic walking yet stiff enough not to buckle on impact.

---

## 2. Quickstart — Jump Straight to What We're Building

Compare a `30 cm` hollow aluminum tube (`OD 25, ID 21 mm`) against a solid PETG rod (`OD 25 mm`) under a `150 N` foot impact in 6 lines of Python:

```python
import math
L, F = 0.30, 150.0
for name, E, Do, Di in [("Hollow Al", 69e9, 0.025, 0.021), ("Solid PETG", 2.1e9, 0.025, 0.0)]:
    I = math.pi / 64 * (Do**4 - Di**4)
    tip_mm = (F * L**3) / (3 * E * I) * 1000
    print(f"{name:10s} | tip deflection = {tip_mm:.2f} mm")
```

*Expected output:* `Hollow Al  | tip deflection = 2.03 mm` vs `Solid PETG | tip deflection = 33.53 mm` (`16.5×` stiffer!).

---

## 3. Daily Milestones (1-Week Module)

**Read / clone:** *Strength of Materials* (Ugural) & *Materials Science & Engineering* (Callister)

#### Day 1 (~40 min) — Axial Stress & SF

- [ ] Watch Jeff Hanson [Lec 1: Intro to Solids](https://www.youtube.com/watch?v=Y8tXHk3irqE) + [Lec 2: Normal Stress](https://www.youtube.com/watch?v=_muJSo9l18A).
- [ ] *Focus:* FBDs (free-body diagrams), $\sigma = P/A$, yield vs ultimate, `SF ≥ 2.0–3.0` impact factor (safety factor).
- [ ] *Done:* compute `σ` & `SF` for a bolt ear + stress-concentration notes.

> **Why it matters:** A safety factor of `≥ 2–3` handles sudden landings and shocks that static weight math completely ignores.

#### Day 2 (~45 min) — Beam Bending

- [ ] Watch [Lec 28: Bending & Shear-Moment](https://www.youtube.com/watch?v=fN5np4KzIBE) + Ugural bending chapter.
- [ ] *Focus:* $M=FL$, $\sigma=Mc/I$, $I=\frac{\pi}{64}(D_o^4-D_i^4)$, $\delta=\frac{FL^3}{3EI}$ (tip bend).
- [ ] *Done:* solve **Ex 1** (hollow Al vs solid PETG, same OD & same mass).

> **Why it matters:** Running a 2-minute hand calculation shows why plastic legs flex wildly while thin aluminum tubes stay rock solid and lighter.

**Try it:**

- [ ] **Ex 1 (Knee Bending Check):** Calculate bending stress ($\sigma$) on a 30 cm hollow aluminum tube vs solid PETG (tough 3D-printed plastic) rod supporting a 150 N impact load at the foot.

> [!check]- Solution — Ex 1
> **Cantilever (`L = 0.30 m`, `F = 150 N`):** $M = FL = \mathbf{45.0\text{ N}\cdot\text{m}}$, $\sigma_{\max} = Mc/I$ ($c = D_o/2$), $\delta = FL^3/(3EI)$.
> **Props:** `6061-T6 Al` ($E=69\text{ GPa}$, $\sigma_y=276\text{ MPa}$, $\rho=2700\text{ kg/m}^3$) · `PETG` ($E=2.1\text{ GPa}$, $\sigma_y\approx 50\text{ MPa}$, $\rho=1270\text{ kg/m}^3$).
>
> | Cross-Section (`L = 30 cm`) | Mass | Area $A$ | $I$ | $\sigma_{\max}$ | SF ($\sigma_y/\sigma$) | $\delta_{\text{tip}}$ |
> |---|---|---|---|---|---|---|
> | **Hollow Al** (`OD 25`, `ID 21`, `t 2 mm`) | **`117.1 g`** | `144.5 mm²` | `9,628 mm⁴` | **`58.42 MPa`** | **`4.72`** *(PASS)* | **`2.03 mm`** |
> | **Solid PETG** (same `OD 25 mm`) | `187.0 g` (`1.6×`) | `490.9 mm²` | `19,175 mm⁴` | `29.34 MPa` | `1.70` *(marginal)* | **`33.53 mm`** (`16.5×`) |
> | **Solid PETG** (same `117.1 g`, `OD 19.78`) | `117.1 g` | `307.2 mm²` | `7,511 mm⁴` | **`59.24 MPa`** | **`0.84`** *(**FAIL**)* | **`85.58 mm`** (`42.1×`) |
>
> **Result:** Same OD → hollow Al is **`37%` lighter**, **`2.8×` SF**, **`16.5×` stiffer**. Same mass → Al is **`42.1×` stiffer** (`26.4×` $EI/m$) while PETG yields. *(Use Al/CF tubes for long links; FDM for compact housings.)*

#### Day 3 (~35 min) — Combined Load & FDM

- [ ] Watch [Lec 45: Combined Loading](https://www.youtube.com/watch?v=AR5QCtCSQ14) + Callister anisotropy (direction-dependent strength) notes.
- [ ] *Focus:* bending+shear+torsion at bosses, ~2× weaker Z-layer bonds.
- [ ] *Done:* **Ex 2** slicer orientation rule for any bracket.

> **Why it matters:** Rotating a 3D-printed bracket 90° on the print bed can double its real-world strength for free.

**Try it:**

- [ ] **Ex 2 (Print Direction Rule):** For a 3D-printed robot bracket, explain which axis must lie flat on the print bed so layer lines don't shear apart under tensile (pulling) load!

> [!check]- Solution — Ex 2
> **Rule:** Orient primary tensile/bending stress **parallel to the bed (`X–Y`)**, never along **`Z`**.
> - **Why:** `X–Y` strands give **`~100%`** tensile strength; `Z` layer bonds give **`~40–60%`** (delaminates under bending).
> - **L-bracket:** **Wrong** = standing upright (`Z` tension snaps corner). **Right** = **flat on its side** so perimeters wrap continuously around both legs & fillet.
> - **3 multipliers:** (1) inner fillets `R ≥ 3–5 mm`; (2) `4–6` perimeters over high infill ($I \propto r^4$); (3) through-bolts / heat-set inserts clamping layers in compression (Berkeley Humanoid Lite trick).

---

## 4. Key Terms Used

| Term / Symbol | Plain-English meaning |
|---|---|
| `FBD` | Free-Body Diagram — sketch isolating one part with all forces/torques drawn on it |
| `σ = P/A` (`σ = F/A`) | Stress — internal force divided by cross-section area (`MPa` = `N/mm²`) |
| `σ_max` / `σ_y` | Peak stress in the part; yield stress where it permanently bends (vs ultimate = snaps) |
| `SF` / `FOS` (`σ_y / σ`) | Factor of Safety — how many times stronger than the load (`≥ 2–3` for impacts) |
| `M = FL` | Bending moment — force (`F`) times lever arm distance (`L`), in `N·m` |
| `c` (`D_o / 2`) | Distance from the beam's center neutral axis to its outer stressed edge |
| `I` | Second moment of area — shape stiffness (`bh³/12` rectangle; `π/64 (D_o⁴ - D_i⁴)` tube) |
| `D_o`, `D_i`, `OD`, `ID`, `t` | Outer diameter, inner diameter, and wall thickness of a hollow tube |
| `E` | Young's modulus — material stiffness (`GPa`: Al `69 GPa` is ~33× stiffer than PETG `2.1 GPa`) |
| `δ` / `δ_tip` (`FL³/3EI`) | Sideways tip deflection of a cantilever beam under load (`mm`) |
| `ρ` (rho) | Material density (`kg/m³`; aluminum `2700` vs PETG `1270`) |
| `A` | Cross-sectional area carrying the load (`mm²`) |
| `EI / m` | Specific bending stiffness — stiffness per unit weight (wins dynamic legs) |
| `6061-T6 Al` | Standard strong, lightweight aluminum alloy for robot frames |
| `PETG` | Tough, easy-to-print 3D-printer plastic (much flexier than metal/CF) |
| `CF` | Carbon Fiber — super-stiff, featherweight composite tubes or reinforced nylon |
| `FDM` / `Anisotropy` | 3D printing; having uneven strength (strong along `X–Y`, weaker across `Z`) |
| `Z-layer bonds` / `Delaminate` | Glue-like bond between stacked print layers that peels apart under tension |
| `Perimeters` | Solid outer shell walls of a print (add far more stiffness than interior infill) |
| `Fillet` (`R`) | Rounded inside corner spreading stress instead of cracking at a sharp notch |
| `Heat-set insert` | Brass threaded nut melted into plastic so bolts squeeze layers tightly together |
| `Cantilever` | Beam clamped at one end and pushed at the free tip (like a leg hitting ground) |
| `Shear` / `Torsion` | Slicing load sliding across a face / twisting load spinning a shaft |

---

## 5. Next Module

← [[Kinematic Design & Fusion 360]]  |  **Next:** [[SO-ARM100 & SO-101 Build]] — Put everything together on a safe, low-cost desktop arm first.
