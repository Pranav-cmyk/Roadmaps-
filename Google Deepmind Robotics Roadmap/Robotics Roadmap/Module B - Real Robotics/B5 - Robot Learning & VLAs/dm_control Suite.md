# `dm_control` Suite (`google-deepmind/dm_control`)

Straight from your X post (#12)! **Google DeepMind's classic physics-based RL benchmark suite** — cartpole swing-up, walker, cheetah, quadruped, and humanoid tasks with crisp Python bindings and Colab tutorials.

### Observation → Policy → Action → Reward

Every `dm_control` task hands your policy a clean dictionary of physics observations (`joint_angles`, `joint_velocities`, `torso_height`), takes normalized actions in `[-1, +1]`, and returns a shaped **smooth reward in `[0, 1]`** (shaped with `tolerance()` — much easier to learn than sparse 0/1!).

**Read / clone:** [`dm_control` (`google-deepmind/dm_control`)](https://github.com/google-deepmind/dm_control) · [Official `dm_control` Tutorial Notebook](https://github.com/google-deepmind/dm_control/blob/main/dm_control/mujoco/tutorial.ipynb)

### Daily milestones

- [ ] **Day 1 (~35 min) — `dm_control` Environment Anatomy:** Watch Kevin Wood's [RL for Robotics (MuJoCo + Gymnasium)](https://www.youtube.com/watch?v=bPtiN8MS-LE) (focus on observation/action specs) and run through the first half of the [Official `dm_control` Tutorial Notebook](https://github.com/google-deepmind/dm_control/blob/main/dm_control/mujoco/tutorial.ipynb) from [`dm_control` (`google-deepmind/dm_control`)](https://github.com/google-deepmind/dm_control).
	- **Learn specifically:** How `env.reset()` / `env.step()` returns `time_step.observation` dicts, normalized `[-1, +1]` `action_spec()`, and `tolerance()`-shaped dense rewards in `[0, 1]`.
	- **Done when:** You finish **Ex 1** and **Ex 2** (heuristic beating random on `cartpole.balance`).
- [ ] **Day 2 (~45 min) — Continuous-Control RL & Rollout Video:** Watch [Build a Warehouse Robot on Your Laptop with MuJoCo](https://www.youtube.com/watch?v=KdyoJIRqdTw), pair with [David Silver RL — Lecture 7 (Policy Gradients)](https://www.youtube.com/watch?v=KHZVXao4qXs) (action-value/policy update intuition), and skim 1 episode of the [RL with MuJoCo Playlist](https://www.youtube.com/playlist?list=PLYExBrZNJeQg).
	- **Learn specifically:** Wrapping `dm_control` into a `gymnasium.Env` so standard SB3 PPO works cleanly, and rendering offscreen MP4s with `MUJOCO_GL=egl`.
	- **Done when:** You finish **Ex 3** and save a playable `walker_walk.mp4` rollout.

### Try it

- [ ] **Ex 1 (Run Tutorial Notebook):** Run `tutorial.ipynb` locally on Linux (set `MUJOCO_GL=egl` or `glfw`) or on Colab. Inspect `time_step.observation` and `action_spec()`.

> [!check]- Solution — Ex 1
> ```bash
> export MUJOCO_GL=egl   # headless Linux/Colab rendering (use glfw for local window)
> pip install dm_control imageio imageio-ffmpeg
> ```
> Inspect a `dm_control` task's exact observation dict, action bounds, and shaped reward:
> ```python
> from dm_control import suite
>
> env = suite.load(domain_name="cartpole", task_name="swingup")
> print("Action spec:", env.action_spec())
> print("Obs spec:   ", env.observation_spec())
>
> ts = env.reset()
> print("Initial step_type:", ts.step_type)
> for k, v in ts.observation.items():
>     print(f"  obs[{k!r}] shape={v.shape} dtype={v.dtype} val={v.round(3)}")
>
> ts = env.step([0.5])
> print("Step reward:", round(float(ts.reward), 4), "| discount:", ts.discount)
> ```
> **Expected output:** `action_spec` is `BoundedArray(shape=(1,), minimum=[-1.], maximum=[1.])`; `observation` holds `position` (shape `(3,)` = `[x, cos(θ), sin(θ)]`) and `velocity` (shape `(2,)`); `reward` is a smooth float in `[0, 1]`.

- [ ] **Ex 2 (Hand-Crafted Baseline):** Beat a random policy on `cartpole.balance` or `pendulum.swingup` using a 3-line heuristic controller before training RL.

> [!check]- Solution — Ex 2
> ```python
> import numpy as np
> from dm_control import suite
>
> def eval_controller(policy_fn, episodes=5, seed=0):
>     env = suite.load("cartpole", "balance", task_kwargs={"random": seed})
>     totals = []
>     for _ in range(episodes):
>         ts = env.reset()
>         ep_ret = 0.0
>         while not ts.last():
>             action = np.clip(policy_fn(ts.observation), -1.0, 1.0)
>             ts = env.step(action)
>             ep_ret += ts.reward
>         totals.append(ep_ret)
>     return float(np.mean(totals))
>
> rng = np.random.default_rng(0)
> rand_score = eval_controller(lambda obs: rng.uniform(-1, 1, size=(1,)))
>
> # 3-line PD heuristic using obs['position']=[x, cos(θ), sin(θ)] and obs['velocity']=[xdot, θdot]
> def heuristic_pd(obs):
>     x, _, sin_th = obs["position"]
>     x_dot, th_dot = obs["velocity"]
>     return np.array([-12.0 * sin_th - 2.5 * th_dot + 0.8 * x + 0.6 * x_dot])
>
> pd_score = eval_controller(heuristic_pd)
> print(f"Random policy avg return:    {rand_score:6.1f} / 1000")
> print(f"3-line PD heuristic return:  {pd_score:6.1f} / 1000")
> ```
> **Expected output:** Random scores ~`100–250 / 1000`; the 3-line PD heuristic scores **`> 950 / 1000`** immediately — proving why simple baselines should always precede RL training!

- [ ] **Ex 3 (Train PPO on Walker):** Train a PPO agent on `walker.walk` (or `humanoid.stand` on GPU/Colab) and render an MP4 rollout!

> [!check]- Solution — Ex 3
> ```bash
> pip install gymnasium stable-baselines3 imageio imageio-ffmpeg
> ```
> ```python
> import gymnasium as gym
> import imageio
> import numpy as np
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
>
>     def _flatten(self, obs_dict):
>         return np.concatenate([np.atleast_1d(v).ravel() for v in obs_dict.values()]).astype(np.float32)
>
>     def reset(self, seed=None, options=None):
>         ts = self.env.reset()
>         return self._flatten(ts.observation), {}
>
>     def step(self, action):
>         ts = self.env.step(action)
>         return self._flatten(ts.observation), float(ts.reward), False, ts.last(), {}
>
>     def render(self):
>         return self.env.physics.render(height=240, width=320, camera_id=0)
>
> env = DMControlGymWrapper("walker", "walk")
> model = PPO("MlpPolicy", env, learning_rate=3e-4, n_steps=2048, batch_size=64, verbose=1)
> model.learn(total_timesteps=200_000)  # bump to 1M on GPU/Colab for smooth stride
>
> obs, _ = env.reset()
> frames = []
> for _ in range(400):
>     action, _ = model.predict(obs, deterministic=True)
>     obs, _, _, done, _ = env.step(action)
>     frames.append(env.render())
>     if done:
>         break
>
> imageio.mimsave("walker_walk.mp4", frames, fps=30)
> print(f"Saved walker_walk.mp4 ({len(frames)} frames)")
> ```
> **Expected output:** `walker_walk.mp4` saves cleanly with 400 frames; mean rollout reward climbs steadily from ~`50` → `400–700+` as training scales from 200k to 1M steps.

---

← [[Deep RL Foundations (CS 285)]]  |  **Next:** [[MuJoCo Playground]] — Move up to GPU-accelerated sim-to-real environments for SO-101 and G1.
