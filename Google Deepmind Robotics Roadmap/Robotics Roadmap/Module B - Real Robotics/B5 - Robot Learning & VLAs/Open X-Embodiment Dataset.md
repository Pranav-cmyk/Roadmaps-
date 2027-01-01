# Open X-Embodiment (`open_x_embodiment`)

*1-Week Module · Module B5 (Robot Learning & VLAs) · Goal: Stream real cross-embodiment RLDS episodes from the cloud, visualize 7-D actions, and audit dataset mismatches*

## 1. Introduction

**Open X-Embodiment (`OXE`)** pools **1M+ real robot trajectories across 22 different robots** into one unified **`RLDS`** format—often called the *ImageNet moment* of robotics. Instead of training from scratch on one arm, models can pretrain across many arms and adapt to a new robot with far fewer demos.

In our **Sim → Humanoid** journey, this is where we learn why **cross-embodiment pretraining works**: pretraining across 22 embodiments (different robot bodies) learns shared visual-physical priors (*grasping, approaching, objects*), so a new robot adapts with far fewer demos.

**Read / clone:**
- [Open X-Embodiment (`google-deepmind/open_x_embodiment`)](https://github.com/google-deepmind/open_x_embodiment)
- [Official Open X Dataset Colab Notebook](https://github.com/google-deepmind/open_x_embodiment/blob/main/colabs/Open_X_Embodiment_Datasets.ipynb)
- [Open X Project Page](https://robotics-transformer-x.github.io/)

## 2. Quickstart — Jump Straight to What We're Building

Stream 2 real robot episodes straight into Colab RAM without filling your SSD with terabytes of data:

```python
import tensorflow_datasets as tfds

builder = tfds.builder_from_directory(builder_dir="gs://gresearch/robotics/fractal20220817_data/0.1.0")
print("Obs keys:", list(builder.info.features["steps"]["observation"].keys()))
```

**Expected output:** Prints observation dictionary keys using `< 50 MB` RAM/disk (no multi-terabyte download).

## 3. Daily Milestones (1-Week Module)

### Day 1 (~35 min) — Cross-Embodiment & RLDS

- [ ] Watch [What Are VLAs? (Ep. 1)](https://www.youtube.com/watch?v=8dZUOo5xWFw) (`<= 20 min`).
- [ ] Browse [Open X Project Page](https://robotics-transformer-x.github.io/) and [open_x_embodiment](https://github.com/google-deepmind/open_x_embodiment).
- [ ] Open [Colab Notebook](https://github.com/google-deepmind/open_x_embodiment/blob/main/colabs/Open_X_Embodiment_Datasets.ipynb) and stream **Ex 1**.

> **Why it matters:** Every dataset in `OXE` uses `RLDS` step fields (`observation`, `action`, `reward`, `is_first`, `is_last`)—knowing the schema plus action normalization lets you stream and inspect massive datasets with `< 50 MB` of disk.

**Try it:**

- [ ] **Ex 1 (Stream in Colab — Don't Fill Your SSD!):** Open the official Colab notebook and stream a small subset of episodes (e.g. BridgeData V2 or Fractal) without downloading terabytes locally! *(Uses `TFDS` cloud streaming from `gs://`.)*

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

---

### Day 2 (~40 min) — Visualization & Audit

- [ ] Watch [Pi0 VLA (Ep. 2)](https://www.youtube.com/watch?v=ejk6-ffDXFw) (data mix, `<= 20 min`).
- [ ] Watch [Rerun Intro](https://www.youtube.com/watch?v=kzafl642qqs) (Part 1: `0:00–15:00`, `<= 55 min`).
- [ ] Complete **Ex 2** (action plot) and **Ex 3** (2-dataset audit table).

> **Why it matters:** Different labs record with different cameras, `Hz`, coordinate frames, and gripper polarities—auditing them prevents feeding contradictory numbers into your model.

**Try it:**

- [ ] **Ex 2 (Visualize Actions):** Plot an episode's RGB frames alongside its 7-D end-effector (gripper tip) action `(dx, dy, dz, droll, dpitch, dyaw, gripper)` and task string.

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

- [ ] **Ex 3 (Action Space Audit):** Compare 2 different datasets inside Open X — how do their camera angles, control frequencies (`Hz`), and gripper conventions differ? *(This exact mismatch is why standardization matters!)*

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

### Day 3–7 (~15–20 min/day, Optional Stretch) — Spot-Check a Third Dataset

- [ ] **Day 3–7:** Swap in `"bridge"` inside `stream_oxe_subset` and verify how its gripper convention compares with `Fractal`.

> **Why it matters:** Auditing real dataset mismatches once will save you days of silent bugs when you train multi-dataset VLAs later.

## 4. Key Terms Used

| Term / Symbol | Plain-English meaning |
|---|---|
| `OXE` | **Open X-Embodiment**: community dataset uniting 1M+ real robot demonstrations from 22 robot platforms |
| `Cross-embodiment` | Training one model across different robot bodies (arms, mobile manipulators, grippers) |
| `RLDS` | **Reinforcement Learning Datasets**: standardized step-by-step episode format (`observation`, `action`, `reward`, `is_first`, `is_last`) |
| `TFDS` | **TensorFlow Datasets**: Python loader that streams subsets of cloud datasets without downloading terabytes |
| `gs://` | Google Cloud Storage URI path used to stream episodes straight into Colab RAM |
| `End-effector` | The robot's hand/gripper tip (often controlled in 3D space instead of raw joint angles) |
| `7-D` action `(dx, dy, dz, droll, dpitch, dyaw, gripper)` | Change in tip position (`dx,dy,dz`), change in tip tilt/rotation (`droll,dpitch,dyaw`), and gripper open/close command |
| `world_vector` / `rotation_delta` / `gripper_closedness_action` | RT-1 dictionary names for tip movement, tip rotation, and gripper command |
| `DOF` | **Degrees of Freedom**: number of independent movable joints (e.g. a `6-DOF` arm has 6 joints) |
| `Egocentric` | First-person camera mounted on the robot's head looking out at its own workspace |
| `Hz` | Control recording rate in steps per second (e.g. `3 Hz` = 3 actions/sec, `5 Hz` = 5 actions/sec) |
| `Relative delta` vs `Absolute` | Commanding a *change* from current gripper state (`[-1, +1]`) vs a fixed *position* (`0` closed / `1` open) |
| `Gripper polarity` | Which sign/number means open vs closed (inverted conventions cause robots to drop objects if un-normalized!) |
| `Action normalization` | Scaling and aligning units, coordinate frames, Hz, and gripper signs so datasets agree on what numbers mean |
| `RGB` | Standard color camera image (Red, Green, Blue) |
| `VLA` / `Rerun` | **Vision-Language-Action** model (`VLA`) and visual timeline debugger (`Rerun`) |
| `SSD` / `RAM` | Solid-state drive storage (`SSD`) vs temporary memory (`RAM`) — streaming avoids filling your disk |

## 5. Next Module

← [[ACT & Diffusion Policy]]  |  **Next:** [[LeRobot End-to-End Pipeline]] — Unify datasets, training, evaluation, and future hardware deployment in one library.
