# Kinematic Design & Fusion 360

### Cycloidal / Planetary Gearboxes

3D-printed planetary or cycloidal reducers let cheap high-RPM BLDC motors deliver high-torque hip & knee output — **exact approach used by Berkeley Humanoid Lite!**

**Read / clone:** [Fusion 360 Tutorial Playlist (from your canvas!)](https://youtube.com/playlist?list=PLrZ2zKOtC_-C4rWfapgngoe9o2-ng8ZBr&si=Hjc_5kvyJFZIzOJk) · [Applied Kinematic Analysis](../../Mechanical%20&%20CAD%20Modelling/) *(reference folder)*

### Daily milestones

- [ ] **Day 1 (~45 min) — Parametric Sketching & Constraints:** Work through the first 4–5 lessons of the [Fusion 360 Beginner Playlist](https://youtube.com/playlist?list=PLrZ2zKOtC_-C4rWfapgngoe9o2-ng8ZBr&si=Hjc_5kvyJFZIzOJk) (fully constrained sketches, user parameters, extrude/revolve, fillets).
	- **Learn specifically:** Driving gear pitch diameters, bore sizes, and clearance gaps from a **Parameters Table** (`m`, `Zs`, `Zp`, `Zr`, `clearance = 0.2 mm`) so one edit updates the whole gearbox.
	- **Done when:** Your sketches turn fully black (zero dangling DOFs) and rebuild cleanly when `clearance` changes from `0.2 mm` to `0.15 mm`.
- [ ] **Day 2 (~45 min) — Assemblies, DOF & Joints:** Watch [Modern Robotics, Ch. 2.2: DOF](https://www.youtube.com/watch?v=PCeP30q795g) and [Onshape Robot Arm Tutorial — Layout Sketch to Full Assembly](https://www.youtube.com/watch?v=BM-IX82N-C0).
	- **Learn specifically:** Grübler's DOF formula, defining master layout sketches before extruding solids, and setting revolute joints + motion links (gear ratios) without over-constraining assemblies.
	- **Done when:** You finish **Ex 1**'s 6:1 planetary stage (`Zs = 18, Zp = 36, Zr = 90`) with `0.2 mm` FDM clearances and carrier plate.
- [ ] **Day 3 (~35 min) — Gear Verification & Backlash:** Complete the motion-study / interference check workflow from your [Fusion 360 Beginner Playlist](https://youtube.com/playlist?list=PLrZ2zKOtC_-C4rWfapgngoe9o2-ng8ZBr&si=Hjc_5kvyJFZIzOJk).
	- **Learn specifically:** Contact ratio (`CR > 1.2` ensures smooth handoff between teeth), undercut limit (`Z_min ≥ 18` at `20°` pressure angle), and dual-bearing shaft spacing against bending moments.
	- **Done when:** **Ex 2** animates smoothly with zero interference, and you've calculated exact output angular backlash at the end of a `0.35 m` robot leg link.

### Try it — Free Educational/Personal License

- [ ] **Ex 1 (Design a 6:1 Planetary Stage):** Model a sun gear, 3 planets, and ring gear in Onshape or Fusion 360 with `0.2 mm` 3D-print tolerance clearances.

> [!check]- Solution — Ex 1
> **1. Planetary Sizing Equations (fixed ring gear, sun input, carrier output):**
> $$N = 1 + \frac{Z_{\text{ring}}}{Z_{\text{sun}}} = 6 \implies Z_{\text{ring}} = 5\,Z_{\text{sun}}$$
> Three mandatory geometric rules must ALL hold simultaneously:
> 1. **Concentricity:** $Z_r = Z_s + 2\,Z_p$
> 2. **Equally spaced assembly ($P = 3$ planets):** $\dfrac{Z_s + Z_r}{P}$ must be an integer!
> 3. **No planet-to-planet collision:** $Z_p + 2 < (Z_s + Z_p)\sin(\pi / P)$
> 4. **Zero undercut (`α = 20°` full-depth involute):** $Z_s \ge \dfrac{2}{\sin^2(20^\circ)} \approx 17.1 \implies \mathbf{Z_s \ge 18}$
>
> **2. Recommended Exact Gear Table (`m = 1.0 mm`, `α = 20°`, compact actuator — scale `×1.5` for `m = 1.5 mm` beefier FDM teeth):**
>
> | Parameter | Value (`m = 1.0 mm`) | Scaled FDM (`m = 1.5 mm`) | Verification |
> |---|---|---|---|
> | Sun teeth $Z_s$ / pitch $d_s$ | `18 T` / `18.0 mm` | `18 T` / `27.0 mm` | $\ge 18$ → **no undercut!** |
> | Planet teeth $Z_p$ (×3) / pitch $d_p$ | `36 T` / `36.0 mm` | `36 T` / `54.0 mm` | $(90 - 18)/2 = 36$ |
> | Ring teeth $Z_r$ (internal) / pitch $d_r$ | `90 T` / `90.0 mm` | `90 T` / `135.0 mm` | Ratio $1 + 90/18 = \mathbf{6.0:1}$ |
> | Assembly check $(Z_s + Z_r)/3$ | `36` | `36` | Exact integer! |
> | Center distance $a = m(Z_s + Z_p)/2$ | `27.0 mm` | `40.5 mm` | Carrier pin bolt circle = `2a` |
> | Planet clearance $Z_p+2 < (Z_s+Z_p)\sin 60^\circ$ | `38 < 46.77` | `38 < 46.77` | **PASS** (`8.77 × m` gap!) |
>
> **3. Applying `0.2 mm` 3D-Print Tolerance Clearances:**
> - **Tooth flank offset:** Apply `-0.08 mm` to `-0.10 mm` push/pull offset on sun & planet tooth profiles (total `~0.16–0.20 mm` radial/flank gap).
> - **Radial tip-to-root clearance:** Standard dedendum is `1.25 m`; add `+0.2 mm` to internal ring root clearance so elephant-foot edges never bind.
> - **Press-fit vs slip-fit bearings:** Model bearing pockets at nominal OD (`+0.05 mm` for press-fit or `+0.15 mm` for slip-fit in PETG/PLA; always test with a tiny 5-minute tolerance coupon first!).
> - **Fusion 360 shortcut:** `Utilities → Scripts & Add-Ins → SpurGear` generates true involute profiles for Sun & Planets; model the Ring by subtracting a slightly offset external `90 T` gear (`+0.2 mm` clearance) from the outer housing cylinder!

- [ ] **Ex 2 (Check Backlash):** Animate the gear mate and verify gear tooth contact ratios and shaft bearing spacing.

> [!check]- Solution — Ex 2
> **1. Transverse Contact Ratio (`α = 20°`, standard addendum `a = 1.0 m`):**
> $$CR = \frac{\sqrt{r_{a1}^2 - r_{b1}^2} + \sqrt{r_{a2}^2 - r_{b2}^2} - a\sin\alpha}{\pi m \cos\alpha}$$
> - **Sun–Planet external mesh:** **`CR = 1.611`** (`> 1.2` target → 1 to 2 tooth pairs share load continuously!).
> - **Planet–Ring internal mesh:** **`CR = 1.940`** (internal concave curvature gives even smoother, stronger multi-tooth contact!).
>
> **2. Angular Backlash & Leg-Tip Play (`c = 0.2 mm` radial clearance, `m = 1.0 mm`, `r_ring = 45.0 mm`):**
> - Tangential backlash per mesh: $b_t \approx 2\,c\tan(20^\circ) = 2(0.2)(0.364) = \mathbf{0.146\text{ mm}}$
> - Angular play at output ring (`m = 1.0 mm`): $\Delta\theta = \dfrac{0.146}{45.0} = 0.00324\text{ rad} = \mathbf{0.185^\circ}$
> - Projected play at the end of a `0.35 m` humanoid shin/thigh: $0.35 \times 0.00324 = \mathbf{1.13\text{ mm}}$ *(tight and totally acceptable for RL walking!)*
> - *(Scaled `m = 1.5 mm`, `r_ring = 67.5 mm`: angular play drops to **`0.124°`** → **`0.75 mm`** at `0.35 m` tip!)*
>
> **3. Shaft Bearing Spacing & Assembly Verification Checklist:**
> - **Double-shear carrier pins:** Support each planet gear on **two bearings** (or a pin supported by *front AND back* carrier plates — never cantilevered!). Keep bearing span-to-overhang ratio **`span / overhang ≥ 2:1`** to prevent tooth skew under torque.
> - **Animate gear mates in Fusion 360 / Onshape:**
>   - `Sun ↔ Carrier` motion link ratio: **`6 : 1`** (same direction).
>   - `Sun ↔ Planet` (relative to carrier) ratio: **`-Z_s / Z_p = -1 : 2`** (opposite direction).
> - **Run Interference Check** across a full `360°` carrier turn (`120°` intervals minimum) — verify **0 colliding solids** and smooth tooth rolling at the pitch circles.

---

← [[Sensor Fusion & Embedded Control]]  |  **Next:** [[Strength & Materials for Robots]] — Check structural stiffness, weight, and print direction before fabricating parts.
