# Isaac Sim & OpenUSD (Photoreal Sim + Synthetic Data)

**You already got Isaac Sim running on your Linux LOQ!** Isaac Sim excels at **photorealistic cameras, RTX ray-traced lighting, ROS 2 bridges, and synthetic perception data** — used directly by Figure-style & warehouse robotics teams.

### MuJoCo vs Isaac Sim (When to Use Each)

- **MuJoCo:** Blazingly fast, crisp contact math, lightweight — best for **control, MPC, RL locomotion, fast iteration**.
- **Isaac Sim (OpenUSD):** Heavy RTX graphics & realistic sensors (depth, LiDAR, cameras) — best for **vision policies, synthetic data generation, sim-to-real camera domain randomization, ROS 2 digital twins**.

**Read / clone:** [NVIDIA Robotics Learning Path (Isaac Sim / Lab)](https://www.nvidia.com/en-us/learn/learning-path/robotics/) · [NVIDIA Omniverse / OpenUSD Docs](https://developer.nvidia.com/omniverse) *(from your canvas!)*

### Daily milestones

- [ ] **Day 1 (~40 min) — Clean Setup & OpenUSD Basics:** Follow [Isaac Lab 3.0 + Isaac Sim Setup Using UV](https://www.youtube.com/watch?v=sKH-3jV8YaM) and skim the USD/Asset Import modules in the [NVIDIA Robotics Learning Path](https://www.nvidia.com/en-us/learn/learning-path/robotics/) and [NVIDIA Omniverse / OpenUSD Docs](https://developer.nvidia.com/omniverse).
	- **Learn specifically:** USD stage hierarchy (Prims, Xforms, Articulation Root) and how joint `DriveAPI` stiffness/damping maps from URDF limits.
	- **Done when:** You finish **Ex 1** and articulate your imported arm smoothly using Isaac Sim's Physics Inspector.
- [ ] **Day 2 (~40 min) — ROS 2 Bridge & Synthetic Data:** Watch [Autonomous Navigation with nvblox, Isaac ROS & Nav2](https://www.youtube.com/watch?v=TDBBP5OYE4Q) (focus on the Isaac Sim camera/LiDAR → ROS 2 OmniGraph bridge section).
	- **Learn specifically:** Enabling `isaacsim.ros2.bridge`, matching `ROS_DOMAIN_ID`, and using `omni.replicator.core` to capture synchronized RGB + 2D bounding boxes.
	- **Done when:** You complete **Ex 2** (measured topic Hz) and **Ex 3** (50 randomized RGB + bbox frames saved on disk).

### Try it

- [ ] **Ex 1 (URDF → USD):** Import your custom arm URDF from [[URDF, TF2 & RViz2]] into Isaac Sim and apply joint position drives.

> [!check]- Solution — Ex 1
> Run inside Isaac Sim's Script Editor (or via `./python.sh import_urdf.py`):
> ```python
> import omni.kit.commands
> from pxr import UsdPhysics
>
> urdf_path = "/absolute/path/to/my_arm.urdf"
> status, import_config = omni.kit.commands.execute("URDFCreateImportConfig")
> import_config.fix_base = True
> import_config.merge_fixed_joints = False
> import_config.make_default_prim = True
> import_config.self_collision = False
> import_config.default_drive_type = 1  # position drive
> import_config.default_drive_strength = 1000.0
> import_config.default_position_drive_damping = 100.0
>
> result, prim_path = omni.kit.commands.execute(
>     "URDFParseAndImportFile",
>     urdf_path=urdf_path,
>     import_config=import_config,
> )
> print("Imported arm to USD prim:", prim_path, "success:", result)
>
> # Verify/tune DriveAPI on every revolute joint
> import omni.usd
> stage = omni.usd.get_context().get_stage()
> for prim in stage.Traverse():
>     if prim.IsA(UsdPhysics.RevoluteJoint):
>         drive = UsdPhysics.DriveAPI.Apply(prim, "angular")
>         drive.CreateTypeAttr("force")
>         drive.CreateStiffnessAttr(1200.0)
>         drive.CreateDampingAttr(120.0)
>         drive.CreateTargetPositionAttr(30.0)  # degrees in USD DriveAPI
>         print("Configured drive:", prim.GetPath())
> ```
> **Expected result:** Your arm spawns fixed to the ground plane; pressing **Play** moves every revolute joint toward `30°` smoothly without exploding. (Save the stage as `my_arm.usd`!)

- [ ] **Ex 2 (ROS 2 Bridge):** Stream a virtual RGB camera topic from Isaac Sim straight into **ROS 2 / RViz2** (or Foxglove) and measure frame rate.

> [!check]- Solution — Ex 2
> Enable the `isaacsim.ros2.bridge` extension (`Window → Extensions`), create a Camera prim at `/World/RobotCamera`, and build the ROS 2 OmniGraph publisher via Script Editor:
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
> Press **Play** in Isaac Sim, then in a ROS 2 terminal with the matching `ROS_DOMAIN_ID`:
> ```bash
> export ROS_DOMAIN_ID=42
> ros2 topic hz /sim_camera/rgb
> ```
> **Expected output:** `average rate: 25–30 Hz` at `640×480` on RTX 4060 (view live in `rviz2` by adding an `Image` display subscribed to `/sim_camera/rgb`).

- [ ] **Ex 3 (Domain Randomization):** Randomize table lighting, texture color, and object position across 50 rendered frames and save a mini synthetic dataset (RGB + 2D bounding boxes)!

> [!check]- Solution — Ex 3
> Run this Replicator script inside Isaac Sim (`./python.sh gen_synth_dataset.py` or Script Editor):
> ```python
> import omni.replicator.core as rep
>
> with rep.new_layer():
>     table = rep.create.cube(position=(0.0, 0.0, 0.35), scale=(1.0, 0.6, 0.7), semantics=[("class", "table")])
>     target = rep.create.cube(position=(0.0, 0.0, 0.78), scale=(0.1, 0.1, 0.1), semantics=[("class", "target_box")])
>     light = rep.create.light(light_type="Sphere", intensity=3000.0, position=(0.8, -0.8, 2.2))
>     camera = rep.create.camera(position=(1.2, -1.2, 1.4), look_at=(0.0, 0.0, 0.75))
>
>     render_product = rep.create.render_product(camera, (640, 480))
>     writer = rep.WriterRegistry.get("BasicWriter")
>     writer.initialize(
>         output_dir="./synth_dataset_50",
>         rgb=True,
>         bounding_box_2d_tight=True,
>     )
>     writer.attach([render_product])
>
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
>
> rep.orchestrator.run()
> ```
> **Expected output:** `./synth_dataset_50/` contains `rgb_0000.png`…`rgb_0049.png`, `bounding_box_2d_tight_0000.npy`…`0049.npy`, and `bounding_box_2d_tight_labels_0000.json` mapping IDs to `"target_box"` and `"table"`.

---

← [[MuJoCo Warp (GPU Parallel Sim)]]  |  **Next:** [[Isaac Lab (GPU RL)]] — Run GPU-parallel RL locomotion and manipulation policies with domain randomization.
