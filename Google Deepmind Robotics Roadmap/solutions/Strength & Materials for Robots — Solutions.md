# Strength & Materials for Robots — Solutions
*Back to note: [[Strength & Materials for Robots]] · Rule: spend 30 min first, then close this file and rewrite from memory.*

## Solution — Ex 1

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


## Solution — Ex 2

> [!check]- Solution — Ex 2
> **Rule:** Orient primary tensile/bending stress **parallel to the bed (`X–Y`)**, never along **`Z`**.
> - **Why:** `X–Y` strands give **`~100%`** tensile strength; `Z` layer bonds give **`~40–60%`** (delaminates under bending).
> - **L-bracket:** **Wrong** = standing upright (`Z` tension snaps corner). **Right** = **flat on its side** so perimeters wrap continuously around both legs & fillet.
> - **3 multipliers:** (1) inner fillets `R ≥ 3–5 mm`; (2) `4–6` perimeters over high infill ($I \propto r^4$); (3) through-bolts / heat-set inserts clamping layers in compression (Berkeley Humanoid Lite trick).

