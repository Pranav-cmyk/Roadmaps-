# Kinematic Design & Fusion 360

*1-Week Module · Module C2 — Mechanical CAD & Humanoid · Goal: Design a parametric, clash-free 6:1 3D-printable planetary gearbox with FDM clearances and verified contact ratio.*

---

## 1. Introduction

This module teaches parametric CAD sketching, degrees of freedom, and how to design a 3D-printable 6:1 planetary gearbox with proper clearances, smooth tooth contact, and low leg-tip backlash.

3D-printed planetary/cycloidal reducers convert cheap high-RPM BLDC (brushless DC) motors into high-torque hip/knee joints — the approach used by **Berkeley Humanoid Lite**.

**How this builds toward Sim → Humanoid:** A humanoid's actuators are only as good as the gearboxes wrapped around them. Learning parametric sketching, tooth-count spacing rules, and backlash-to-leg-tip math lets you iterate entire joints in CAD for ₹0 before printing a single gram of filament.

---

## 2. Quickstart — Jump Straight to What We're Building

Verify a 3-planet `6:1` planetary gearset (`Zs=18, Zp=36, Zr=90`) passes concentricity, spacing, and no-collision rules in 5 lines of Python:

```python
import math
Zs, Zp, Zr, P, m = 18, 36, 90, 3, 1.0
print(f"Ratio={1 + Zr/Zs:.1f}:1 | Concentric={Zr == Zs + 2*Zp} | IntSpacing={(Zs + Zr) % P == 0}")
print(f"NoCollision={(Zp + 2) < (Zs + Zp)*math.sin(math.pi/P)} | CenterDist a={m*(Zs+Zp)/2:.1f} mm")
```

*Expected output:* `Ratio=6.0:1 | Concentric=True | IntSpacing=True` and `NoCollision=True | CenterDist a=27.0 mm`.

---

## 3. Daily Milestones (1-Week Module)

**Read / clone:** [Fusion 360 Tutorial Playlist (from your canvas!)](https://youtube.com/playlist?list=PLrZ2zKOtC_-C4rWfapgngoe9o2-ng8ZBr&si=Hjc_5kvyJFZIzOJk) · [Applied Kinematic Analysis](../../Mechanical%20&%20CAD%20Modelling/) *(reference folder)*

#### Day 1 (~45 min) — Parametric Sketching

- [ ] Complete Lessons 1–5 *(≤45 min)* of [Fusion 360 Playlist](https://youtube.com/playlist?list=PLrZ2zKOtC_-C4rWfapgngoe9o2-ng8ZBr&si=Hjc_5kvyJFZIzOJk).
- [ ] *Focus:* constrained sketches, **Parameters Table** (`m` module, `Zs`, `Zp`, `Zr` teeth, `clearance = 0.2 mm`), extrude/revolve/fillets.
- [ ] *Done:* black (fully locked) sketches rebuild cleanly for `clearance = 0.2 → 0.15 mm`.

> **Why it matters:** Changing a single clearance variable instead of redrawing ten sketches saves hours when tuning 3D-printed tolerances.

#### Day 2 (~45 min) — Assemblies & DOF

- [ ] Watch [Modern Robotics Ch. 2.2: DOF](https://www.youtube.com/watch?v=PCeP30q795g) + [Onshape Robot Arm Assembly](https://www.youtube.com/watch?v=BM-IX82N-C0).
- [ ] *Focus:* Grübler's formula (DOF counter), master layout sketches, revolute joints & gear motion links.
- [ ] *Done:* **Ex 1** 6:1 planetary (`Zs=18, Zp=36, Zr=90`) with `0.2 mm` FDM clearances.

> **Why it matters:** Getting tooth ratios and spacing math right up front guarantees your 3 planets actually mesh and fit without colliding.

**Try it:**

- [ ] **Ex 1 (Design a 6:1 Planetary Stage):** Model a sun gear, 3 planets, and ring gear in Onshape or Fusion 360 with `0.2 mm` 3D-print tolerance clearances (gaps so printed teeth spin freely).

> [!check]- Solution — Ex 1
> **1. Sizing rules (fixed ring, sun input, carrier output, $P = 3$ planets, $\alpha = 20^\circ$):**
> - Ratio: $N = 1 + Z_r/Z_s = 6 \implies Z_r = 5Z_s$ · Concentricity: $Z_r = Z_s + 2Z_p$ · Spacing: $(Z_s + Z_r)/P \in \mathbb{Z}$
> - No collision: $Z_p + 2 < (Z_s + Z_p)\sin(\pi/P)$ · No undercut: $Z_s \ge 2/\sin^2(20^\circ) \approx 17.1 \implies \mathbf{Z_s \ge 18}$
>
> | Parameter | `m = 1.0 mm` | Scaled FDM (`m = 1.5 mm`) | Check |
> |---|---|---|---|
> | Sun $Z_s$ / $d_s$ | `18 T` / `18.0 mm` | `18 T` / `27.0 mm` | No undercut (`≥18`) |
> | Planet $Z_p$ (×3) / $d_p$ | `36 T` / `36.0 mm` | `36 T` / `54.0 mm` | $(90-18)/2 = 36$ |
> | Ring $Z_r$ / $d_r$ | `90 T` / `90.0 mm` | `90 T` / `135.0 mm` | $1 + 90/18 = \mathbf{6.0:1}$ |
> | Spacing $(Z_s+Z_r)/3$ | `36` | `36` | Integer |
> | Center dist $a = m(Z_s+Z_p)/2$ | `27.0 mm` | `40.5 mm` | Pin circle = `2a` |
> | Clearance $Z_p+2 < (Z_s+Z_p)\sin 60^\circ$ | `38 < 46.77` | `38 < 46.77` | **PASS** (`8.77m` gap) |
>
> **2. `0.2 mm` FDM clearances:** Offset sun/planet flanks `-0.08` to `-0.10 mm`; add `+0.2 mm` ring root clearance; bearing pockets OD `+0.05 mm` (press-fit) or `+0.15 mm` (slip-fit) — test a coupon first. **Fusion 360:** `Scripts & Add-Ins → SpurGear` for Sun/Planets; subtract offset `90 T` external gear (`+0.2 mm`) for Ring.

#### Day 3 (~35 min) — Verification & Backlash

- [ ] Follow the motion-study/interference workflow in [Fusion 360 Playlist](https://youtube.com/playlist?list=PLrZ2zKOtC_-C4rWfapgngoe9o2-ng8ZBr&si=Hjc_5kvyJFZIzOJk).
- [ ] *Focus:* contact ratio (`CR > 1.2` smooth handoff), undercut (`Z_min ≥ 18` at `20°`), dual-bearing span.
- [ ] *Done:* **Ex 2** animates clash-free + `0.35 m` leg-tip play calculated.

> **Why it matters:** Even `0.2°` of gearbox slop turns into millimeters of wobbly foot position at the end of a long humanoid leg.

**Try it:**

- [ ] **Ex 2 (Check Backlash):** Animate the gear mate and verify gear tooth contact ratios (`CR`, tooth-pair overlap) and shaft bearing spacing.

> [!check]- Solution — Ex 2
> **1. Contact ratio ($\alpha = 20^\circ$, addendum $1.0m$):** $CR = \frac{\sqrt{r_{a1}^2 - r_{b1}^2} + \sqrt{r_{a2}^2 - r_{b2}^2} - a\sin\alpha}{\pi m \cos\alpha}$ → Sun–Planet **`1.611`**, Planet–Ring **`1.940`** (both `> 1.2`).
> **2. Backlash ($c = 0.2\text{ mm}$, $m = 1.0\text{ mm}$, $r_{\text{ring}} = 45.0\text{ mm}$):**
> - Tangential: $b_t \approx 2c\tan(20^\circ) = \mathbf{0.146\text{ mm}}$ → Angular: $\Delta\theta = 0.146/45.0 = 0.00324\text{ rad} = \mathbf{0.185^\circ}$ → Tip play (`0.35 m` leg): **`1.13 mm`**.
> - Scaled `m = 1.5 mm` ($r_{\text{ring}} = 67.5\text{ mm}$): **`0.124°`** → **`0.75 mm`** tip play.
> **3. Bearings & mates:** Double-shear planet pins (`front + back` plates, **`span / overhang ≥ 2:1`**). Motion links: `Sun ↔ Carrier = 6:1`, `Sun ↔ Planet = -1:2`. Run Interference Check over `360°` (`120°` steps): **0 collisions**.

---

## 4. Key Terms Used

| Term / Symbol | Plain-English meaning |
|---|---|
| `CAD` | Computer-Aided Design — 3D modeling software (Fusion 360 / Onshape) |
| `Parametric sketching` | Linking dimensions to named variables so one edit rebuilds the whole part |
| `Black sketches` | Fully constrained CAD sketches with zero loose, drifting lines |
| `Planetary gearbox` | Compact reducer with a center **Sun**, orbiting **Planets**, outer **Ring**, & **Carrier** output |
| `Cycloidal gearbox` | Cam-based multi-tooth reducer with low slop used in Berkeley Humanoid Lite |
| `DOF` | Degrees of Freedom — number of independent ways a mechanism can move |
| `Grübler's formula` | Equation counting a mechanism's DOF from its links and joints |
| `Revolute joint` | Simple hinge joint allowing rotation around one axis |
| `m` (module) | Tooth size metric (`pitch diameter = m × teeth`, in `mm`) |
| `Z_s, Z_p, Z_r` (`T`) | Number of teeth (`T`) on Sun, Planet, and Ring gears |
| `d_s, d_p, d_r` | Pitch circle diameters of Sun, Planet, and Ring gears (`mm`) |
| `P` | Number of orbiting planet gears (here `P = 3`) |
| `N` | Gear reduction ratio (`N = 1 + Z_r / Z_s = 6:1`) |
| `α` (pressure angle) | Angle at which mating teeth push on each other (standard `20°`) |
| `∈ ℤ` | Must be a whole integer (so planets fit evenly around the ring) |
| `a` | Center-to-center shaft distance between Sun and Planet (`mm`) |
| `Undercut` (`Z_min ≥ 18`) | Weak, scooped-out tooth roots caused by too few teeth on a gear |
| `FDM` (`clearance`) | Fused Deposition Modeling (3D printing); gap added so plastic parts don't fuse |
| `OD` / `Press-fit` / `Slip-fit` | Outer Diameter; force-in tight bearing pocket vs snug slide-in fit |
| `Addendum` (`1.0m`) | Tooth height sticking out above its pitch circle |
| `r_a`, `r_b` | Outer tip radius (`addendum`) and involute base circle radius |
| `CR` (contact ratio) | Average number of tooth pairs touching at once (`> 1.2` = smooth transfer) |
| `c`, `b_t`, `Δθ` | Clearance gap (`mm`), tangential backlash (`mm`), and angular wiggle (`°` or `rad`) |
| `Double-shear` | Supporting a pin at *both* ends (front + back plates) so it resists bending |
| `Span / overhang` | Bearing spacing divided by unsupported stick-out (`≥ 2:1` keeps shafts stiff) |

---

## 5. Next Module

← [[Sensor Fusion & Embedded Control]]  |  **Next:** [[Strength & Materials for Robots]] — Check structural stiffness, weight, and print direction before fabricating parts.
