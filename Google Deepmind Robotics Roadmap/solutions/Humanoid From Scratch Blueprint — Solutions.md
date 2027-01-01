# Humanoid From Scratch Blueprint — Solutions
*Back to note: [[Humanoid From Scratch Blueprint]] · Rule: spend 30 min first, then close this file and rewrite from memory.*

## Solution — Ex 2

> [!check]- Solution — Ex 2
> **Pre-purchase sim-to-real gate (Onshape → URDF/MJCF → MuJoCo / Isaac Lab):**
>
> | Parameter | Range | Failure Caught |
> |---|---|---|
> | Link mass / payload | `±20%` (`CoM ±3 cm`) | Battery weight / infill variance |
> | Friction $\mu$ | `[0.4, 1.2]` | Tile/carpet/concrete slip |
> | Kp/Kd & torque cap | `±15%` gains, `±10%` torque | Heating drift & voltage sag |
> | Action/sensor latency | `5–25 ms` (1–5 ticks) | USB-CAN + Python jitter |
> | Impulse pushes | `0.5–1.0 m/s` XY every `3–5 s` | Bumps & recovery |
> | Terrain | `±3–5 cm` bumps, `±8°` ramps | Cracks, rugs, curbs |
>
> **Pass/fail (1,000 parallel or 100 sequential rollouts):** fall rate `< 2%` (`20 s`); `p99` knee/hip torque **`< 70%`** peak; peak joint velocity `< 80%` no-load at `22.2 V`; `0` self-collisions; mean mechanical + $I^2R$ power matches `~180–250 W` battery target. Fix any failure in **Onshape (₹0)** before ordering actuators.


## Solution — Ex 1

> [!check]- Solution — Ex 1
> **`Berkeley Humanoid Lite` BOM** (`16 kg`, `0.8 m`, `22` DoFs + `2` grippers; `$4,312` US / `$3,236` CN):
>
> | Subsystem | Exact Part | Cost (US / CN) | Rationale |
> |---|---|---|---|
> | **Legs (×10)** | **6512**: MAD **`M6C12` `150 KV`** BLDC (`6811ZZ`) | `$188 / $157` ea (`$1,880 / $1,563`) | Low KV = high torque/A at `24 V`; stocked drone motor |
> | **Arms (×12)** | **5010**: **`5010`** BLDC | `$136 / $94` ea (`$1,632 / $1,130`) | Lighter arms cut hip/knee inertia & cost |
> | **Gearbox** | **FDM PLA cycloidal** (`~90%` eff., `~319.5 Nm/rad`, `<0.023 rad` backlash) | `$3–$4 / $1` ea (`200³ mm` bed) | Multi-tooth load sharing survives PLA; cheap swap |
> | **Driver (×22)** | **`B-G431B-ESC1`** (STM32G4 FOC + CAN) | `$19 / $23` ea | Off-the-shelf at Mouser/DigiKey |
> | **Encoder (×22)** | **`AS5600`** 12-bit magnetic | `$3 / $1` ea | `0.088°`, non-contact, dirt-proof |
> | **IMU** | **`BNO085`** 9-DOF (USB via Arduino) | `$13 / $12` | Onboard quaternion fusion vs `$500+` industrial |
> | **Compute** | **Intel N95 mini PC** + 4× USB-CAN | `$129 + $68` US | `25 Hz` PPO + `250 Hz` comms, no Jetson markup |
> | **Fieldbus** | **4× `1 Mbps` CAN 2.0** (1/limb, ≤64 nodes) | Included | Differential pair resists BLDC EMI |
> | **Battery** | **`6S 4000 mAh` LiPo** (`22.2 V` → **`88.8 Wh`**) | `$70 / $81` | `~30 min` runtime (`~178 W` avg), high C-rate |
> | **Structure** | Al extrusions (torso) + FDM PLA (limbs) | `$39 + $200` US | Stiff spine; light, field-repairable limbs |
>
> **Torque check:** 1 bent leg at `0.15 m` arm → $\tau = 16 \times 9.81 \times 0.15 = \mathbf{23.5\text{ Nm}}$ (`11.8 Nm/leg` two-leg squat); `6512` walking stays **`~30%`** of peak. *(Verify latest gear ratio/STLs in cloned repo.)*

