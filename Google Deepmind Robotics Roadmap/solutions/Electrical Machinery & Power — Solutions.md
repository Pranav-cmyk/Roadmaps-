# Electrical Machinery & Power — Solutions
*Back to note: [[Electrical Machinery & Power]] · Rule: spend 30 min first, then close this file and rewrite from memory.*

## Solution — Ex 2

> [!check]- Solution — Ex 2
> **1. Speed:** $\omega_m = 3000 \times \frac{2\pi}{60} = 100\pi = \mathbf{314.16\text{ rad/s}}$.
> **2. Ratio $N$:** Ideal ($\eta = 1.00$): $16/2 = \mathbf{8:1}$. Real ($\eta = 0.90$): $N_{\min} = 16/(2 \times 0.90) = \mathbf{8.89:1} \implies$ **`9:1`**.
>
> | Ratio $N$ | $\eta$ | Peak $\tau_k = \tau_m N \eta$ | Max $\omega_k = \omega_m / N$ | Knee RPM |
> |---|---|---|---|---|
> | `8:1` (ideal) | `100%` | `16.00 Nm` | **`39.27 rad/s`** | `375.0 RPM` |
> | `8:1` (real) | `90%` | `14.40 Nm` *(short)* | `39.27 rad/s` | `375.0 RPM` |
> | **`9:1` (real, pick)** | `90%` | **`16.20 Nm`** *(pass)* | **`34.91 rad/s`** | `333.3 RPM` |
>
> **Check:** Reflected inertia $N^2 = 81\times$ stays QDD/backdrivable (vs `100:1` harmonic at $10,000\times$); `34.91 rad/s` (`~5.5 rev/s`) clears `5–10 rad/s` walking swing easily.


## Solution — Ex 1

> [!check]- Solution — Ex 1
> **1. Energy:** $E_{\text{base}} = 200\text{ W} \times \frac{45}{60}\text{ h} = \mathbf{150.0\text{ Wh}}$, $E_{\text{total}} = 1.25 \times 150.0 = \mathbf{187.5\text{ Wh}}$ (equals `150 / 0.80` for a `20%` LiPo floor).
> **2. Pack sizing (`6S` LiPo = `22.2 V` nom, `25.2 V` full):**
> - **Capacity:** $C = \frac{187.5}{22.2} = \mathbf{8.45\text{ Ah}\ (8,446\text{ mAh})}$ → **`6S 9,000–10,000 mAh`** (`~1.1–1.3 kg`, or `2× 6S 4,500 mAh`).
> - **Avg current:** $I_{\text{avg}} = \frac{200}{22.2} = \mathbf{9.01\text{ A}}$ (`~1C`). **Peak (`3–5×`):** `600–1,000 W` → `27–45 A` (`4–5C`; a `25C+` LiPo handles this cleanly).
> **3. Regen & rail protection:** `1,000–2,200 µF` low-ESR bulk cap (`≥35 V`); brake chopper dumping above `V_bus > 26.0 V`; main fuse + anti-spark `XT90-S`.

