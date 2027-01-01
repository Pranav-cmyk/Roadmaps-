# `dm_control` Suite (`google-deepmind/dm_control`)

*1-Week Module · Module B5 (Robot Learning & VLAs) · Goal: Inspect observation/action specs, beat random with a PD heuristic, and train PPO on walker.walk*

## 1. Introduction

`dm_control` is DeepMind's classic continuous-control **Reinforcement Learning (`RL`)** benchmark suite covering cartpole swing-up, walker, cheetah, quadruped, and humanoid tasks. It gives you clean, predictable physics tasks to test RL algorithms before scaling up to GPU simulators.

In our **Sim → Humanoid** progression, every task follows the clean **Observation → Policy → Action → Reward** contract: each task returns observation dicts (`joint_angles`, `joint_velocities`, `torso_height`), takes actions in `[-1, +1]`, and gives dense `tolerance()`-shaped rewards in `[0, 1]` (smooth partial credit instead of all-or-nothing).

**Read / clone:**
- [`dm_control` (`google-deepmind/dm_control`)](https://github.com/google-deepmind/dm_control)
- [Official `dm_control` Tutorial Notebook](https://github.com/google-deepmind/dm_control/blob/main/dm_control/mujoco/tutorial.ipynb)

## 2. Quickstart — Jump Straight to What We're Building

Load `cartpole.swingup` headless and inspect its exact action bounds and dense reward in 6 lines:

```python
from dm_control import suite

env = suite.load(domain_name="cartpole", task_name="swingup")
ts = env.reset()
ts = env.step([0.5])
print("Action:", env.action_spec(), "| Reward:", round(float(ts.reward), 4))
```

**Expected output:** `BoundedArray(shape=(1,), [-1, 1])` with reward cleanly shaped inside `[0, 1]`.

## 3. Daily Milestones (1-Week Module)

### Day 1 (~35 min) — Environment Anatomy

- [ ] Watch [RL for Robotics (MuJoCo + Gym)](https://www.youtube.com/watch?v=bPtiN8MS-LE) (obs/action specs, `<= 20 min`).
- [ ] Work through [Tutorial Notebook](https://github.com/google-deepmind/dm_control/blob/main/dm_control/mujoco/tutorial.ipynb) ([`dm_control`](https://github.com/google-deepmind/dm_control)).
- [ ] Complete **Ex 1** and **Ex 2** (PD heuristic beats random).

> **Why it matters:** Inspecting `time_step.observation`, `[-1,1]` `action_spec()`, and `tolerance()` rewards—and beating random with a 3-line controller—proves your environment and signs are correct before spending time on RL.

**Try it:**

- [ ] **Ex 1 (Run Tutorial Notebook):** Run `tutorial.ipynb` locally on Linux (set `MUJOCO_GL=egl` for headless GPU or `glfw` for a window) or on Colab. Inspect `time_step.observation` and `action_spec()`.

> [!check]- Solution — Ex 1
> ```bash
> export MUJOCO_GL=egl
> pip install dm_control imageio imageio-ffmpeg
> ```
> ```python
> from dm_control import suite
>
> env = suite.load(domain_name="cartpole", task_name="swingup")
> print("Action:", env.action_spec())
> print("Obs:   ", env.observation_spec())
> ts = env.reset()
> for k, v in ts.observation.items():
>     print(f"  obs[{k!r}] shape={v.shape} dtype={v.dtype} val={v.round(3)}")
> ts = env.step([0.5])
> print("Reward:", round(float(ts.reward), 4), "| discount:", ts.discount)
> ```
> *Expected:* `BoundedArray(shape=(1,), [-1, 1])`, `position` `(3,)` + `velocity` `(2,)`, reward in `[0, 1]`.

- [ ] **Ex 2 (Hand-Crafted Baseline):** Beat a random policy on `cartpole.balance` or `pendulum.swingup` using a 3-line heuristic (`PD`) controller before training RL.

> [!check]- Solution — Ex 2
> ```python
> import numpy as np
> from dm_control import suite
>
> def eval_controller(policy_fn, episodes=5, seed=0):
>     env = suite.load("cartpole", "balance", task_kwargs={"random": seed})
>     totals = []
>     for _ in range(episodes):
>         ts, ep_ret = env.reset(), 0.0
>         while not ts.last():
>             ts = env.step(np.clip(policy_fn(ts.observation), -1.0, 1.0))
>             ep_ret += ts.reward
>         totals.append(ep_ret)
>     return float(np.mean(totals))
>
> rng = np.random.default_rng(0)
> rand_score = eval_controller(lambda obs: rng.uniform(-1, 1, size=(1,)))
> def heuristic_pd(obs):
>     x, _, sin_th = obs["position"]
>     x_dot, th_dot = obs["velocity"]
>     return np.array([-12.0 * sin_th - 2.5 * th_dot + 0.8 * x + 0.6 * x_dot])
>
> print(f"Random: {rand_score:6.1f}/1000 | PD heuristic: {eval_controller(heuristic_pd):6.1f}/1000")
> ```
> *Expected:* Random ~`100–250`; PD heuristic **`> 950 / 1000`**.

---

### Day 2 (~45 min) — RL & Rollout Video

- [ ] Watch [Warehouse Robot in MuJoCo](https://www.youtube.com/watch?v=KdyoJIRqdTw) (`<= 20 min`).
- [ ] Watch [David Silver L7](https://www.youtube.com/watch?v=KHZVXao4qXs) (Part 1: `0:00–20:00`, `<= 55 min` — policy gradients recap).
- [ ] Watch 1 episode from [RL with MuJoCo Playlist](https://www.youtube.com/playlist?list=PLYExBrZNJeQg) (`<= 15 min`).
- [ ] Complete **Ex 3** (save `walker_walk.mp4`).

> **Why it matters:** Writing a `gymnasium.Env` wrapper lets you plug any `dm_control` task into `SB3` `PPO`, and `MUJOCO_GL=egl` lets you render rollout videos even on headless servers and Colab.

**Try it:**

- [ ] **Ex 3 (Train PPO on Walker):** Train a **PPO** agent on `walker.walk` (or `humanoid.stand` on GPU/Colab) and render an MP4 rollout!

> [!check]- Solution — Ex 3
> ```bash
> pip install gymnasium stable-baselines3 imageio imageio-ffmpeg
> ```
> ```python
> import gymnasium as gym, imageio, numpy as np
> from dm_control import suite
> from stable_baselines3 import PPO
>
> class DMControlGymWrapper(gym.Env):
>     def __init__(self, domain="walker", task="walk", seed=0):
>         self.env = suite.load(domain, task, task_kwargs={"random": seed})
>         spec = self.env.action_spec()
>         self.action_space = gym.spaces.Box(spec.minimum.astype(np.float32), spec.maximum.astype(np.float32))
>         obs = self._flatten(self.env.reset().observation)
>         self.observation_space = gym.spaces.Box(-np.inf, np.inf, shape=obs.shape, dtype=np.float32)
>     def _flatten(self, obs_dict):
>         return np.concatenate([np.atleast_1d(v).ravel() for v in obs_dict.values()]).astype(np.float32)
>     def reset(self, seed=None, options=None):
>         return self._flatten(self.env.reset().observation), {}
>     def step(self, action):
>         ts = self.env.step(action)
>         return self._flatten(ts.observation), float(ts.reward), False, ts.last(), {}
>     def render(self):
>         return self.env.physics.render(height=240, width=320, camera_id=0)
>
> env = DMControlGymWrapper("walker", "walk")
> model = PPO("MlpPolicy", env, learning_rate=3e-4, n_steps=2048, batch_size=64, verbose=1)
> model.learn(total_timesteps=200_000)
> obs, _ = env.reset()
> frames = []
> for _ in range(400):
>     action, _ = model.predict(obs, deterministic=True)
>     obs, _, _, done, _ = env.step(action)
>     frames.append(env.render())
>     if done:
>         break
> imageio.mimsave("walker_walk.mp4", frames, fps=30)
> print(f"Saved walker_walk.mp4 ({len(frames)} frames)")
> ```
> *Expected:* `walker_walk.mp4` saved (bump to 1M steps on GPU for smooth stride; reward climbs ~`50 → 400–700+`).

---

### Day 3–7 (~15–25 min/day, Optional Stretch) — Push to 1M Steps

- [ ] **Day 3–7:** Bump `total_timesteps` to `1_000_000` on GPU/Colab and compare your `walker_walk.mp4` stride against the 200k run.

> **Why it matters:** Seeing a choppy 200k policy mature into a smooth stride sets your intuition for how many steps **Unitree G1** locomotion needs next.

## 4. Key Terms Used

| Term / Symbol | Plain-English meaning |
|---|---|
| `dm_control` | Google DeepMind's Python library wrapping MuJoCo with standard RL benchmark tasks |
| `RL` | **Reinforcement Learning**: training a policy through trial and error using rewards |
| `Continuous control` | Outputting smooth real-valued numbers (like motor torques in `[-1, +1]`) instead of discrete left/right clicks |
| `observation` / `obs_dict` | Dictionary of sensor readings returned each step (`joint_angles`, `joint_velocities`, `torso_height`, etc.) |
| `action_spec()` / `BoundedArray` | Metadata describing action shape, dtype, and allowed `[-1, +1]` control range |
| `tolerance()` reward | Smoothly shaped reward in `[0, 1]` giving partial credit as the robot gets closer to the goal |
| `discount` / `ts.last()` | Future-reward multiplier (`0` on terminal step, usually `1.0`) and flag indicating the episode ended |
| `MUJOCO_GL=egl` / `glfw` | Graphics backend: headless GPU rendering (`egl`, great for Linux/Colab) vs desktop window (`glfw`) |
| `PD heuristic` | Simple hand-written controller using **Proportional** (angle error) and **Derivative** (angular speed) terms |
| `sin_th`, `x_dot`, `th_dot` | Pole tilt sine (`sin θ`), cart horizontal velocity (`ẋ`), and pole angular speed (`θ̇`) |
| `Rollout` | One full simulated run of a policy from start to episode end |
| `PPO` / `MlpPolicy` | **Proximal Policy Optimization** RL algorithm using a standard multi-layer perceptron (`MLP`) neural network |
| `SB3` (`stable-baselines3`) | Popular PyTorch library of ready-to-use RL algorithms |
| `gymnasium.Env` wrapper | Adapter turning `dm_control`'s dictionary observations into flat vectors that `SB3` expects |
| `n_steps`, `batch_size`, `total_timesteps` | PPO rollout buffer length before each update (`2048`), minibatch size (`64`), and total sim steps trained (`200_000`) |
| `deterministic=True` | Uses the policy's mean action (no exploration noise) during evaluation videos |
| `MP4` / `fps` | Saved video file and its playback frames per second |

## 5. Next Module

← [[Deep RL Foundations (CS 285)]]  |  **Next:** [[MuJoCo Playground]] — Move up to GPU-accelerated sim-to-real environments for SO-101 and G1.
