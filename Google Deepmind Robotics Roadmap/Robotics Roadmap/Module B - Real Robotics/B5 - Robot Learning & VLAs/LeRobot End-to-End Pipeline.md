# LeRobot Pipeline (`huggingface/lerobot`)

Straight from your X post (#18)! **LeRobot** is the Hugging Face of robotics — one clean PyTorch library to **load public datasets, train ACT / Diffusion / SmolVLA policies, evaluate in sim, and deploy on SO-101** once you buy hardware!

### One Pipeline, Many Policies

In LeRobot, swapping from **ACT** to **Diffusion Policy** to **SmolVLA** uses the *exact same* `LeRobotDataset` format (`observation.images.*`, `observation.state`, `action`) — letting you run fair apples-to-apples science experiments!

**Read / clone:** [LeRobot (`huggingface/lerobot`)](https://github.com/huggingface/lerobot) · [LeRobot Docs](https://huggingface.co/docs/lerobot/en/index) · [Hugging Face Robotics Course (Free, No Hardware Needed!)](https://huggingface.co/learn/robotics-course/en/unit0/1) · [LeRobot Compute & Hardware Guide](https://huggingface.co/docs/lerobot/en/index)

### Watch & learn

1. **Official Free Structured Course:** Follow the [Hugging Face Robotics Course](https://huggingface.co/learn/robotics-course/en/unit0/1) alongside the repo.
2. **Complete Video Walkthroughs:** Watch [Running AI Robotics Experiments at Home with LeRobot](https://www.youtube.com/watch?v=DeBLc2D6bvg), [SO-101 + LeRobot + ACT + SmolVLA Full Pipeline](https://www.youtube.com/watch?v=Q4p03s60MQQ), [No-Code LeRobot + SO-101](https://www.youtube.com/watch?v=7tGT8hqRSAo), and [Introducing LeLab](https://www.youtube.com/watch?v=VqyKUuW9V1g).

### Try it — Portfolio Stage 4

- [ ] **Ex 1 (Start HF Robotics Course):** Complete Unit 0–2 of Hugging Face's free Robotics Course.
- [ ] **Ex 2 (Inspect a Dataset):** Load a small sim dataset (like `lerobot/pusht` or `aloha_sim`) with `LeRobotDataset` and log 1 episode of camera video + action plots in **Rerun**!
- [ ] **Ex 3 (Train & Beat Baseline):** Train **ACT** (local RTX 4060 or Colab), evaluate 20 sim rollouts, record failure videos, and try ONE hypothesis to improve success rate (more demos, longer training, or image augmentation)!

---

← [[Open X-Embodiment Dataset]]  |  **Next:** [[Gemini Robotics SDK & Frontier VLAs]] — Close the loop with generalist Vision-Language-Action and embodied reasoning models.
