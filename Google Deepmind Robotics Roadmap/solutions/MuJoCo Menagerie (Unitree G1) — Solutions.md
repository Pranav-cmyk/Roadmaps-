# MuJoCo Menagerie (Unitree G1) — Solutions
*Back to note: [[MuJoCo Menagerie (Unitree G1)]] · Rule: spend 30 min first, then close this file and rewrite from memory.*

## Solution — Ex 1

> [!check]- Solution — Ex 1
> ```bash
> git clone --depth 1 https://github.com/google-deepmind/mujoco_menagerie.git
> python -m mujoco.viewer --mjcf=mujoco_menagerie/unitree_g1/scene.xml
> ```
> ```python
> import mujoco
>
> model = mujoco.MjModel.from_xml_path("mujoco_menagerie/unitree_g1/scene.xml")
> print(f"nq={model.nq}, nv={model.nv}, njnt={model.njnt}, nu={model.nu}, mass={model.body_mass.sum():.2f} kg")
> for i in range(model.njnt):
>     name = mujoco.mj_id2name(model, mujoco.mjtObj.mjOBJ_JOINT, i)
>     jtype = mujoco.mjtJoint(model.jnt_type[i]).name
>     lo, hi = model.jnt_range[i]
>     print(f"J {i:2d} {name:28s} {jtype:8s} [{lo:6.2f}, {hi:6.2f}] rad")
> for i in range(model.nu):
>     name = mujoco.mj_id2name(model, mujoco.mjtObj.mjOBJ_ACTUATOR, i)
>     lo, hi = model.actuator_ctrlrange[i]
>     print(f"A {i:2d} {name:28s} [{lo:6.1f}, {hi:6.1f}]")
> ```
> *Expected:* `floating_base_joint` has `nq=7, nv=6` (no actuator), total mass ~35 kg, hip/knee torques highest.


## Solution — Ex 2

> [!check]- Solution — Ex 2
> ```python
> import time
> import numpy as np
> import mujoco, mujoco.viewer
>
> model = mujoco.MjModel.from_xml_path("mujoco_menagerie/unitree_g1/scene.xml")
> data = mujoco.MjData(model)
> if model.nkey > 0:
>     mujoco.mj_resetDataKeyframe(model, data, 0)
>
> act_map = {
>     mujoco.mj_id2name(model, mujoco.mjtObj.mjOBJ_ACTUATOR, i): (
>         i, model.jnt_qposadr[model.actuator_trnid[i, 0]], model.jnt_dofadr[model.actuator_trnid[i, 0]]
>     )
>     for i in range(model.nu)
> }
> q_nom = {name: data.qpos[qadr] for name, (_, qadr, _) in act_map.items()}
>
> with mujoco.viewer.launch_passive(model, data) as viewer:
>     t0 = time.time()
>     for step in range(4000):
>         t = data.time
>         s = 0.5 * (1.0 - np.cos(np.pi * t))
>         targets = dict(q_nom)
>         for side in ("left", "right"):
>             for k in targets:
>                 if side in k and "hip_pitch" in k:
>                     targets[k] = q_nom[k] - 0.35 * s
>                 elif side in k and "knee" in k:
>                     targets[k] = q_nom[k] + 0.70 * s
>                 elif side in k and "ankle_pitch" in k:
>                     targets[k] = q_nom[k] - 0.35 * s
>         for name, (aid, qadr, dadr) in act_map.items():
>             if model.actuator_biastype[aid] != 0:
>                 data.ctrl[aid] = targets[name]
>             else:
>                 tau = 150.0 * (targets[name] - data.qpos[qadr]) - 5.0 * data.qvel[dadr]
>                 data.ctrl[aid] = np.clip(tau, *model.actuator_ctrlrange[aid])
>         mujoco.mj_step(model, data)
>         if step % 250 == 0:
>             print(f"t={t:4.2f}s | CoM z={data.subtree_com[0][2]:.3f} m | pelvis z={data.qpos[2]:.3f} m")
>         viewer.sync()
>         if not viewer.is_running():
>             break
>         dt_wait = t - (time.time() - t0)
>         if dt_wait > 0:
>             time.sleep(dt_wait)
> ```
> *Key:* Removing `ankle_pitch` compensation makes G1 pitch backward and fall in ~1 s.


## Solution — Ex 3

> [!check]- Solution — Ex 3
> ```python
> import mujoco
> for label, path in [
>     ("Unitree G1", "mujoco_menagerie/unitree_g1/scene.xml"),
>     ("Franka Panda", "mujoco_menagerie/franka_emika_panda/scene.xml"),
>     ("SO-ARM100", "mujoco_menagerie/trs_so_arm100/scene.xml"),
> ]:
>     m = mujoco.MjModel.from_xml_path(path)
>     rng = m.actuator_ctrlrange
>     print(f"{label:14s} | nq={m.nq:2d} nv={m.nv:2d} nu={m.nu:2d} | mass={m.body_mass.sum():5.2f} kg | ctrl=[{rng[:,0].min():.1f}, {rng[:,1].max():.1f}]")
> ```
> 1. **Base:** G1 is floating-base (`freejoint`, 6 unactuated DOFs); Panda and SO-ARM100 are fixed-base.
> 2. **Actuators:** G1: 23–29 high-torque; Panda: 7 torque + 1 gripper tendon; SO-ARM100: 6 position servos.
> 3. **Limits:** G1 ~88–139 Nm legs; Panda ±87→±12 Nm; SO-ARM100 `±1.5–3.1 rad` hobby-servo positions.
> 4. **Mass:** G1 ~35 kg, Panda ~18 kg, SO-ARM100 ~1–2 kg.
> 5. **Takeaway:** Same MJCF pipeline, but humanoids add underactuated floating-base balance.

