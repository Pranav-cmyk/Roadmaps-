# MuJoCo Menagerie — 73 Ready Robots (`mujoco_menagerie`)

You want to build a humanoid eventually — **dissect a real humanoid model for free right now!** Menagerie gives you curated, physics-tuned MJCF models of **Unitree G1**, **Spot**, **ALOHA**, **Franka Panda**, **SO-101**, and dozens more.

### Anatomy of a Humanoid Model

Open `unitree_g1/g1.xml` and count:
- **Floating base (`freejoint`)**: 6 DOF (`x, y, z, qw, qx, qy, qz`) — pelvis has *no* actuator!
- **Legs:** 6 DOF each (hip yaw/roll/pitch, knee, ankle pitch/roll)
- **Waist + Arms:** upper-body balance + manipulation
- Notice how actuators have **realistic torque limits (`ctrlrange`)** and **gear ratios** — *never* train on infinite-torque fake joints!

**Read / clone:** [MuJoCo Menagerie (`google-deepmind/mujoco_menagerie`)](https://github.com/google-deepmind/mujoco_menagerie)

### Daily milestones

- [ ] **Day 1 (~35 min) — Humanoid Anatomy & Degrees of Freedom:** Watch [Modern Robotics, Ch. 2.2: DOF of a Robot](https://www.youtube.com/watch?v=PCeP30q795g) and the scene-loading segment of [Trossen AI — MuJoCo Tutorial](https://www.youtube.com/watch?v=CfE8tC7p3vs), then clone [MuJoCo Menagerie (`google-deepmind/mujoco_menagerie`)](https://github.com/google-deepmind/mujoco_menagerie).
	- **Learn specifically:** Why a floating-base `freejoint` has `nq=7` (position + quaternion) but `nv=6` velocity DOFs, and how `ctrlrange` enforces real actuator torque limits.
	- **Done when:** You finish **Ex 1** and inspect G1's joint table, total mass, and actuator limits in Python.
- [ ] **Day 2 (~45 min) — Sim-to-Sim Humanoid Control:** Watch [Isaac Lab & Newton to MuJoCo Policy Transfer Evaluation](https://www.youtube.com/watch?v=hiiomyYTpEs) (focus on how Menagerie models serve as verification targets) and open `unitree_g1/g1.xml` side by side.
	- **Learn specifically:** How hip pitch, knee, and ankle pitch couple to keep the Center of Mass (`subtree_com`) inside the foot support polygon during a squat.
	- **Done when:** You complete **Ex 2** and **Ex 3** with a printed 3-morphology comparison.

### Try it

- [ ] **Ex 1 (Load Unitree G1):** Clone `mujoco_menagerie` and open `unitree_g1/scene.xml` in MuJoCo viewer. Inspect every joint name, DOF count, mass, and actuator torque limit in Python!

> [!check]- Solution — Ex 1
> ```bash
> git clone --depth 1 https://github.com/google-deepmind/mujoco_menagerie.git
> python -m mujoco.viewer --mjcf=mujoco_menagerie/unitree_g1/scene.xml
> ```
> Inspect joints, DOFs, total mass, and actuator limits:
> ```python
> import mujoco
>
> model = mujoco.MjModel.from_xml_path("mujoco_menagerie/unitree_g1/scene.xml")
> print(f"nq={model.nq}, nv={model.nv}, njnt={model.njnt}, nu={model.nu}")
> print(f"Total mass: {model.body_mass.sum():.2f} kg\n")
>
> print("Joints:")
> for i in range(model.njnt):
>     name = mujoco.mj_id2name(model, mujoco.mjtObj.mjOBJ_JOINT, i)
>     jtype = mujoco.mjtJoint(model.jnt_type[i]).name
>     lo, hi = model.jnt_range[i]
>     print(f"  {i:2d} {name:28s} type={jtype:10s} range=[{lo:6.2f}, {hi:6.2f}] rad")
>
> print("\nActuators (ctrlrange):")
> for i in range(model.nu):
>     name = mujoco.mj_id2name(model, mujoco.mjtObj.mjOBJ_ACTUATOR, i)
>     lo, hi = model.actuator_ctrlrange[i]
>     print(f"  {i:2d} {name:28s} ctrlrange=[{lo:6.1f}, {hi:6.1f}]")
> ```
> **Expected output:** `freejoint` (`floating_base_joint`) contributes `nq=7, nv=6` with no actuator, total mass is roughly `35 kg`, and each actuated joint prints its exact torque limit (hips/knees much higher than ankles/wrists).

- [ ] **Ex 2 (Make It Squat):** Write a small script sending sinusoidal PD targets to G1's hip pitch, knee, and ankle pitch joints simultaneously — watch its CoM move up/down and notice how quickly it tips when ankles aren't balanced!

> [!check]- Solution — Ex 2
> ```python
> import time
> import numpy as np
> import mujoco
> import mujoco.viewer
>
> model = mujoco.MjModel.from_xml_path("mujoco_menagerie/unitree_g1/scene.xml")
> data = mujoco.MjData(model)
> if model.nkey > 0:
>     mujoco.mj_resetDataKeyframe(model, data, 0)  # start in Menagerie "stand" pose
>
> # Map actuator names -> (actuator_id, qpos_adr, dof_adr)
> act_map = {}
> for i in range(model.nu):
>     name = mujoco.mj_id2name(model, mujoco.mjtObj.mjOBJ_ACTUATOR, i)
>     jnt_id = model.actuator_trnid[i, 0]
>     act_map[name] = (i, model.jnt_qposadr[jnt_id], model.jnt_dofadr[jnt_id])
>
> q_nom = {name: data.qpos[qadr] for name, (_, qadr, _) in act_map.items()}
>
> # Use Menagerie position actuators directly if biastype != 0, else compute PD torque
> with mujoco.viewer.launch_passive(model, data) as viewer:
>     t0 = time.time()
>     for step in range(4000):
>         t = data.time
>         s = 0.5 * (1.0 - np.cos(2.0 * np.pi * 0.5 * t))  # 0 -> 1 -> 0 at 0.5 Hz
>         targets = dict(q_nom)
>         for side in ("left", "right"):
>             for k in targets:
>                 if side in k and "hip_pitch" in k:
>                     targets[k] = q_nom[k] - 0.35 * s
>                 elif side in k and "knee" in k:
>                     targets[k] = q_nom[k] + 0.70 * s
>                 elif side in k and "ankle_pitch" in k:
>                     targets[k] = q_nom[k] - 0.35 * s  # comment out to watch it tip backward!
>         for name, (aid, qadr, dadr) in act_map.items():
>             if model.actuator_biastype[aid] != 0:
>                 data.ctrl[aid] = targets[name]
>             else:
>                 tau = 150.0 * (targets[name] - data.qpos[qadr]) - 5.0 * data.qvel[dadr]
>                 lo, hi = model.actuator_ctrlrange[aid]
>                 data.ctrl[aid] = np.clip(tau, lo, hi)
>         mujoco.mj_step(model, data)
>         if step % 250 == 0:
>             com = data.subtree_com[0]
>             print(f"t={t:4.2f}s | CoM z={com[2]:.3f} m | pelvis z={data.qpos[2]:.3f} m")
>         viewer.sync()
>         if not viewer.is_running():
>             break
>         dt_wait = t - (time.time() - t0)
>         if dt_wait > 0:
>             time.sleep(dt_wait)
> ```
> **Key observation:** Keeping `ankle_pitch = -0.35 * s` keeps the torso upright as `CoM z` oscillates ~8–12 cm; commenting out that line causes G1 to pitch backward and fall within ~1 second!

- [ ] **Ex 3 (Compare 3 Morphologies):** Open **Unitree G1** (humanoid), **Franka Panda** (7-DOF arm), and **SO-ARM100** (low-cost arm) — write down a 5-line comparison of actuators, joint ranges, and total mass.

> [!check]- Solution — Ex 3
> Quick script to pull live stats from your local clone:
> ```python
> import mujoco
>
> robots = [
>     ("Unitree G1",   "mujoco_menagerie/unitree_g1/scene.xml"),
>     ("Franka Panda", "mujoco_menagerie/franka_emika_panda/scene.xml"),
>     ("SO-ARM100",    "mujoco_menagerie/trs_so_arm100/scene.xml"),
> ]
> for label, path in robots:
>     m = mujoco.MjModel.from_xml_path(path)
>     rng = m.actuator_ctrlrange
>     print(f"{label:14s} | nq={m.nq:2d} nv={m.nv:2d} nu={m.nu:2d} | mass={m.body_mass.sum():5.2f} kg | ctrl=[{rng[:,0].min():.1f}, {rng[:,1].max():.1f}]")
> ```
> **5-line comparison:**
> 1. **Base:** Unitree G1 is floating-base (`freejoint`, 6 unactuated DOFs); Franka Panda and SO-ARM100 are fixed-base tabletop arms.
> 2. **Actuators:** G1 has 23–29 high-torque humanoid actuators (legs/waist/arms); Panda has 7 torque-controlled joints + 1 tendon gripper actuator; SO-ARM100 has 6 low-cost position-controlled servo actuators.
> 3. **Torque / Control Range:** G1 peaks ~88–139 Nm (legs); Panda peaks ±87 Nm (shoulder/elbow) down to ±12 Nm (wrist); SO-ARM100 uses angle position limits (`±1.5–3.1 rad`) with modest hobby-servo stall torque.
> 4. **Mass:** G1 is ~35 kg, Panda is ~18 kg, and SO-ARM100 is ~1–2 kg (desktop-safe!).
> 5. **Learning Takeaway:** Control algorithms share the same MJCF pipeline, but humanoid balance adds underactuated floating-base dynamics absent in fixed arms.

---

← [[MuJoCo Core & MJCF]]  |  **Next:** [[MuJoCo Warp (GPU Parallel Sim)]] — Parallelize those worlds across thousands of GPU environments at once.
