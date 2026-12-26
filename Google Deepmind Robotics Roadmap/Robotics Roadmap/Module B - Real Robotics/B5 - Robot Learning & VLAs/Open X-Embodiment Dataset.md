# Open X-Embodiment (`open_x_embodiment`)

**1M+ real trajectories across 22 robots** in unified **RLDS format** — the ImageNet moment of robotics.

### Why Cross-Embodiment Pretraining Works

Pretraining across 22 embodiments learns shared visual-physical priors (*grasping, approaching, objects*), so a new robot adapts with far fewer demos.

**Read / clone:** [Open X-Embodiment (`google-deepmind/open_x_embodiment`)](https://github.com/google-deepmind/open_x_embodiment) · [Official Open X Dataset Colab Notebook](https://github.com/google-deepmind/open_x_embodiment/blob/main/colabs/Open_X_Embodiment_Datasets.ipynb) · [Open X Project Page](https://robotics-transformer-x.github.io/)

### Daily milestones

- [ ] **Day 1 (~35 min) — Cross-Embodiment & RLDS:** [What Are VLAs? (Ep. 1)](https://www.youtube.com/watch?v=8dZUOo5xWFw), [Open X Project Page](https://robotics-transformer-x.github.io/), [open_x_embodiment](https://github.com/google-deepmind/open_x_embodiment). *Focus:* RLDS step fields (`observation`, `action`, `reward`, `is_first`, `is_last`) & action normalization. *Done:* open [Colab Notebook](https://github.com/google-deepmind/open_x_embodiment/blob/main/colabs/Open_X_Embodiment_Datasets.ipynb) and stream **Ex 1**.
- [ ] **Day 2 (~40 min) — Visualization & Audit:** [Pi0 VLA (Ep. 2)](https://www.youtube.com/watch?v=ejk6-ffDXFw) (data mix), [Rerun Intro](https://www.youtube.com/watch?v=kzafl642qqs) (first ~15 min). *Focus:* camera, Hz, frame, and gripper-polarity mismatches across datasets. *Done:* **Ex 2** plot + **Ex 3** 2-dataset table.

### Try it

- [ ] **Ex 1 (Stream in Colab — Don't Fill Your SSD!):** Open the official Colab notebook and stream a small subset of episodes (e.g. BridgeData V2 or Fractal) without downloading terabytes locally!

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

- [ ] **Ex 2 (Visualize Actions):** Plot an episode's RGB frames alongside its 7-D end-effector action `(dx, dy, dz, droll, dpitch, dyaw, gripper)` and task string.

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

- [ ] **Ex 3 (Action Space Audit):** Compare 2 different datasets inside Open X — how do their camera angles, control frequencies, and gripper conventions differ? *(This exact mismatch is why standardization matters!)*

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

---

← [[ACT & Diffusion Policy]]  |  **Next:** [[LeRobot End-to-End Pipeline]] — Unify datasets, training, evaluation, and future hardware deployment in one library.
