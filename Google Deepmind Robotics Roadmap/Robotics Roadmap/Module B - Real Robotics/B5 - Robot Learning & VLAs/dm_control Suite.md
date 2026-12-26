# `dm_control` Suite (`google-deepmind/dm_control`)

DeepMind's classic continuous-control RL benchmark suite: cartpole swing-up, walker, cheetah, quadruped, and humanoid tasks.

### Observation → Policy → Action → Reward

Each task returns observation dicts (`joint_angles`, `joint_velocities`, `torso_height`), takes actions in `[-1, +1]`, and gives dense `tolerance()`-shaped rewards in `[0, 1]`.

**Read / clone:** [`dm_control` (`google-deepmind/dm_control`)](https://github.com/google-deepmind/dm_control) · [Official `dm_control` Tutorial Notebook](https://github.com/google-deepmind/dm_control/blob/main/dm_control/mujoco/tutorial.ipynb)

### Daily milestones

- [ ] **Day 1 (~35 min) — Environment Anatomy:** [RL for Robotics (MuJoCo + Gym)](https://www.youtube.com/watch?v=bPtiN8MS-LE) (obs/action specs), [Tutorial Notebook](https://github.com/google-deepmind/dm_control/blob/main/dm_control/mujoco/tutorial.ipynb) ([`dm_control`](https://github.com/google-deepmind/dm_control)). *Focus:* `time_step.observation`, `[-1,1]` `action_spec()`, `tolerance()` rewards. *Done:* **Ex 1** + **Ex 2** heuristic beats random.
- [ ] **Day 2 (~45 min) — RL & Rollout Video:** [Warehouse Robot in MuJoCo](https://www.youtube.com/watch?v=KdyoJIRqdTw), [David Silver L7](https://www.youtube.com/watch?v=KHZVXao4qXs) (policy gradients), [RL with MuJoCo Playlist](https://www.youtube.com/playlist?list=PLYExBrZNJeQg) (1 ep). *Focus:* `gymnasium.Env` wrapper for SB3 PPO + `MUJOCO_GL=egl` rendering. *Done:* **Ex 3** `walker_walk.mp4` saved.

### Try it

- [ ] **Ex 1 (Run Tutorial Notebook):** Run `tutorial.ipynb` locally on Linux (set `MUJOCO_GL=egl` or `glfw`) or on Colab. Inspect `time_step.observation` and `action_spec()`.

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

- [ ] **Ex 3 (Train PPO on Walker):** Train a PPO agent on `walker.walk` (or `humanoid.stand` on GPU/Colab) and render an MP4 rollout!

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

← [[Deep RL Foundations (CS 285)]]  |  **Next:** [[MuJoCo Playground]] — Move up to GPU-accelerated sim-to-real environments for SO-101 and G1.
