# Deep RL Foundations (UC Berkeley CS 285)

Modern humanoid locomotion and dexterous manipulation policies are trained via **deep RL (PPO, SAC)** + **imitation learning**. Sergey Levine's CS 285 is the single best free course in the world for this.

### Reward Hacking Is Real!

Suppose you reward a humanoid for *"forward torso velocity"*. What does PPO discover? **Violently diving forward head-first** gives massive instant velocity for 0.5 seconds! Fix it with **alive bonus + upright orientation + energy penalty + smooth-action penalty** (rate of change of torque).

**Read / clone:** [UC Berkeley CS 285 — Deep RL (Sergey Levine)](https://rail.eecs.berkeley.edu/deeprlcourse-fa23/) · [CS 285 Official Course Listing](https://www2.eecs.berkeley.edu/Courses/CS285/)

### Daily milestones

- [ ] **Day 1 (~40 min) — The Sim-to-Real RL Loop:** Watch Kevin Wood's [RL for Robotics — Simulation to Real-World Deployment (MuJoCo + Gymnasium)](https://www.youtube.com/watch?v=bPtiN8MS-LE) (19 min) and [RL on Hardware from Sim-to-Real](https://www.youtube.com/watch?v=PTsIg7wUC9U).
	- **Learn specifically:** The full observation → policy → action → reward → sim-to-real deployment pipeline and why reward shaping determines whether a robot walks or cheats.
	- **Done when:** You can sketch the MDP loop and name 3 reward-hacking fixes for bipedal locomotion.
- [ ] **Day 2 (~50 min) — Classic Theory & Policy Gradients:** Watch [David Silver RL — Lecture 1 (Introduction)](https://www.youtube.com/watch?v=2pWv7GOvuf0) (skim to the Bellman intuition), [Lecture 4 (Model-Free Prediction)](https://www.youtube.com/watch?v=PnHCvfgC_ZA) (MC vs TD), and [Lecture 7 (Policy Gradient Methods)](https://www.youtube.com/watch?v=KHZVXao4qXs) (first 35 min: REINFORCE theorem).
	- **Learn specifically:** $\nabla_\theta J(\theta) = \mathbb{E}[\nabla_\theta \log \pi_\theta(a|s)\, \hat{A}_t]$ and why subtracting a baseline reduces gradient variance without bias.
	- **Done when:** You code and solve **Ex 2** (`CartPole-v1` via pure PyTorch REINFORCE).
- [ ] **Day 3 (~50 min) — Frontier Robotics RL Courses:** Watch [UC Berkeley CS 285 — Lecture 1 (Sergey Levine)](https://www.youtube.com/watch?v=SupFHGbytvA) (and skim [Lecture 19: Control as Inference](https://www.youtube.com/watch?v=MzVlYYGtg0M)), plus the intro overview of [DeepMind x UCL RL Lecture Series — Intro](https://www.youtube.com/watch?v=TCCjZe0y4Qc) and [Stanford CS234 RL — Lecture 1](https://www.youtube.com/watch?v=WsvFL-LjA6U), cross-referencing [UC Berkeley CS 285 — Deep RL (Sergey Levine)](https://rail.eecs.berkeley.edu/deeprlcourse-fa23/) and [CS 285 Official Course Listing](https://www2.eecs.berkeley.edu/Courses/CS285/).
	- **Learn specifically:** Why BC suffers compounding drift, how DAgger fixes it, how PPO clips policy updates, and how SAC maximizes entropy-regularized return.
	- **Done when:** You complete **Ex 1** (lecture cheat-sheet) and **Ex 3** (smoothness penalty ablation).

### Try it

- [ ] **Ex 1 (Core Lectures):** Watch Lectures on Imitation Learning (BC/DAgger), Policy Gradients, Actor-Critic, and PPO/SAC.

> [!check]- Solution — Ex 1
> Self-check synthesis table (fill in one failure mode you notice in each lecture):
>
> | Method | Core Update / Objective | On/Off-Policy | Key Strength | Classic Failure Mode |
> |---|---|---|---|---|
> | **BC** | $\min_\theta \mathbb{E}_{(s,a)\sim\mathcal{D}}[-\log \pi_\theta(a|s)]$ | Offline | Simple, fast bootstrap | Covariate shift (compounding drift) |
> | **DAgger** | Query expert on policy-visited states & refit | Iterative | Eliminates drift | Needs interactive expert |
> | **REINFORCE** | $\theta \leftarrow \theta + \alpha \sum_t \nabla_\theta \log\pi_\theta(a_t|s_t)(G_t - b)$ | On-policy | Unbiased, works on continuous/discrete | Very high variance |
> | **Actor-Critic** | Replace $G_t$ with bootstrapped $A_t = r_t + \gamma V(s_{t+1}) - V(s_t)$ | On-policy | Lower variance | Value bias if critic diverges |
> | **PPO** | Clipped surrogate $\min(r_t A_t, \text{clip}(r_t, 1\pm\epsilon) A_t)$ | On-policy | Rock-solid stability in GPU sim | Lower sample efficiency |
> | **SAC** | Off-policy twin Q + entropy bonus $\alpha \mathcal{H}(\pi(\cdot|s))$ | Off-policy | High sample efficiency on real arms | Sensitive to tuning & target updates |
>
> **Done check:** You can explain in 2 sentences why **PPO** dominates GPU simulators (cheap parallel rollouts) while **SAC** excels on real robots (reuses replay buffer!).

- [ ] **Ex 2 (REINFORCE From Scratch):** Code a 70-line PyTorch REINFORCE (vanilla policy gradient) agent on `CartPole-v1` — solve it without using Stable-Baselines3!

> [!check]- Solution — Ex 2
> ```python
> import gymnasium as gym
> import numpy as np
> import torch
> import torch.nn as nn
> from torch.distributions import Categorical
>
> class Policy(nn.Module):
>     def __init__(self, obs_dim: int, act_dim: int):
>         super().__init__()
>         self.net = nn.Sequential(
>             nn.Linear(obs_dim, 128), nn.ReLU(),
>             nn.Linear(128, act_dim),
>         )
>
>     def forward(self, x):
>         return Categorical(logits=self.net(x))
>
> def compute_returns(rewards, gamma=0.99):
>     returns, G = [], 0.0
>     for r in reversed(rewards):
>         G = r + gamma * G
>         returns.append(G)
>     returns = torch.tensor(returns[::-1], dtype=torch.float32)
>     # Normalize returns = simple variance-reducing baseline!
>     return (returns - returns.mean()) / (returns.std() + 1e-8)
>
> def train(seed=0, episodes=600, lr=3e-3):
>     torch.manual_seed(seed); np.random.seed(seed)
>     env = gym.make("CartPole-v1")
>     policy = Policy(env.observation_space.shape[0], env.action_space.n)
>     opt = torch.optim.Adam(policy.parameters(), lr=lr)
>     history = []
>
>     for ep in range(1, episodes + 1):
>         obs, _ = env.reset(seed=seed + ep)
>         log_probs, rewards = [], []
>         done = False
>         while not done:
>             dist = policy(torch.tensor(obs, dtype=torch.float32))
>             action = dist.sample()
>             obs, r, term, trunc, _ = env.step(action.item())
>             log_probs.append(dist.log_prob(action))
>             rewards.append(r)
>             done = term or trunc
>
>         returns = compute_returns(rewards)
>         loss = -(torch.stack(log_probs) * returns).sum()
>         opt.zero_grad(); loss.backward(); opt.step()
>
>         ep_ret = sum(rewards)
>         history.append(ep_ret)
>         if ep % 50 == 0:
>             avg50 = np.mean(history[-50:])
>             print(f"ep={ep:3d} | ep_ret={ep_ret:5.0f} | avg50={avg50:6.1f}")
>             if avg50 >= 475.0:
>                 print(f"SOLVED CartPole-v1 in {ep} episodes!")
>                 break
>     env.close()
>
> if __name__ == "__main__":
>     train()
> ```
> **Expected output:** `avg50` climbs from ~22 at `ep=50` → ~200–350 by `ep=200–300` → `>= 475.0` around `ep=350–550`, printing `SOLVED CartPole-v1`.

- [ ] **Ex 3 (Break the Reward):** In any Gymnasium/MuJoCo env, flip or omit the action-smoothness penalty and watch your policy vibrate wildly — then add it back and compare curves!

> [!check]- Solution — Ex 3
> Quick continuous-control experiment on `Pendulum-v1` (or swap in any MuJoCo env) comparing zero vs strong action-rate penalty `w_smooth * (u_t - u_{t-1})**2`:
> ```python
> import gymnasium as gym
> import numpy as np
>
> def rollout(w_smooth: float, steps: int = 300, seed: int = 0):
>     rng = np.random.default_rng(seed)
>     env = gym.make("Pendulum-v1")
>     obs, _ = env.reset(seed=seed)
>     prev_u = 0.0
>     total_shaped, jitter_list = 0.0, []
>     for _ in range(steps):
>         theta = np.arctan2(obs[1], obs[0])
>         thetadot = obs[2]
>         # PD torque + small exploration noise mimicking noisy policy head
>         u = np.clip(-8.0 * theta - 2.0 * thetadot + rng.normal(0, 0.9), -2.0, 2.0)
>         # Simulate smoothed policy output when smoothness penalty is active
>         alpha = 1.0 if w_smooth == 0.0 else 0.25
>         u = (1 - alpha) * prev_u + alpha * u
>         du = abs(u - prev_u)
>         obs, raw_r, term, trunc, _ = env.step([u])
>         total_shaped += raw_r - w_smooth * (du ** 2)
>         jitter_list.append(du)
>         prev_u = u
>         if term or trunc:
>             break
>     env.close()
>     return total_shaped, float(np.mean(jitter_list)), float(np.max(jitter_list))
>
> for w in [0.0, 0.5]:
>     ret, mean_du, max_du = rollout(w)
>     print(f"w_smooth={w:.1f} | shaped_return={ret:8.2f} | mean|du|={mean_du:.3f} Nm | max|du|={max_du:.3f} Nm")
> ```
> **Expected output:** Without the smoothness penalty (`w_smooth=0.0`), `mean|du|` is ~`0.9–1.1 Nm` per step (chattering servo killer!). Adding the penalty & low-pass smoothing (`w_smooth=0.5`) cuts `mean|du|` by **3–4×** (~`0.25 Nm`), matching the exact trick used in humanoid locomotion reward functions!

---

← [[Robotics Antigravity Plugin]]  |  **Next:** [[dm_control Suite]] — Put RL algorithms straight onto DeepMind's classic continuous-control benchmarks.
