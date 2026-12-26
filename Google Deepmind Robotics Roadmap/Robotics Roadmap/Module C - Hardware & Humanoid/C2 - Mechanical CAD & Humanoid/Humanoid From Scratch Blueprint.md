# Humanoid From Scratch Blueprint

> **Endgame Milestone** — combine Modules A + B + C into a real bipedal humanoid once funded.

## Step-by-Step Build Path

1. **Free Today:** Study `berkeley-humanoid-lite` CAD/URDF/MJCF & train a walking policy in **MuJoCo / Isaac Lab**.
2. **Milestone 1 (~$120):** Build **SO-101** → master servos, calibration, 50 demos & `lerobot` VLA deployment.
3. **Milestone 2 (~$300–$500):** Build a **3-DOF BLDC leg** on a vertical rail/boom (**SimpleFOC**) → jump/squat safely.
4. **Milestone 3 (Full Budget):** Full biped (**Berkeley Humanoid Lite** BOM or custom) running sim-to-real RL + VLM/VLA.

**Read / clone:** [Berkeley Humanoid Lite (`HybridRobotics/berkeley-humanoid-lite`)](https://github.com/hybridrobotics/berkeley-humanoid-lite) *(sub-$5k, 3D-printed gearboxes)* · [Assets (Onshape → URDF/MJCF/USD)](https://github.com/HybridRobotics/Berkeley-Humanoid-Lite-Assets) · [MuJoCo Menagerie (`google-deepmind/mujoco_menagerie`)](https://github.com/google-deepmind/mujoco_menagerie) *(Unitree G1)*

### Daily milestones

- [ ] **Day 1 (~45 min) — Whole-Body & Sim-to-Real:** [MIT 6.832 Lec 1](https://www.youtube.com/watch?v=VeEqtTgDXFc) + [RL Backflip Sim-to-Real](https://www.youtube.com/watch?v=cWSTqbt5dyg). *Focus:* underactuated hybrid contact dynamics, domain randomization. *Done:* list **Ex 2** randomization ranges & pass/fail gates.
- [ ] **Day 2 (~45 min) — Actuator Electronics:** Architecture/power sections of [FOC on STM32](https://www.youtube.com/watch?v=AmS22zwl2EA) + skim [Phil's Lab #65 STM32 PCB](https://www.youtube.com/watch?v=aVUqaB0IMh4). *Focus:* 2-cable (power + CAN) daisy-chained BLDC + FOC + encoder + CAN joint module. *Done:* verify every electronics row in **Ex 1**'s BOM.
- [ ] **Day 3 (~45 min) — Dissect Humanoid:** Clone [`berkeley-humanoid-lite`](https://github.com/hybridrobotics/berkeley-humanoid-lite) & [`Berkeley-Humanoid-Lite-Assets`](https://github.com/HybridRobotics/Berkeley-Humanoid-Lite-Assets); compare hip/ankle mass vs Unitree G1 in [`mujoco_menagerie`](https://github.com/google-deepmind/mujoco_menagerie). *Focus:* `16 kg`, `0.8 m`, 22 DoFs (`10× 6512` legs, `12× 5010` arms), cycloidal stiffness, 200 mm³ FDM parts. *Done:* **Ex 1** BOM table + bent-leg gravity torque check.

### Try it — Do Step 1 Right Now for ₹0

- [ ] **Ex 1 (Dissect the BOM):** Clone `berkeley-humanoid-lite` and list its motor KV, gearbox ratio, IMU, and onboard compute board — *why* did UC Berkeley pick each part?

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

- [ ] **Ex 2 (Sim-First Design Rule):** Never order a single frame part until your *exact* CAD/URDF model walks stably across uneven ground inside **MuJoCo / Isaac Lab** with randomized mass & pushes!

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

---

← [[SO-ARM100 & SO-101 Build]]  |  **Loop back:** [[02. Capstone Progression (Sim to Humanoid)]] — Return to your portfolio roadmap and track every milestone live.
