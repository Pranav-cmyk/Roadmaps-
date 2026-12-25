# Deep RL Foundations (UC Berkeley CS 285)

Modern humanoid locomotion and dexterous manipulation policies are trained via **deep RL (PPO, SAC)** + **imitation learning**. Sergey Levine's CS 285 is the single best free course in the world for this.

### Reward Hacking Is Real!

Suppose you reward a humanoid for *"forward torso velocity"*. What does PPO discover? **Violently diving forward head-first** gives massive instant velocity for 0.5 seconds! Fix it with **alive bonus + upright orientation + energy penalty + smooth-action penalty** (rate of change of torque).

**Read / clone:** [UC Berkeley CS 285 — Deep RL (Sergey Levine)](https://rail.eecs.berkeley.edu/deeprlcourse-fa23/) · [CS 285 Official Course Listing](https://www2.eecs.berkeley.edu/Courses/CS285/)

### Watch & learn

1. **19-Min Robotics Overview First (Kevin Wood):** Start with [RL for Robotics — Simulation to Real-World Deployment (MuJoCo + Gymnasium)](https://www.youtube.com/watch?v=bPtiN8MS-LE) and [RL on Hardware from Sim-to-Real](https://www.youtube.com/watch?v=PTsIg7wUC9U) so the whole model → train → deploy loop clicks immediately.
2. **Gentle Classic Theory:** Watch [David Silver RL — Lecture 1 (Introduction)](https://www.youtube.com/watch?v=2pWv7GOvuf0), [Lecture 4 (Model-Free Prediction)](https://www.youtube.com/watch?v=PnHCvfgC_ZA), and [Lecture 7 (Policy Gradient Methods)](https://www.youtube.com/watch?v=KHZVXao4qXs).
3. **Frontier Robotics RL Courses:** Dive into [DeepMind x UCL RL Lecture Series — Intro](https://www.youtube.com/watch?v=TCCjZe0y4Qc), [Stanford CS234 RL — Lecture 1](https://www.youtube.com/watch?v=WsvFL-LjA6U), and [UC Berkeley CS 285 — Lecture 1 (Sergey Levine)](https://www.youtube.com/watch?v=SupFHGbytvA) (+ [Lecture 19: Control as Inference](https://www.youtube.com/watch?v=MzVlYYGtg0M)).

### Try it

- [ ] **Ex 1 (Core Lectures):** Watch Lectures on Imitation Learning (BC/DAgger), Policy Gradients, Actor-Critic, and PPO/SAC.
- [ ] **Ex 2 (REINFORCE From Scratch):** Code a 70-line PyTorch REINFORCE (vanilla policy gradient) agent on `CartPole-v1` — solve it without using Stable-Baselines3!
- [ ] **Ex 3 (Break the Reward):** In any Gymnasium/MuJoCo env, flip or omit the action-smoothness penalty and watch your policy vibrate wildly — then add it back and compare curves!

---

← [[Robotics Antigravity Plugin]]  |  **Next:** [[dm_control Suite]] — Put RL algorithms straight onto DeepMind's classic continuous-control benchmarks.
