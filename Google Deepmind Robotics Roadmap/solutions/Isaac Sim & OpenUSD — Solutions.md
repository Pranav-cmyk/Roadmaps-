# Isaac Sim & OpenUSD — Solutions
*Back to note: [[Isaac Sim & OpenUSD]] · Rule: spend 30 min first, then close this file and rewrite from memory.*

## Solution — Ex 1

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


## Solution — Ex 2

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


## Solution — Ex 3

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

