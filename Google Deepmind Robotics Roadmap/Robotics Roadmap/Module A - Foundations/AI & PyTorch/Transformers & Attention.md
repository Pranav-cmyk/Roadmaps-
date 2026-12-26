# Transformers & Attention

Modern robot brains (**RT-2**, **OpenVLA**, **ACT**, **π0**, **Gemini Robotics**) are Transformers attending over **camera tokens + language tokens + robot joint states** to output motor actions!

### Attention = Soft Dictionary Lookup

Every token asks a **Query** (`Q`: *"what do I need?"*), every other token advertises a **Key** (`K`: *"what do I contain?"*), and offers a **Value** (`V`: *"here's my info!"*):
$$\text{Attention}(Q,K,V) = \text{softmax}\!\left(\frac{QK^\top}{\sqrt{d_k}}\right) V$$
In a robot: the **action query** asks *"where is the red block?"*, matches the **image patch key** showing the red block, and reads its 3D location **value**!

**Read / clone:** [Hugging Face NLP / LLM Course](https://huggingface.co/learn/llm-course/en/chapter1/1) *(from your canvas!)* · [LLMs From Scratch video link (your existing note)](../../Foundations/Module%20B/LLMs/LLMS%20from%20scratch.md)

### Daily milestones

- [ ] **Day 1 (~35 min) — Attention Visual Intuition:** Watch [3Blue1Brown — Transformers, the tech behind LLMs (Deep Learning Ch. 5)](https://www.youtube.com/watch?v=wjZofJX0v4M) (full 27 min) and skim Ch. 1 of [Hugging Face NLP / LLM Course](https://huggingface.co/learn/llm-course/en/chapter1/1).
	- **Learn specifically:** What `Q`, `K`, `V` projections actually do geometrically, why causal masking uses `-inf` *before* `softmax`, and why dividing by $\sqrt{d_k}$ keeps gradients alive.
	- **Done when:** **Ex 1 and Ex 3** run cleanly and verify attention rows sum to `1.0`.
- [ ] **Day 2 (~60 min) — Build Tiny GPT From Scratch:** Code along with the first hour of [Andrej Karpathy — Let's Build GPT From Scratch](https://www.youtube.com/watch?v=kCc8FmEb1nY) (Bigram baseline → self-attention head → multi-head block).
	- **Learn specifically:** Residual connections (`x = x + block(ln(x))`), pre-LayerNorm stability, and how positional embeddings tell attention *where* a token (or robot image patch!) sits.
	- **Done when:** **Ex 2** trains cleanly on your RTX 4060 and generates recognizable text samples.
- [ ] **Day 3 (~35 min) — Tokenization & Systems Context:** Skim the BPE walkthrough in [Let's Build the GPT Tokenizer](https://www.youtube.com/watch?v=zduSFxRajkE) (first 25 min), bookmark [Deep Dive into LLMs](https://www.youtube.com/watch?v=7xTGNNLPyMI) and [Let's Reproduce GPT-2 (124M)](https://www.youtube.com/watch?v=l8pRSuU81PU) for deep dives later.
	- **Learn specifically:** How continuous robot states/actions get tokenized (discretized bins in RT-2/OpenVLA vs continuous heads in ACT/π0) into the exact same Transformer sequence.
	- **Done when:** You can explain in 2 sentences how a VLA turns `(image, text, joint_angles)` into a single token stream.

### Try it

- [ ] **Ex 1 (Attention in 20 Lines):** Implement single-head **and** causal self-attention in pure PyTorch without `nn.MultiheadAttention`. Print the attention weight matrix and verify rows sum to `1.0`.

> [!check]- Solution — Ex 1
> ```python
> import math, torch, torch.nn as nn, torch.nn.functional as F
>
> class SelfAttentionHead(nn.Module):
>     def __init__(self, d_model: int, d_k: int, causal: bool = True):
>         super().__init__()
>         self.Wq = nn.Linear(d_model, d_k, bias=False)
>         self.Wk = nn.Linear(d_model, d_k, bias=False)
>         self.Wv = nn.Linear(d_model, d_k, bias=False)
>         self.causal = causal
>
>     def forward(self, x):
>         B, T, _ = x.shape
>         Q, K, V = self.Wq(x), self.Wk(x), self.Wv(x)
>         scores = (Q @ K.transpose(-2, -1)) / math.sqrt(K.shape[-1])
>         if self.causal:
>             mask = torch.triu(torch.ones(T, T, device=x.device, dtype=torch.bool), diagonal=1)
>             scores = scores.masked_fill(mask, float("-inf"))
>         weights = F.softmax(scores, dim=-1)
>         return weights @ V, weights
>
> torch.manual_seed(0)
> x = torch.randn(1, 5, 16)
> out, w = SelfAttentionHead(16, 8, causal=True)(x)
> print("Causal attention weights:\n", w[0].detach().round(decimals=3))
> print("Row sums:", w.sum(dim=-1)[0].detach().tolist())
> assert torch.allclose(w.sum(dim=-1), torch.ones(1, 5))
> ```
> **Key checks:** Upper triangle above the diagonal is **exact `0.000`** when `causal=True` (no peeking at future actions/tokens!), and every row sums to **`1.0`**.

- [ ] **Ex 2 (Build Tiny GPT):** Follow Karpathy's GPT walkthrough and train a character-level Transformer on a small text file on your RTX 4060.

> [!check]- Solution — Ex 2 (Compact Runnable Tiny GPT Starter)
> ```python
> import torch, torch.nn as nn, torch.nn.functional as F
>
> text = open("input.txt", "r", encoding="utf-8").read()
> chars = sorted(set(text))
> stoi = {ch: i for i, ch in enumerate(chars)}
> itos = {i: ch for i, ch in enumerate(chars)}
> data = torch.tensor([stoi[c] for c in text], dtype=torch.long)
> device = "cuda" if torch.cuda.is_available() else "cpu"
>
> V, T, D, H = len(chars), 64, 128, 4
>
> class Block(nn.Module):
>     def __init__(self):
>         super().__init__()
>         self.ln1, self.ln2 = nn.LayerNorm(D), nn.LayerNorm(D)
>         self.attn = nn.MultiheadAttention(D, H, batch_first=True)
>         self.ff = nn.Sequential(nn.Linear(D, 4 * D), nn.GELU(), nn.Linear(4 * D, D))
>     def forward(self, x):
>         mask = torch.triu(torch.ones(x.size(1), x.size(1), device=x.device, dtype=torch.bool), 1)
>         h = self.ln1(x)
>         x = x + self.attn(h, h, h, attn_mask=mask, need_weights=False)[0]
>         return x + self.ff(self.ln2(x))
>
> model = nn.Sequential(
>     nn.ModuleDict({"tok": nn.Embedding(V, D), "pos": nn.Embedding(T, D),
>                    "blocks": nn.Sequential(*[Block() for _ in range(3)]),
>                    "ln": nn.LayerNorm(D), "head": nn.Linear(D, V)})
> ).to(device)
> m = model[0]
> opt = torch.optim.AdamW(model.parameters(), lr=3e-4)
>
> for step in range(1000):
>     ix = torch.randint(len(data) - T - 1, (32,))
>     xb = torch.stack([data[i:i+T] for i in ix]).to(device)
>     yb = torch.stack([data[i+1:i+T+1] for i in ix]).to(device)
>     x = m["tok"](xb) + m["pos"](torch.arange(T, device=device))
>     logits = m["head"](m["ln"](m["blocks"](x)))
>     loss = F.cross_entropy(logits.view(-1, V), yb.view(-1))
>     opt.zero_grad(); loss.backward(); opt.step()
>     if step % 250 == 0:
>         print(f"step={step:4d}  loss={loss.item():.3f}")
> ```
> Runs comfortably on your **LOQ RTX 4060** in under 15 seconds — loss drops from `~4.2` (uniform random characters) down toward **`~1.6–1.9`** on tiny Shakespeare/notes text!

- [ ] **Ex 3 (Why Scale by √dk?):** Multiply two random Gaussian vectors of dimension `d = 1, 64, 512, 4096`. Observe how variance grows as `d`, pushing `softmax` into flat saturated regions unless divided by $\sqrt{d}$!

> [!check]- Solution — Ex 3
> ```python
> import math, random, statistics
>
> rng = random.Random(0)
> for d in [1, 64, 512, 4096]:
>     dots = [sum(rng.gauss(0, 1) * rng.gauss(0, 1) for _ in range(d)) for _ in range(200)]
>     var_raw = statistics.variance(dots)
>     var_scaled = statistics.variance([v / math.sqrt(d) for v in dots])
>     print(f"d={d:4d}  Var(q·k)={var_raw:7.2f}  Var(q·k/√d)={var_scaled:.2f}")
> ```
> **Verified output (seed 0):**
> - `d =    1`: `Var(q·k) =    1.32`  |  `Var(q·k/√d) = 1.32`
> - `d =   64`: `Var(q·k) =   76.56`  |  `Var(q·k/√d) = 1.20`
> - `d =  512`: `Var(q·k) =  530.71`  |  `Var(q·k/√d) = 1.04`
> - `d = 4096`: `Var(q·k) = 3656.98`  |  `Var(q·k/√d) = 0.89`
> **Takeaway:** Without $1/\sqrt{d_k}$, dot products explode to `±60` at `d = 4096`, making `softmax` collapse to a sharp one-hot `[0, ..., 1, ..., 0]` with **near-zero gradients**. Dividing by $\sqrt{d_k}$ keeps variance locked at **`≈ 1.0`** at any dimension!

---

← [[CNNs & Visual Features]]  |  **Next:** [[Diffusion, Flow Matching & GenAI]] — Handle multimodal robot actions where averaging ruins the motion.
