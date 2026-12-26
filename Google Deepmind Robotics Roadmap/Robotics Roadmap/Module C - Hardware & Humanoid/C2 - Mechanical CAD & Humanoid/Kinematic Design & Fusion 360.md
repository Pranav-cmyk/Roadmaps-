# Kinematic Design & Fusion 360

### Cycloidal / Planetary Gearboxes

3D-printed planetary/cycloidal reducers convert cheap high-RPM BLDC motors into high-torque hip/knee joints — the approach used by **Berkeley Humanoid Lite**.

**Read / clone:** [Fusion 360 Tutorial Playlist (from your canvas!)](https://youtube.com/playlist?list=PLrZ2zKOtC_-C4rWfapgngoe9o2-ng8ZBr&si=Hjc_5kvyJFZIzOJk) · [Applied Kinematic Analysis](../../Mechanical%20&%20CAD%20Modelling/) *(reference folder)*

### Daily milestones

- [ ] **Day 1 (~45 min) — Parametric Sketching:** Lessons 1–5 of [Fusion 360 Playlist](https://youtube.com/playlist?list=PLrZ2zKOtC_-C4rWfapgngoe9o2-ng8ZBr&si=Hjc_5kvyJFZIzOJk). *Focus:* constrained sketches, **Parameters Table** (`m`, `Zs`, `Zp`, `Zr`, `clearance = 0.2 mm`), extrude/revolve/fillets. *Done:* black sketches rebuild cleanly for `clearance = 0.2 → 0.15 mm`.
- [ ] **Day 2 (~45 min) — Assemblies & DOF:** [Modern Robotics Ch. 2.2: DOF](https://www.youtube.com/watch?v=PCeP30q795g) + [Onshape Robot Arm Assembly](https://www.youtube.com/watch?v=BM-IX82N-C0). *Focus:* Grübler's formula, master layout sketches, revolute joints & gear motion links. *Done:* **Ex 1** 6:1 planetary (`Zs=18, Zp=36, Zr=90`) with `0.2 mm` FDM clearances.
- [ ] **Day 3 (~35 min) — Verification & Backlash:** Motion-study/interference workflow in [Fusion 360 Playlist](https://youtube.com/playlist?list=PLrZ2zKOtC_-C4rWfapgngoe9o2-ng8ZBr&si=Hjc_5kvyJFZIzOJk). *Focus:* contact ratio (`CR > 1.2`), undercut (`Z_min ≥ 18` at `20°`), dual-bearing span. *Done:* **Ex 2** animates clash-free + `0.35 m` leg-tip play calculated.

### Try it — Free Educational/Personal License

- [ ] **Ex 1 (Design a 6:1 Planetary Stage):** Model a sun gear, 3 planets, and ring gear in Onshape or Fusion 360 with `0.2 mm` 3D-print tolerance clearances.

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

- [ ] **Ex 2 (Check Backlash):** Animate the gear mate and verify gear tooth contact ratios and shaft bearing spacing.

> [!check]- Solution — Ex 2
> **1. Contact ratio ($\alpha = 20^\circ$, addendum $1.0m$):** $CR = \frac{\sqrt{r_{a1}^2 - r_{b1}^2} + \sqrt{r_{a2}^2 - r_{b2}^2} - a\sin\alpha}{\pi m \cos\alpha}$ → Sun–Planet **`1.611`**, Planet–Ring **`1.940`** (both `> 1.2`).
> **2. Backlash ($c = 0.2\text{ mm}$, $m = 1.0\text{ mm}$, $r_{\text{ring}} = 45.0\text{ mm}$):**
> - Tangential: $b_t \approx 2c\tan(20^\circ) = \mathbf{0.146\text{ mm}}$ → Angular: $\Delta\theta = 0.146/45.0 = 0.00324\text{ rad} = \mathbf{0.185^\circ}$ → Tip play (`0.35 m` leg): **`1.13 mm`**.
> - Scaled `m = 1.5 mm` ($r_{\text{ring}} = 67.5\text{ mm}$): **`0.124°`** → **`0.75 mm`** tip play.
> **3. Bearings & mates:** Double-shear planet pins (`front + back` plates, **`span / overhang ≥ 2:1`**). Motion links: `Sun ↔ Carrier = 6:1`, `Sun ↔ Planet = -1:2`. Run Interference Check over `360°` (`120°` steps): **0 collisions**.

---

← [[Sensor Fusion & Embedded Control]]  |  **Next:** [[Strength & Materials for Robots]] — Check structural stiffness, weight, and print direction before fabricating parts.
