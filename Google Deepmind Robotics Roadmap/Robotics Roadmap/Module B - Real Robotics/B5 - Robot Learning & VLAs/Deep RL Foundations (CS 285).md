# Deep RL Foundations (UC Berkeley CS 285)

Modern humanoid locomotion and dexterous manipulation policies are trained via **deep RL (PPO, SAC)** + **imitation learning**. Sergey Levine's CS 285 is the single best free course in the world for this.

### Reward Hacking Is Real!

Suppose you reward a humanoid for *"forward torso velocity"*. What does PPO discover? **Violently diving forward head-first** gives massive instant velocity for 0.5 seconds! Fix it with **alive bonus + upright orientation + energy penalty + smooth-action penalty** (rate of change of torque).

**Read / clone:** [UC Berkeley CS 285 — Deep RL (Sergey Levine)](https://rail.eecs.berkeley.edu/deeprlcourse-fa23/) · [CS 285 Official Course Listing](https://www2.eecs.berkeley.edu/Courses/CS285/)

### Try it

- [ ] **Ex 1 (Core Lectures):** Watch Lectures on Imitation Learning (BC/DAgger), Policy Gradients, Actor-Critic, and PPO/SAC.
- [ ] **Ex 2 (REINFORCE From Scratch):** Code a 70-line PyTorch REINFORCE (vanilla policy gradient) agent on `CartPole-v1` — solve it without using Stable-Baselines3!
- [ ] **Ex 3 (Break the Reward):** In any Gymnasium/MuJoCo env, flip or omit the action-smoothness penalty and watch your policy vibrate wildly — then add it back and compare curves!

---

← [[Robotics Antigravity Plugin]]  |  **Next:** [[dm_control Suite]] — Put RL algorithms straight onto DeepMind's classic continuous-control benchmarks.
