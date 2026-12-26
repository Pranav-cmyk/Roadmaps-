# Electrical Machinery & Power Systems (Humanoid Spec)

### Torque-Speed Tradeoff & Regenerative Current

When a humanoid jumps or lands, its falling legs spin motors *backward* — turning motors into **generators** that shove current *back* into the battery (regenerative braking!). Without a proper BMS/capacitor/brake resistor, that voltage spike blows your motor drivers instantly!

**Read / clone:** *Electrical Machinery Fundamentals* (Stephen J. Chapman) — parked from your existing folder · *Feynman Lectures Vol. 2* (Electromagnetism, Inductance, Back-EMF)

### Daily milestones

- [ ] **Day 1 (~35 min) — BLDC Electromagnetism & Back-EMF:** Watch [Brushless DC Motor — How It Works (Animated)](https://www.youtube.com/watch?v=bCEiOnuODac) and skim the back-EMF / torque-constant chapters in *Electrical Machinery Fundamentals* (Chapman).
	- **Learn specifically:** Why $K_t = K_e$ in SI units ($\text{N}\cdot\text{m/A} = \text{V}\cdot\text{s/rad}$), why no-load speed scales with $V_{\text{bus}} / K_e$, and why back-EMF reverses current during impacts (regeneration).
	- **Done when:** You can sketch a motor's linear torque-speed curve from stall torque to no-load speed and solve **Ex 2** including gearbox efficiency.
- [ ] **Day 2 (~40 min) — Energy, Power Rails & Regen Protection:** Watch [MIT 6.002 — Lecture 13 (Energy & Power)](https://www.youtube.com/watch?v=TXJIhDHtHSI) and [What is FOC (Field-Oriented Control) and Why Use It?](https://www.youtube.com/watch?v=Nhy6g9wGHow).
	- **Learn specifically:** Stored energy in capacitors ($\frac{1}{2}CV^2$) and inductors ($\frac{1}{2}LI^2$), transient voltage spikes when a BMS disconnects mid-regen, and how TVS diodes / brake choppers absorb regenerative surges.
	- **Done when:** You finish **Ex 1**'s full battery Wh, Ah, C-rate, and regen-protection spec sheet for a 15 kg humanoid.

### Try it (Paper Spec Sheet, ₹0)

- [ ] **Ex 1 (Power Budget):** Estimate total battery Wh needed for a 15 kg humanoid averaging 200 W (walking) for 45 minutes, with a 25% safety margin.

> [!check]- Solution — Ex 1
> **1. Energy & Safety Margin:**
> $$E_{\text{base}} = P_{\text{avg}} \cdot t = 200\text{ W} \times \frac{45}{60}\text{ h} = \mathbf{150.0\text{ Wh}}$$
> $$E_{\text{total}} = 1.25 \times 150.0\text{ Wh} = \mathbf{187.5\text{ Wh}}$$
> *(Note: `150 / 0.80 = 187.5 Wh` is **also** identical to reserving `20%` unused floor to protect LiPo/Li-ion cells from deep discharge!)*
>
> **2. Practical Pack Sizing (`6S` LiPo = `22.2 V` nominal, `25.2 V` full):**
> - **Required capacity:** $C = \dfrac{187.5\text{ Wh}}{22.2\text{ V}} = \mathbf{8.45\text{ Ah}\ (8,446\text{ mAh})}$ → pick a **`6S 9,000–10,000 mAh`** pack (or `2× 6S 4,500 mAh` in parallel, `~1.1–1.3 kg`).
> - **Average discharge current:** $I_{\text{avg}} = \dfrac{200\text{ W}}{22.2\text{ V}} = \mathbf{9.01\text{ A}}$ (`~1C` continuous — very gentle!).
> - **Peak dynamic budget (jumps/pushes, ~`3–5×` avg):** `600–1,000 W` → `27–45 A` burst (`4–5C` peak; a `25C+` LiPo easily clears this with minimal $IR$ sag).
>
> **3. Mandatory Regen & Rail Protection Checklist:**
> - **Bulk bus capacitance:** `1,000–2,200 µF` low-ESR electrolytic (`≥35 V` rated for `6S`!) at the main distribution board.
> - **Brake chopper / shunt resistor:** Switches ON automatically if `V_bus > 26.0 V` so landing energy burns safely as heat instead of blowing MOSFET drivers when the BMS cuts charge current.
> - **Main fuse + soft-start/anti-spark XT90-S:** Prevents arcing during plug-in into large bulk capacitors.

- [ ] **Ex 2 (Gear Ratio Math):** Given a BLDC motor with peak torque `2 Nm` and max speed `3000 RPM`, choose a reduction ratio to hit `16 Nm` at the knee — what is the new max knee speed in rad/s?

> [!check]- Solution — Ex 2
> **1. Convert motor speed to rad/s:**
> $$\omega_m = 3000\text{ RPM} \times \frac{2\pi}{60} = 100\pi = \mathbf{314.16\text{ rad/s}}$$
>
> **2. Choose reduction ratio $N$ (ideal vs realistic $\eta = 90\%$ single-stage planetary/cycloidal):**
> - **Ideal ($\eta = 1.00$):** $N = \dfrac{16\text{ Nm}}{2\text{ Nm}} = \mathbf{8:1}$
> - **With realistic efficiency ($\eta = 0.90$):** $N_{\min} = \dfrac{16\text{ Nm}}{2\text{ Nm} \times 0.90} = \mathbf{8.89:1} \implies$ pick **`9:1`**!
>
> | Reduction Ratio $N$ | Efficiency $\eta$ | Peak Knee Torque $\tau_k = \tau_m N \eta$ | Max Knee Speed $\omega_k = \omega_m / N$ | Knee RPM |
> |---|---|---|---|---|
> | `8:1` (ideal) | `100%` | `16.00 Nm` | **`39.27 rad/s`** | `375.0 RPM` |
> | `8:1` (real) | `90%` | `14.40 Nm` *(falls short!)* | `39.27 rad/s` | `375.0 RPM` |
> | **`9:1` (real, recommended)** | `90%` | **`16.20 Nm`** *(hits spec!)* | **`34.91 rad/s`** | `333.3 RPM` |
>
> **Sanity check (backdrivability & power):** At `9:1`, reflected rotor inertia grows by $N^2 = 81\times$ — still **quasi-direct-drive (QDD)** and cleanly backdrivable for impact absorption (unlike a `100:1` harmonic drive at $10,000\times$!). And note `34.91 rad/s` (`~5.5 rev/s`) is blazingly fast for a humanoid knee (typical walking swing peaks around `5–10 rad/s`).

---

← [[BLDC Motors & SimpleFOC]]  |  **Next:** [[Sensor Fusion & Embedded Control]] — Wire IMUs and actuators together cleanly over differential CAN bus.
