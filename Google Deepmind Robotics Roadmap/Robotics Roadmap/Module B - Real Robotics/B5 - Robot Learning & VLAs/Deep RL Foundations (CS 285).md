# Deep RL Foundations (UC Berkeley CS 285)

*1-Week Module · Module B5 (Robot Learning & VLAs) · Goal: Master policy gradients, Actor-Critic/PPO/SAC trade-offs, and reward-hacking fixes from scratch*

## 1. Introduction

Humanoid locomotion and dexterous manipulation policies rely on **deep Reinforcement Learning (`RL`, like `PPO` and `SAC`)** plus **imitation learning**. Sergey Levine's UC Berkeley CS 285 is the gold-standard free course covering the core math and algorithms behind them.

In our **Sim → Humanoid** journey, this is the math engine behind every walking controller we'll train. One hard lesson up front — **reward hacking is real**: rewarding *"forward torso velocity"* makes **PPO** (a clipped RL algorithm) **dive head-first** for a 0.5 s burst. Fix it with **alive bonus + upright orientation + energy penalty + action-rate (smoothness) penalty**.

**Read / clone:**
- [UC Berkeley CS 285 — Deep RL (Sergey Levine)](https://rail.eecs.berkeley.edu/deeprlcourse-fa23/)
- [CS 285 Official Course Listing](https://www2.eecs.berkeley.edu/Courses/CS285/)

## 2. Quickstart — Jump Straight to What We're Building

Here is the core 5-line PyTorch **REINFORCE** update you'll build from scratch to solve `CartPole-v1` with zero black-box RL libraries:

```python
import torch

# Inside the training loop after finishing one episode:
# returns = normalized discounted rewards G_t
loss = -(torch.stack(log_probs) * returns).sum()
opt.zero_grad(); loss.backward(); opt.step()
```

**Expected output:** Running the full **Ex 2** script hits `avg50 >= 475.0` and prints `SOLVED CartPole-v1 in ~350–550 episodes!`.

## 3. Daily Milestones (1-Week Module)

### Day 1 (~40 min) — Sim-to-Real RL Loop

- [ ] Watch [RL for Robotics (MuJoCo + Gymnasium)](https://www.youtube.com/watch?v=bPtiN8MS-LE) (19 min).
- [ ] Watch [RL on Hardware](https://www.youtube.com/watch?v=PTsIg7wUC9U) (`<= 20 min`).
- [ ] Sketch the MDP loop (`obs → policy → action → reward → deploy`) and name 3 bipedal reward-hacking fixes.

> **Why it matters:** Every robotics RL pipeline shares the same loop; catching reward-hacking traps early prevents wasted GPU hours and damaged real motors.

---

### Day 2 (~50 min) — Bellman Equation & TD (Part 1)

- [ ] Watch [David Silver L1](https://www.youtube.com/watch?v=2pWv7GOvuf0) (Part 1: `0:00–45:00`, `<= 55 min` — Bellman equation & MDP intuition).
- [ ] Note the difference between state value `V(s)` and action value `Q(s, a)`.

> **Why it matters:** Every value-based and Actor-Critic algorithm builds on the Bellman equation — keeping this lecture split under 55 min lets the math actually sink in.

---

### Day 3 (~50 min) — MC vs TD & REINFORCE Intro

- [ ] Watch [David Silver L4](https://www.youtube.com/watch?v=PnHCvfgC_ZA) (Part 1: `0:00–45:00`, `<= 55 min` — MC vs TD).
- [ ] Finish sketching how **Temporal Difference** bootstraps mid-episode using `V(s_{t+1})` instead of waiting for `G_t`.

> **Why it matters:** Understanding MC vs TD explains why Actor-Critic learns faster with lower variance than vanilla policy gradients.

---

### Day 4 (~50 min) — Policy Gradients From Scratch

- [ ] Watch [David Silver L7](https://www.youtube.com/watch?v=KHZVXao4qXs) (Part 1: `0:00–35:00`, `<= 55 min` — REINFORCE).
- [ ] Complete **Ex 2** (solve `CartPole-v1` with REINFORCE from scratch).

> **Why it matters:** Policy gradients optimize $\nabla_\theta J(\theta) = \mathbb{E}[\nabla_\theta \log \pi_\theta(a|s)\, \hat{A}_t]$ (push up probabilities of better-than-average actions), and subtracting a baseline cuts gradient noise dramatically.

**Try it:**

- [ ] **Ex 2 (REINFORCE From Scratch):** Code a 70-line PyTorch REINFORCE (vanilla policy gradient) agent on `CartPole-v1` — solve it without using Stable-Baselines3!

> [!check]- Solution — Ex 2
> ```python
> import gymnasium as gym
> import numpy as np
> import torch, torch.nn as nn
> from torch.distributions import Categorical
>
> class Policy(nn.Module):
>     def __init__(self, obs_dim: int, act_dim: int):
>         super().__init__()
>         self.net = nn.Sequential(nn.Linear(obs_dim, 128), nn.ReLU(), nn.Linear(128, act_dim))
>     def forward(self, x):
>         return Categorical(logits=self.net(x))
>
> def compute_returns(rewards, gamma=0.99):
>     returns, G = [], 0.0
>     for r in reversed(rewards):
>         G = r + gamma * G
>         returns.append(G)
>     t = torch.tensor(returns[::-1], dtype=torch.float32)
>     return (t - t.mean()) / (t.std() + 1e-8)
>
> def train(seed=0, episodes=600, lr=3e-3):
>     torch.manual_seed(seed); np.random.seed(seed)
>     env = gym.make("CartPole-v1")
>     policy = Policy(env.observation_space.shape[0], env.action_space.n)
>     opt = torch.optim.Adam(policy.parameters(), lr=lr)
>     history = []
>     for ep in range(1, episodes + 1):
>         obs, _ = env.reset(seed=seed + ep)
>         log_probs, rewards, done = [], [], False
>         while not done:
>             dist = policy(torch.tensor(obs, dtype=torch.float32))
>             action = dist.sample()
>             obs, r, term, trunc, _ = env.step(action.item())
>             log_probs.append(dist.log_prob(action))
>             rewards.append(r)
>             done = term or trunc
>         loss = -(torch.stack(log_probs) * compute_returns(rewards)).sum()
>         opt.zero_grad(); loss.backward(); opt.step()
>         history.append(sum(rewards))
>         if ep % 50 == 0:
>             avg50 = np.mean(history[-50:])
>             print(f"ep={ep:3d} | ret={history[-1]:5.0f} | avg50={avg50:6.1f}")
>             if avg50 >= 475.0:
>                 print(f"SOLVED CartPole-v1 in {ep} episodes!")
>                 break
>     env.close()
>
> if __name__ == "__main__":
>     train()
> ```
> *Expected:* `avg50 >= 475.0` around `ep=350–550`.

---

### Day 5 (~50 min) — Frontier RL Courses (CS 285)

- [ ] Watch [CS 285 L1](https://www.youtube.com/watch?v=SupFHGbytvA) (Part 1: `0:00–50:00`, `<= 55 min`).
- [ ] Browse [CS 285 Course](https://rail.eecs.berkeley.edu/deeprlcourse-fa23/) · [Listing](https://www2.eecs.berkeley.edu/Courses/CS285/).
- [ ] Complete **Ex 1** (algorithm comparison table).

> **Why it matters:** Knowing when to use BC (quick start), DAgger (fix drift), PPO clipping (stable GPU sim), or SAC entropy (sample-efficient real robots) determines how you design every future controller.

**Try it:**

- [ ] **Ex 1 (Core Lectures):** Watch Lectures on Imitation Learning (BC/DAgger — copying demos vs querying an expert on drift states), Policy Gradients, Actor-Critic, and PPO/SAC.

> [!check]- Solution — Ex 1
> | Method | Core Update / Objective | On/Off | Strength | Failure Mode |
> |---|---|---|---|---|
> | **BC** | $\min_\theta \mathbb{E}_{(s,a)\sim\mathcal{D}}[-\log \pi_\theta(a|s)]$ | Offline | Fast bootstrap | Covariate shift (drift) |
> | **DAgger** | Query expert on policy states & refit | Iterative | Fixes drift | Needs live expert |
> | **REINFORCE** | $\theta \leftarrow \theta + \alpha \sum_t \nabla_\theta \log\pi_\theta(a_t|s_t)(G_t - b)$ | On-policy | Unbiased | High variance |
> | **Actor-Critic** | $A_t = r_t + \gamma V(s_{t+1}) - V(s_t)$ | On-policy | Lower variance | Critic bias/divergence |
> | **PPO** | $\min(r_t A_t, \text{clip}(r_t, 1\pm\epsilon) A_t)$ | On-policy | Stable in GPU sim | Low sample efficiency |
> | **SAC** | Twin Q + entropy $\alpha \mathcal{H}(\pi(\cdot|s))$ | Off-policy | Sample-efficient | Tuning-sensitive |
>
> **Check:** **PPO** dominates GPU sims (cheap parallel rollouts); **SAC** excels on real robots (replay buffer reuse).

---

### Day 6 (~50 min) — Reward Smoothness & Control as Inference

- [ ] Skim [L19: Control as Inference](https://www.youtube.com/watch?v=MzVlYYGtg0M) (Part 1: `0:00–45:00`, `<= 55 min`).
- [ ] Complete **Ex 3** (smoothness ablation).

> **Why it matters:** Without an action-rate smoothness penalty (`w_smooth`), even a high-reward policy vibrates violently and tears up real robot gearboxes.

**Try it:**

- [ ] **Ex 3 (Break the Reward):** In any Gymnasium/MuJoCo env, flip or omit the action-smoothness penalty (`w_smooth`, penalizing abrupt torque jumps) and watch your policy vibrate wildly — then add it back and compare curves!

> [!check]- Solution — Ex 3
> ```python
> import gymnasium as gym, numpy as np
>
> def rollout(w_smooth: float, steps: int = 300, seed: int = 0):
>     rng = np.random.default_rng(seed)
>     env = gym.make("Pendulum-v1")
>     obs, _ = env.reset(seed=seed)
>     prev_u, total, jitter = 0.0, 0.0, []
>     for _ in range(steps):
>         theta, thetadot = np.arctan2(obs[1], obs[0]), obs[2]
>         u = np.clip(-8.0 * theta - 2.0 * thetadot + rng.normal(0, 0.9), -2.0, 2.0)
>         alpha = 1.0 if w_smooth == 0.0 else 0.25
>         u = (1 - alpha) * prev_u + alpha * u
>         du = abs(u - prev_u)
>         obs, raw_r, term, trunc, _ = env.step([u])
>         total += raw_r - w_smooth * (du ** 2)
>         jitter.append(du)
>         prev_u = u
>         if term or trunc:
>             break
>     env.close()
>     return total, float(np.mean(jitter)), float(np.max(jitter))
>
> for w in [0.0, 0.5]:
>     ret, mean_du, max_du = rollout(w)
>     print(f"w_smooth={w:.1f} | return={ret:8.2f} | mean|du|={mean_du:.3f} Nm | max|du|={max_du:.3f} Nm")
> ```
> *Expected:* `w_smooth=0.5` cuts `mean|du|` ~3–4× (~`0.25` vs `0.9–1.1 Nm`).

---

### Day 7 (~45 min, Optional Bonus Lectures) — Alternative Perspectives

- [ ] Watch [DeepMind x UCL Intro](https://www.youtube.com/watch?v=TCCjZe0y4Qc) (Part 1: `0:00–45:00`, `<= 55 min`) **or** [Stanford CS234 L1](https://www.youtube.com/watch?v=WsvFL-LjA6U) (Part 1: `0:00–45:00`, `<= 55 min`).
- [ ] Write 3 bullet points comparing how different courses frame the RL loop.

> **Why it matters:** Hearing the same MDP/value ideas explained from a second angle locks in your intuition right before jumping into `dm_control` and `MuJoCo Playground`.

## 4. Key Terms Used

| Term / Symbol | Plain-English meaning |
|---|---|
| `RL` | **Reinforcement Learning**: training an agent by trial-and-error to maximize cumulative reward |
| `MDP` | **Markov Decision Process**: the RL loop of state `s` → action `a` → reward `r` → next state `s'` |
| `obs` / `s` / `a` / `r` | Observation (`obs`) / state `s`, action `a`, and scalar reward `r` received at each timestep |
| `π_θ(a\|s)` (policy) | Neural network with weights `θ` giving the probability of picking action `a` in state `s` |
| `J(θ)` / `∇_θ` / `𝔼[...]` | Expected total reward objective, gradient (slope) with respect to weights `θ`, and average (expectation) |
| `G_t` (return) | Total discounted reward from timestep `t` to the end of the episode (`G_t = r_t + γ r_{t+1} + ...`) |
| `γ` (gamma) | Discount factor (e.g. `0.99`) weighting immediate rewards slightly more than distant future ones |
| `V(s)` / `Q(s, a)` | **Value functions**: expected future return starting from state `s` (`V`), or from taking action `a` in `s` (`Q`) |
| `A_t` / `Â_t` (advantage) | How much better action `a_t` turned out than average in state `s_t`: `r_t + γ V(s_{t+1}) - V(s_t)` |
| `b` (baseline) | Subtracted reference value (often `V(s)` or mean return) that shrinks noisy gradient variance |
| `α` / `lr` | Learning rate (step size when updating weights `θ`) |
| `ε` (`clip(r_t, 1±ε)`) | PPO clip margin preventing any single policy update from changing the policy too drastically |
| `r_t` (ratio in PPO) | Probability ratio `π_new(a_t\|s_t) / π_old(a_t\|s_t)` measuring how much the action probability shifted |
| `ℋ(π(·\|s))` (entropy) | Measure of randomness in the policy; encouraging higher entropy keeps the agent exploring |
| `𝒟` (dataset) | Collection of recorded expert `(state, action)` pairs used in offline imitation learning |
| `MC` vs `TD` | **Monte Carlo** (wait until episode ends for return `G_t`) vs **Temporal Difference** (bootstrap mid-episode using `V(s_{t+1})`) |
| `BC` / `DAgger` | **Behavior Cloning** (copy expert offline) / **Dataset Aggregation** (ask expert to label mistakes on the policy's own states) |
| `Covariate shift` | Drift caused when small errors push a BC policy into states never seen in training demos |
| `REINFORCE` | Vanilla policy-gradient algorithm that nudges up log-probabilities of actions with high return |
| `Actor-Critic` | Pairs a policy (**Actor**, picks actions) with a value estimator (**Critic**, judges how good states are) |
| `PPO` | **Proximal Policy Optimization**: clipped, stable on-policy RL workhorse used in GPU simulators |
| `SAC` | **Soft Actor-Critic**: sample-efficient off-policy RL with twin Q-networks and entropy bonus (great on real robots) |
| `On-policy` vs `Off-policy` | Learns only from fresh rollouts of the current policy (`on-policy`) vs reuses old experience from a replay buffer (`off-policy`) |
| `Replay buffer` | Memory storing past `(s, a, r, s')` transitions so off-policy algorithms like SAC can train on them repeatedly |
| `Reward hacking` | When RL exploits a loophole in your reward (e.g. diving forward for speed) instead of solving the real task |
| `Action-rate` / `w_smooth` | Smoothness penalty on sudden torque changes `|du| = |u_t - u_{t-1}|` to stop violent motor jitter |
| `Nm` | Newton-meter, the SI unit of rotational torque |
| `Stable-Baselines3` (`SB3`) | Popular PyTorch library of ready-made RL algorithms (skipped in Ex 2 so you learn the mechanics) |
| `Gymnasium` / `MuJoCo` | Standard Python RL environment interface (`Gymnasium`) and fast physics simulator (`MuJoCo`) |
| `Ablation` | Controlled experiment flipping or removing one piece (like `w_smooth`) to measure its effect |

## 5. Next Module

← [[Robotics Antigravity Plugin]]  |  **Next:** [[dm_control Suite]] — Put RL algorithms straight onto DeepMind's classic continuous-control benchmarks.
