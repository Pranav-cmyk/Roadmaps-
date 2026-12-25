# Robotics Antigravity Plugin (`robotics-antigravity-plugin`)

Straight from your X post (#20)! Google DeepMind released agentic skills that let your coding agent **build MuJoCo scenes, write controllers, test in sim with NO hardware, and transfer to real arms like SO-101** once you get one!

### Agentic Closed-Loop Engineering

Traditional loop: write MJCF → run → crash → tweak gain → run (slow).
Agentic robotics loop: describe the task → agent drafts scene + controller → **runs physics checks & evaluates metrics in MuJoCo** → iterates until passing → hands you a verified simulation ready for hardware! *(Always keep a physical kill-switch when ever moving to real motors!)*

**Read / clone:** [Robotics Antigravity Plugin (`google-deepmind/robotics-antigravity-plugin`)](https://github.com/google-deepmind/robotics-antigravity-plugin)

### Watch & learn

1. **Modern Sim & Tooling Overview:** Watch [Deep-Dive Into Isaac Lab Workflows](https://www.youtube.com/watch?v=_UHxP0FbOws) and [Trossen AI — MuJoCo Tutorial](https://www.youtube.com/watch?v=CfE8tC7p3vs) so you know what simulator state/errors an AI coding agent should inspect.
2. **Physical AI Landscape:** Explore the curated walkthroughs on [Physical AI Hub](https://physicalaihub.in/learn.html).

### Try it

- [ ] **Ex 1 (Read Plugin Structure):** Browse the repo README and plugin categories (MuJoCo sim-only vs Robotics Planning & Control for SO-101 / Franka).
- [ ] **Ex 2 (Sim-Only Workflow):** Try a simulation-only task (e.g., build a pick-and-place tabletop MuJoCo scene and test a waypoint controller) and inspect the generated MJCF & controller code to understand *why* it works — never treat agent output as a black box!

---

← [[Isaac Lab (GPU RL)]]  |  **Next:** [[Deep RL Foundations (CS 285)]] — Learn the reinforcement learning math that teaches simulated robots to move.
