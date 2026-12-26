# Open X-Embodiment (`open_x_embodiment`)

Straight from your X post (#17)! **1M+ real robot trajectories across 22 different robots** (Franka, UR5, WidowX, Google Everyday Robot, etc.) in a unified **RLDS format** — the "ImageNet moment" of robotics!

### Why Cross-Embodiment Pretraining Works

Teaching one robot arm to *"pick up the apple"* from scratch needs thousands of demos. Pretraining on **22 different robots** teaches shared physical common sense (*what an apple looks like, what approaching/grasping means*), so a brand-new robot only needs a handful of demos to adapt!

**Read / clone:** [Open X-Embodiment (`google-deepmind/open_x_embodiment`)](https://github.com/google-deepmind/open_x_embodiment) · [Official Open X Dataset Colab Notebook](https://github.com/google-deepmind/open_x_embodiment/blob/main/colabs/Open_X_Embodiment_Datasets.ipynb) · [Open X Project Page](https://robotics-transformer-x.github.io/)

### Daily milestones

- [ ] **Day 1 (~35 min) — Cross-Embodiment Motivation:** Watch [What Are Vision-Language-Action Models? (VLA Series Ep. 1)](https://www.youtube.com/watch?v=8dZUOo5xWFw) and skim the dataset matrix on the [Open X Project Page](https://robotics-transformer-x.github.io/) + [Open X-Embodiment (`google-deepmind/open_x_embodiment`)](https://github.com/google-deepmind/open_x_embodiment).
	- **Learn specifically:** What RLDS (Reinforcement Learning Datasets) stores per step (`observation`, `action`, `reward`, `is_first`, `is_last`) and why mixing 22 robots requires normalizing action spaces.
	- **Done when:** You open the [Official Open X Dataset Colab Notebook](https://github.com/google-deepmind/open_x_embodiment/blob/main/colabs/Open_X_Embodiment_Datasets.ipynb) and stream **Ex 1** without downloading terabytes.
- [ ] **Day 2 (~40 min) — Visualization & Standardization Audit:** Watch [Pi0 — Generalist VLA Policy for Robots (Ep. 2)](https://www.youtube.com/watch?v=ejk6-ffDXFw) (focus on cross-embodiment data mixture) and [A Gentle Introduction to Rerun](https://www.youtube.com/watch?v=kzafl642qqs) (first ~15 min on image + scalar logging).
	- **Learn specifically:** How camera perspective, control frequency (Hz), coordinate frame, and gripper polarity differ across datasets inside Open X.
	- **Done when:** You complete **Ex 2** (RGB + 7-D action plot) and **Ex 3** (2-dataset audit table).

### Try it

- [ ] **Ex 1 (Stream in Colab — Don't Fill Your SSD!):** Open the official Colab notebook and stream a small subset of episodes (e.g. BridgeData V2 or Fractal) without downloading terabytes locally!

> [!check]- Solution — Ex 1
> Run in Google Colab (streams directly from GCS shards — zero multi-TB download!):
> ```python
> # !pip install -q tensorflow tensorflow_datasets
> import tensorflow_datasets as tfds
>
> def stream_oxe_subset(dataset_name="fractal20220817_data", version="0.1.0", n_episodes=3):
>     builder = tfds.builder_from_directory(
>         builder_dir=f"gs://gresearch/robotics/{dataset_name}/{version}"
>     )
>     print(f"=== {dataset_name} ===")
>     print("Observation keys:", list(builder.info.features["steps"]["observation"].keys()))
>     ds = builder.as_dataset(split="train[:5]")
>     episodes = list(ds.take(n_episodes))
>     for i, ep in enumerate(episodes):
>         n_steps = sum(1 for _ in ep["steps"])
>         print(f"  episode {i}: {n_steps} steps")
>     return episodes
>
> episodes = stream_oxe_subset("fractal20220817_data", "0.1.0", n_episodes=2)
> ```
> *(Swap `"bridge"` / `"0.1.0"` to stream BridgeData V2; check the exact version tag in `Open_X_Embodiment_Datasets.ipynb` if a bucket updates.)*
>
> **Expected output:** Prints observation keys (RGB image, state, natural language instruction) and step counts for 2 streamed episodes while using `< 50 MB` of RAM/disk.

- [ ] **Ex 2 (Visualize Actions):** Plot an episode's RGB frames alongside its 7-D end-effector action `(dx, dy, dz, droll, dpitch, dyaw, gripper)` and task string.

> [!check]- Solution — Ex 2
> ```python
> import matplotlib.pyplot as plt
> import numpy as np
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
> # Strip of 6 evenly spaced keyframes
> idx = np.linspace(0, len(imgs) - 1, 6, dtype=int)
> strip = np.concatenate([imgs[i] for i in idx], axis=1)
> axes[0].imshow(strip); axes[0].axis("off")
> axes[0].set_title(f"Task: {task_str or '(unnamed)'}")
>
> labels = ["dx", "dy", "dz", "droll", "dpitch", "dyaw", "gripper"]
> for d in range(min(7, actions.shape[1])):
>     axes[1].plot(actions[:, d], label=labels[d])
> axes[1].set_xlabel("Timestep"); axes[1].set_ylabel("Action"); axes[1].grid(True); axes[1].legend(ncol=4)
> plt.tight_layout(); plt.show()
> ```
> **Expected output:** Top panel displays a 6-frame storyboard of the grasp; bottom panel overlays all 7 end-effector action curves cleanly showing the gripper step transition when closing onto the object.

- [ ] **Ex 3 (Action Space Audit):** Compare 2 different datasets inside Open X — how do their camera angles, control frequencies, and gripper conventions differ? *(This exact mismatch is why standardization matters!)*

> [!check]- Solution — Ex 3
> Reference comparison audit table (verify live keys in Colab via `builder.info.features`):
>
> | Property | Fractal (`fractal20220817_data` / RT-1) | BridgeData V2 (`bridge`) |
> |---|---|---|
> | **Robot Embodiment** | Google Everyday Robot (mobile manipulator) | WidowX 250 6-DOF tabletop arm |
> | **Primary Camera** | Egocentric head-mounted RGB (`image`) | Fixed side/3rd-person tabletop RGB (`image_0` + wrist) |
> | **Control Frequency** | ~3 Hz (coarse high-level steps) | ~5 Hz (tabletop teleop steps) |
> | **Action Representation** | Dict: `world_vector` (3) + `rotation_delta` (3) + `gripper_closedness_action` (1) | Flat 7-D vector: `[dx, dy, dz, droll, dpitch, dyaw, gripper]` |
> | **Gripper Convention** | Continuous relative closedness delta (`[-1, +1]`) | Binary/absolute open-close target (`0` closed / `1` open) |
>
> **Key takeaway:** Feeding raw un-normalized actions from both datasets into one VLA teaches conflicting meanings for the *exact same* number (e.g., gripper `0` = "hold" vs "crush closed"!). Standardizing frame, units, Hz, and gripper polarity is mandatory before pretraining.

---

← [[ACT & Diffusion Policy]]  |  **Next:** [[LeRobot End-to-End Pipeline]] — Unify datasets, training, evaluation, and future hardware deployment in one library.
