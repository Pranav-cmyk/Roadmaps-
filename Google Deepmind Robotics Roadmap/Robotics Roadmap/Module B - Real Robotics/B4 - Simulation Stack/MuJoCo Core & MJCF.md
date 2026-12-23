# MuJoCo Core & MJCF (`google-deepmind/mujoco`)

**MuJoCo** is Google DeepMind's fast, exact physics engine — used for humanoids, dexterous hands, `dm_control`, `mujoco_mpc`, `mujoco_playground`, and `aloha_sim`. Learning MJCF XML fluency is one of the highest-ROI skills in robotics today.

### Every Robot in MJCF = Tree of Bodies + Joints + Actuators

```xml
<body name="upper_arm" pos="0 0 0.5">
  <joint name="shoulder" type="hinge" axis="0 1 0" range="-90 90"/>
  <geom type="capsule" size="0.03 0.2" mass="1.0"/>
</body>
```
- **Body:** a coordinate frame carrying mass/inertia.
- **Joint:** how that frame moves relative to its parent (`hinge`, `slide`, `free` for floating humanoid torso!).
- **Actuator:** motor applying force/torque/PD control to that joint.

**Read / clone:** [MuJoCo (`google-deepmind/mujoco`)](https://github.com/google-deepmind/mujoco) · [Comprehensive Intro to MuJoCo (from your canvas!)](https://github.com/HaoxiangYou/MujocoTutorials)

### Try it (Linux LOQ, Fast on CPU)

- [ ] **Ex 1 (Build From Scratch):** Write a `double_pendulum.xml` by hand and drop it into `python -m mujoco.viewer` — poke it with `Ctrl + Right-Click` drag!
- [ ] **Ex 2 (Control Loop in Python):** Step MuJoCo in Python (`mujoco.mj_step`), read `data.qpos`/`data.qvel`, and apply a PD torque controller `ctrl = kp*(target-q) - kd*dq` to hold a 2-link arm straight out horizontally against gravity!
- [ ] **Ex 3 (Contact Physics):** Drop a bouncy ball onto a floor plane; tweak `solref` / `friction` attributes and see how contact softness changes bounce height and sliding.

---

← [[Vision Foundation Models & Depth]]  |  **Next:** [[MuJoCo Menagerie (Unitree G1)]] — Drop straight into curated real-world robots including the Unitree G1 humanoid.
