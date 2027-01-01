# Isaac Sim & OpenUSD (Photoreal Sim + Synthetic Data)

*1-Week Module · Module B4 (Simulation Stack) · Goal: Import URDFs into OpenUSD, stream RTX cameras to ROS 2, and generate synthetic labeled datasets*

## 1. Introduction

**Isaac Sim** is NVIDIA's heavy-duty robot simulator built for **photorealistic cameras, RTX lighting, ROS 2 bridges, and synthetic perception data** — running directly on your Linux LOQ laptop.

In our **Sim → Humanoid** path, Isaac Sim complements MuJoCo:
- **MuJoCo:** Fast, crisp contacts, lightweight — **control, `MPC`, `RL` locomotion, fast iteration**.
- **Isaac Sim (`OpenUSD`):** Heavy `RTX` graphics & sensors (depth, `LiDAR`, `RGB`) — **vision policies, synthetic data, camera domain randomization, `ROS 2` digital twins**.

**Read / clone:** [NVIDIA Robotics Learning Path (Isaac Sim / Lab)](https://www.nvidia.com/en-us/learn/learning-path/robotics/) · [NVIDIA Omniverse / OpenUSD Docs](https://developer.nvidia.com/omniverse) *(from your canvas!)*

## 2. Quickstart — Jump Straight to What We're Building

Here is the core end-of-week check — once Isaac Sim publishes its virtual `RGB` camera onto `ROS 2`, your exact perception code reads live simulated frames like a real hardware camera:

```bash
export ROS_DOMAIN_ID=42
ros2 topic hz /sim_camera/rgb
```

**Expected output:** `25–30 Hz` at `640×480` on RTX 4060 (viewable live via RViz2 `Image` display).

## 3. Daily Milestones (1-Week Module)

### Day 1 (~40 min) — Setup & OpenUSD

- [ ] Watch [UV Setup](https://www.youtube.com/watch?v=sKH-3jV8YaM) (`<= 15 min`), skim [NVIDIA Robotics Learning Path](https://www.nvidia.com/en-us/learn/learning-path/robotics/) (USD/Import), and bookmark [NVIDIA Omniverse / OpenUSD Docs](https://developer.nvidia.com/omniverse).
- [ ] Focus on `USD` hierarchy (`Prims`, `Xforms`, `Articulation Root`) and `DriveAPI` `stiffness`/`damping` converted from `URDF`.
- [ ] Done when **Ex 1** makes your imported arm move smoothly in the Physics Inspector.

> **Why it matters:** Every robot you bring into Isaac Sim lives as a `USD` tree of `Prims` with motor `DriveAPI` settings. Understanding that structure prevents exploding joints or limp arms when you press Play.

**Try it:**

- [ ] **Ex 1 (URDF → USD):** Import your custom arm `URDF` (XML robot description) from [[URDF, TF2 & RViz2]] into Isaac Sim (`USD` scene format) and apply joint position drives (`DriveAPI`).

> [!check]- Solution — Ex 1
> Run in Isaac Sim Script Editor or `./python.sh import_urdf.py`:
> ```python
> import omni.kit.commands, omni.usd
> from pxr import UsdPhysics
>
> urdf_path = "/absolute/path/to/my_arm.urdf"
> _, cfg = omni.kit.commands.execute("URDFCreateImportConfig")
> cfg.fix_base = True
> cfg.merge_fixed_joints = False
> cfg.make_default_prim = True
> cfg.self_collision = False
> cfg.default_drive_type = 1
> cfg.default_drive_strength = 1000.0
> cfg.default_position_drive_damping = 100.0
>
> result, prim_path = omni.kit.commands.execute("URDFParseAndImportFile", urdf_path=urdf_path, import_config=cfg)
> print("Imported:", prim_path, "success:", result)
>
> stage = omni.usd.get_context().get_stage()
> for prim in stage.Traverse():
>     if prim.IsA(UsdPhysics.RevoluteJoint):
>         drive = UsdPhysics.DriveAPI.Apply(prim, "angular")
>         drive.CreateTypeAttr("force")
>         drive.CreateStiffnessAttr(1200.0)
>         drive.CreateDampingAttr(120.0)
>         drive.CreateTargetPositionAttr(30.0)
>         print("Configured drive:", prim.GetPath())
> ```
> *Expected:* Arm spawns fixed; **Play** moves revolute joints smoothly to `30°`. Save as `my_arm.usd`.

---

### Day 2 (~40 min) — ROS 2 Bridge & Replicator

- [ ] Watch [nvblox, Isaac ROS & Nav2](https://www.youtube.com/watch?v=TDBBP5OYE4Q) (`OmniGraph` bridge section, `<= 30 min`).
- [ ] Focus on `isaacsim.ros2.bridge`, `ROS_DOMAIN_ID`, and `omni.replicator.core` generating `RGB` + 2D bounding boxes (`bboxes`).
- [ ] Done when **Ex 2** measures your live topic `Hz` and **Ex 3** saves 50 randomized frames.

> **Why it matters:** Streaming virtual cameras over `ROS 2` lets you test your exact perception code before buying hardware, and Replicator produces free, perfectly labeled training images with zero manual tagging.

**Try it:**

- [ ] **Ex 2 (ROS 2 Bridge):** Stream a virtual `RGB` camera topic from Isaac Sim straight into **ROS 2 / RViz2** (or Foxglove) and measure frame rate (`Hz`).

> [!check]- Solution — Ex 2
> Enable `isaacsim.ros2.bridge`, add camera prim `/World/RobotCamera`, and build OmniGraph:
> ```python
> import omni.graph.core as og
>
> keys = og.Controller.Keys
> og.Controller.edit(
>     {"graph_path": "/World/ActionGraph", "evaluator_name": "execution"},
>     {
>         keys.CREATE_NODES: [
>             ("OnPlaybackTick", "omni.graph.action.OnPlaybackTick"),
>             ("CreateRenderProduct", "isaacsim.core.nodes.IsaacCreateRenderProduct"),
>             ("ROS2CameraHelper", "isaacsim.ros2.bridge.ROS2CameraHelper"),
>         ],
>         keys.SET_VALUES: [
>             ("CreateRenderProduct.inputs:cameraPrim", "/World/RobotCamera"),
>             ("CreateRenderProduct.inputs:width", 640),
>             ("CreateRenderProduct.inputs:height", 480),
>             ("ROS2CameraHelper.inputs:topicName", "/sim_camera/rgb"),
>             ("ROS2CameraHelper.inputs:frameId", "sim_camera_optical_frame"),
>             ("ROS2CameraHelper.inputs:type", "rgb"),
>         ],
>         keys.CONNECT: [
>             ("OnPlaybackTick.outputs:tick", "CreateRenderProduct.inputs:execIn"),
>             ("CreateRenderProduct.outputs:execOut", "ROS2CameraHelper.inputs:execIn"),
>             ("CreateRenderProduct.outputs:renderProductPath", "ROS2CameraHelper.inputs:renderProductPath"),
>         ],
>     },
> )
> ```
> ```bash
> export ROS_DOMAIN_ID=42
> ros2 topic hz /sim_camera/rgb
> ```
> *Expected:* `25–30 Hz` at `640×480` on RTX 4060 (viewable via RViz2 `Image` display).

- [ ] **Ex 3 (Domain Randomization):** Randomize table lighting, texture color, and object position across 50 rendered frames and save a mini **synthetic dataset** (simulated `RGB` + 2D bounding boxes)!

> [!check]- Solution — Ex 3
> ```python
> import omni.replicator.core as rep
>
> with rep.new_layer():
>     table = rep.create.cube(position=(0.0, 0.0, 0.35), scale=(1.0, 0.6, 0.7), semantics=[("class", "table")])
>     target = rep.create.cube(position=(0.0, 0.0, 0.78), scale=(0.1, 0.1, 0.1), semantics=[("class", "target_box")])
>     light = rep.create.light(light_type="Sphere", intensity=3000.0, position=(0.8, -0.8, 2.2))
>     camera = rep.create.camera(position=(1.2, -1.2, 1.4), look_at=(0.0, 0.0, 0.75))
>     rp = rep.create.render_product(camera, (640, 480))
>     writer = rep.WriterRegistry.get("BasicWriter")
>     writer.initialize(output_dir="./synth_dataset_50", rgb=True, bounding_box_2d_tight=True)
>     writer.attach([rp])
>     with rep.trigger.on_frame(num_frames=50):
>         with light:
>             rep.modify.attribute("intensity", rep.distribution.uniform(1200.0, 6000.0))
>             rep.modify.attribute("color", rep.distribution.uniform((0.7, 0.7, 0.7), (1.0, 1.0, 1.0)))
>         with target:
>             rep.modify.pose(
>                 position=rep.distribution.uniform((-0.3, -0.18, 0.78), (0.3, 0.18, 0.78)),
>                 rotation=rep.distribution.uniform((0, 0, 0), (0, 0, 360)),
>             )
>             rep.randomizer.color(colors=rep.distribution.uniform((0.1, 0.1, 0.1), (1.0, 1.0, 1.0)))
>         with table:
>             rep.randomizer.color(colors=rep.distribution.uniform((0.3, 0.3, 0.3), (0.85, 0.85, 0.85)))
> rep.orchestrator.run()
> ```
> *Expected:* `./synth_dataset_50/` holds `rgb_0000.png`…`0049.png`, `bounding_box_2d_tight_*.npy`, and label JSON (`"target_box"`, `"table"`).

---

### Day 3–7 (~15–30 min/day, Optional Stretch) — Verify Your Digital Twin

- [ ] **Day 3–4:** Open a few saved `rgb_*.png` images from `./synth_dataset_50/` and plot their 2D bounding boxes to verify alignment.
- [ ] **Day 5–7:** Save `my_arm.usd` cleanly and record your `/sim_camera/rgb` frame rate at `640×480` on RTX 4060.

> **Why it matters:** Spot-checking synthetic labels right away prevents training a downstream vision policy on misaligned boxes or blank frames.

## 4. Key Terms Used

| Term / Symbol | Plain-English meaning |
|---|---|
| `OpenUSD` / `USD` | **Universal Scene Description** — Pixar/NVIDIA 3D scene format used by Isaac Sim for robots, lights, and materials |
| `RTX` | NVIDIA's ray-traced graphics engine for realistic shadows, reflections, and virtual cameras |
| `LiDAR` | Laser distance scanner that measures 3D surroundings as a point cloud |
| `RGB` | Standard Red-Green-Blue color camera image |
| `MPC` / `RL` | **Model Predictive Control** (look-ahead math planner) and **Reinforcement Learning** (trial-and-error policy training) |
| `DR` (Domain randomization) | Randomly changing lighting, colors, and object positions so perception models work in the real world |
| `Synthetic data` | Labeled camera images generated inside a simulator instead of photographed and tagged by hand |
| `Digital twin` | A virtual copy of a real robot and room wired to the same `ROS 2` topics |
| `URDF` | **Unified Robot Description Format** — XML file describing a robot's links, joints, and shapes |
| `Prim` | Any object node in a USD scene tree (robot, link, joint, camera, light) |
| `Xform` | A transform node in USD storing position, rotation, and scale |
| `Articulation Root` | USD marker telling the physics engine where a jointed robot tree begins |
| `RevoluteJoint` | A hinge joint that spins around one axis |
| `DriveAPI` | USD motor settings controlling joint `stiffness` (spring pull toward target) and `damping` (braking) |
| `OmniGraph` | Isaac Sim's visual node-wiring system used to connect playback ticks, cameras, and `ROS 2` |
| `ROS 2` / `isaacsim.ros2.bridge` | Robot middleware and the Isaac Sim extension that publishes simulated sensors onto `ROS 2` topics |
| `ROS_DOMAIN_ID` | Group ID number (`42`) so `ROS 2` programs on the same network see each other |
| `Hz` | Cycles (frames) per second — `30 Hz` means 30 camera images published every second |
| `RViz2` / `Foxglove` | Tools for viewing live `ROS 2` camera streams and 3D robot views |
| `omni.replicator.core` | Isaac Sim's tool for automating randomized rendering and saving labeled datasets |
| `2D bboxes` | Tight 2D bounding boxes saved automatically around rendered objects (`bounding_box_2d_tight`) |
| `nvblox` / `Nav2` | NVIDIA's fast 3D mapping library (`nvblox`) and `ROS 2` navigation stack (`Nav2`) |
| `UV` (`uv`) | Fast Python package and virtual-environment tool |

## 5. Next Module

← [[MuJoCo Warp (GPU Parallel Sim)]]  |  **Next:** [[Isaac Lab (GPU RL)]] — Run GPU-parallel RL locomotion and manipulation policies with domain randomization.
