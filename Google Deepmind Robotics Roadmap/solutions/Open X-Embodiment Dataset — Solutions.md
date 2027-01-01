# Open X-Embodiment Dataset — Solutions
*Back to note: [[Open X-Embodiment Dataset]] · Rule: spend 30 min first, then close this file and rewrite from memory.*

## Solution — Ex 1

> [!check]- Solution — Ex 1
> ```python
> # Colab: !pip install -q tensorflow tensorflow_datasets
> import tensorflow_datasets as tfds
>
> def stream_oxe_subset(dataset_name="fractal20220817_data", version="0.1.0", n_episodes=3):
>     builder = tfds.builder_from_directory(builder_dir=f"gs://gresearch/robotics/{dataset_name}/{version}")
>     print(f"=== {dataset_name} === obs:", list(builder.info.features["steps"]["observation"].keys()))
>     episodes = list(builder.as_dataset(split="train[:5]").take(n_episodes))
>     for i, ep in enumerate(episodes):
>         print(f"  ep {i}: {sum(1 for _ in ep['steps'])} steps")
>     return episodes
>
> episodes = stream_oxe_subset("fractal20220817_data", "0.1.0", n_episodes=2)
> ```
> *BridgeData V2:* swap `"bridge"`, `"0.1.0"` (verify tags in `Open_X_Embodiment_Datasets.ipynb`). Uses `< 50 MB` RAM/disk.


## Solution — Ex 2

> [!check]- Solution — Ex 2
> ```python
> import matplotlib.pyplot as plt, numpy as np
>
> ep = episodes[0]
> imgs, actions, task_str = [], [], ""
> for step in ep["steps"]:
>     obs = step["observation"]
>     img_key = next(k for k in obs.keys() if "image" in k)
>     imgs.append(obs[img_key].numpy())
>     act = step["action"]
>     if isinstance(act, dict):
>         vec = np.concatenate([
>             np.atleast_1d(act["world_vector"].numpy()),
>             np.atleast_1d(act["rotation_delta"].numpy()),
>             np.atleast_1d(act["gripper_closedness_action"].numpy()),
>         ])
>     else:
>         vec = np.asarray(act.numpy()).ravel()[:7]
>     actions.append(vec)
>     if not task_str and "natural_language_instruction" in obs:
>         task_str = obs["natural_language_instruction"].numpy().decode("utf-8")
>     elif not task_str and "language_instruction" in step:
>         task_str = step["language_instruction"].numpy().decode("utf-8")
>
> actions = np.stack(actions)
> fig, axes = plt.subplots(2, 1, figsize=(10, 6))
> idx = np.linspace(0, len(imgs) - 1, 6, dtype=int)
> axes[0].imshow(np.concatenate([imgs[i] for i in idx], axis=1)); axes[0].axis("off")
> axes[0].set_title(f"Task: {task_str or '(unnamed)'}")
> for d, label in enumerate(["dx", "dy", "dz", "droll", "dpitch", "dyaw", "gripper"]):
>     if d < actions.shape[1]:
>         axes[1].plot(actions[:, d], label=label)
> axes[1].set_xlabel("Timestep"); axes[1].set_ylabel("Action"); axes[1].grid(True); axes[1].legend(ncol=4)
> plt.tight_layout(); plt.show()
> ```
> *Expected:* 6-frame storyboard above 7-D action traces showing the gripper transition on grasp.


## Solution — Ex 3

> [!check]- Solution — Ex 3
> | Property | Fractal (`fractal20220817_data` / RT-1) | BridgeData V2 (`bridge`) |
> |---|---|---|
> | **Embodiment** | Google Everyday Robot (mobile manip) | WidowX 250 6-DOF tabletop |
> | **Camera** | Egocentric head RGB (`image`) | Fixed side (`image_0`) + wrist |
> | **Hz** | ~3 Hz | ~5 Hz |
> | **Action** | Dict: `world_vector`(3) + `rotation_delta`(3) + `gripper_closedness_action`(1) | Flat 7-D `[dx,dy,dz,dr,dp,dy,grip]` |
> | **Gripper** | Relative delta (`[-1, +1]`) | Absolute (`0` closed / `1` open) |
>
> **Takeaway:** Un-normalized mixing gives the same scalar conflicting meanings — always standardize frame, units, Hz, and gripper polarity.

