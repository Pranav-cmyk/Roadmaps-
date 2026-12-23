# Transformers & Attention

Modern robot brains (**RT-2**, **OpenVLA**, **ACT**, **π0**, **Gemini Robotics**) are Transformers attending over **camera tokens + language tokens + robot joint states** to output motor actions!

### Attention = Soft Dictionary Lookup

Every token asks a **Query** (`Q`: *"what do I need?"*), every other token advertises a **Key** (`K`: *"what do I contain?"*), and offers a **Value** (`V`: *"here's my info!"*):
$$\text{Attention}(Q,K,V) = \text{softmax}\!\left(\frac{QK^\top}{\sqrt{d_k}}\right) V$$
In a robot: the **action query** asks *"where is the red block?"*, matches the **image patch key** showing the red block, and reads its 3D location **value**!

**Read / clone:** [Hugging Face NLP / LLM Course](https://huggingface.co/learn/llm-course/en/chapter1/1) *(from your canvas!)* · [LLMs From Scratch video link (your existing note)](../../Foundations/Module%20B/LLMs/LLMS%20from%20scratch.md)

### Try it

- [ ] **Ex 1 (Attention in 20 Lines):** Implement single-head **and** causal self-attention in pure PyTorch without `nn.MultiheadAttention`. Print the attention weight matrix and verify rows sum to `1.0`.
- [ ] **Ex 2 (Build Tiny GPT):** Follow Karpathy's GPT walkthrough and train a character-level Transformer on a small text file on your RTX 4060.
- [ ] **Ex 3 (Why Scale by √dk?):** Multiply two random Gaussian vectors of dimension `d = 1, 64, 512, 4096`. Observe how variance grows as `d`, pushing `softmax` into flat saturated regions unless divided by $\sqrt{d}$!

---

← [[CNNs & Visual Features]]  |  **Next:** [[Diffusion, Flow Matching & GenAI]] — Handle multimodal robot actions where averaging ruins the motion.
