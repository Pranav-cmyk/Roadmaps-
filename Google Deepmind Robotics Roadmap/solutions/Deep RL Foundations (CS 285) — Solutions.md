# Deep RL Foundations (CS 285) — Solutions
*Back to note: [[Deep RL Foundations (CS 285)]] · Rule: spend 30 min first, then close this file and rewrite from memory.*

## Solution — Ex 2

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


## Solution — Ex 1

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


## Solution — Ex 3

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

