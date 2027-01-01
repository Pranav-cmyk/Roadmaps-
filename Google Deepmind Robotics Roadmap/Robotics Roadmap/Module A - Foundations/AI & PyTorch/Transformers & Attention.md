# Transformers & Attention

*1-Week Module · Module A (AI & PyTorch) · Goal: Code causal self-attention and train a Tiny GPT decoder block on your RTX 4060*

## 1. Introduction

**RT-2**, **OpenVLA**, **ACT**, **π0**, and **Gemini Robotics** are all Transformers attending over **camera patches + language + joint states**:

$$\text{Attention}(Q,K,V) = \text{softmax}\!\left(\frac{QK^\top}{\sqrt{d_k}}\right) V$$

An action **Query** (what the robot asks for) matches a red-block **Key** (labels describing each token) and reads its 3D location **Value** (the payload carried forward). Building this block from scratch prepares you directly for Stage 4 of the **Sim → Humanoid** progression (`ACT` / `SmolVLA` manipulation policies).

> **Build Your Own LLM / VLA (Stage 3 of 6):** Here you build your own decoder-only **Tiny GPT**. Later in `[[Gemini Robotics SDK & Frontier VLAs]]` you bolt vision patches + a 256-bin action head onto this exact Transformer block to make a **Mini-VLA from scratch**.

**Read / clone:** [Hugging Face NLP / LLM Course](https://huggingface.co/learn/llm-course/en/chapter1/1) · [LLMs From Scratch](../../Foundations/Module%20B/LLMs/LLMS%20from%20scratch.md)

## 2. Quickstart — Jump Straight to What We're Building

Run scaled dot-product causal self-attention in 5 lines of PyTorch:

```python
import math, torch, torch.nn.functional as F
Q = K = V = torch.randn(1, 4, 8)
mask = torch.triu(torch.ones(4, 4, dtype=torch.bool), 1)
w = F.softmax((Q @ K.transpose(-2, -1) / math.sqrt(8)).masked_fill(mask, float("-inf")), dim=-1)
print("row sums:", w.sum(-1).tolist(), "| out shape:", tuple((w @ V).shape))
```

**Expected output:** `row sums: [[1.0, 1.0, 1.0, 1.0]] | out shape: (1, 4, 8)`

## 3. Daily Milestones (1-Week Module)

### Day 1 (~35 min) — Attention Intuition

- [ ] Watch [3B1B — DL Ch. 5: Transformers (27m)](https://www.youtube.com/watch?v=wjZofJX0v4M) + [DL Ch. 6: Attention Step-by-Step](https://www.youtube.com/watch?v=eMlx5fFNoYc) *(short primer: [3B1B — LLMs Explained Briefly](https://www.youtube.com/watch?v=LPZh9BOjkQs))* + Ch. 1 of [HF LLM Course](https://huggingface.co/learn/llm-course/en/chapter1/1).
- [ ] **Book (*Illustrated Guide to AI*):** Read **Ch. 8 — Attention** (*"How DeepSeek rewrote the transformer"*, p. 269; Code p. 288, Ex p. 290).
- [ ] Focus on `Q/K/V`, the `-inf` causal mask (no peeking ahead), and $1/\sqrt{d_k}$ scaling.
- [ ] Complete **Ex 1 & Ex 3** and confirm every attention row sums to `1.0`.

> **Why it matters:** Attention lets a policy dynamically link a word like "red block" to the exact camera patch showing it.

**Try it:**

- [ ] **Ex 1 (Attention in 20 Lines):** Implement single-head **and** causal (no future peeking) self-attention in pure PyTorch without `nn.MultiheadAttention`. Print the attention weight matrix and verify rows sum to `1.0`.

> [!check]- Solution — Ex 1
> ```python
> import math, torch, torch.nn as nn, torch.nn.functional as F
> class SelfAttentionHead(nn.Module):
>     def __init__(self, d_model: int, d_k: int, causal: bool = True):
>         super().__init__()
>         self.Wq, self.Wk, self.Wv = nn.Linear(d_model, d_k, bias=False), nn.Linear(d_model, d_k, bias=False), nn.Linear(d_model, d_k, bias=False)
>         self.causal = causal
>     def forward(self, x):
>         B, T, _ = x.shape  # batch size, sequence length
>         Q, K, V = self.Wq(x), self.Wk(x), self.Wv(x)  # query, key, value
>         scores = (Q @ K.transpose(-2, -1)) / math.sqrt(K.shape[-1])  # scaled dot-product match
>         if self.causal:
>             mask = torch.triu(torch.ones(T, T, device=x.device, dtype=torch.bool), diagonal=1)  # future positions
>             scores = scores.masked_fill(mask, float("-inf"))  # -inf -> 0 after softmax
>         weights = F.softmax(scores, dim=-1)  # row probabilities sum to 1
>         return weights @ V, weights
> torch.manual_seed(0)
> out, w = SelfAttentionHead(16, 8, causal=True)(torch.randn(1, 5, 16))
> print("Causal attention weights:\n", w[0].detach().round(decimals=3))
> print("Row sums:", w.sum(dim=-1)[0].detach().tolist())
> assert torch.allclose(w.sum(dim=-1), torch.ones(1, 5))
> ```
> Upper triangle is `0.000` when `causal=True`; every row sums to `1.0`.

- [ ] **Ex 3 (Why Scale by √dk?):** Multiply two random Gaussian vectors of dimension `d = 1, 64, 512, 4096`. Observe how variance grows as `d`, pushing `softmax` (score-to-probability function) into flat saturated regions unless divided by $\sqrt{d}$!

> [!check]- Solution — Ex 3
> ```python
> import math, random, statistics
> rng = random.Random(0)
> for d in [1, 64, 512, 4096]:
>     dots = [sum(rng.gauss(0, 1) * rng.gauss(0, 1) for _ in range(d)) for _ in range(200)]
>     print(f"d={d:4d}  Var(q·k)={statistics.variance(dots):7.2f}  Var(q·k/√d)={statistics.variance([v / math.sqrt(d) for v in dots]):.2f}")
> ```
> Seed 0: `Var(q·k)` = `1.32, 76.56, 530.71, 3656.98` vs scaled `1.32, 1.20, 1.04, 0.89`. Without $1/\sqrt{d_k}$, `softmax` saturates one-hot with vanishing grads.

### Day 2 (~55 min) — Tiny GPT (Part 1)

- [ ] Watch **Part 1 (0:00–0:55)** of [Karpathy — Build GPT](https://www.youtube.com/watch?v=kCc8FmEb1nY) *(bigram baseline + self-attention trick)*.
- [ ] **Book (*Illustrated Guide to AI*):** Read **Ch. 7 — Mechanistic Interpretability** (*"The dark matter of AI"*, p. 245; Ex p. 265).
- [ ] Optional deeper intuition: [3B1B — DL Ch. 7: How Might LLMs Store Facts](https://www.youtube.com/watch?v=9-Jl0dxWQs8) · [Welch Labs — The Most Complex Model We Actually Understand](https://www.youtube.com/watch?v=D8GOeCFFby4).
- [ ] Focus on residual connections `x + block(ln(x))`, pre-LN (`LayerNorm` before each sub-layer), and positional embeddings (token order info).

> **Why it matters:** The same 30-line decoder block powers LLMs and modern autoregressive robot action models.

### Day 3 (~55 min) — Tiny GPT (Part 2) & Training

- [ ] Watch **Part 2 (0:55–1:50)** of [Karpathy — Build GPT](https://www.youtube.com/watch?v=kCc8FmEb1nY) *(multi-head attention, feed-forward, residual blocks)*.
- [ ] Run **Ex 2** to train Tiny GPT on your RTX 4060.

> **Why it matters:** Watching loss fall from `~4.2` to `~1.6` proves your multi-head causal Transformer actually learns sequence structure.

**Try it:**

- [ ] **Ex 2 (Build Tiny GPT):** Follow Karpathy's GPT walkthrough and train a character-level Transformer on a small text file on your RTX 4060.

> [!check]- Solution — Ex 2 (Compact Runnable Tiny GPT Starter)
> ```python
> import torch, torch.nn as nn, torch.nn.functional as F
> text = open("input.txt", "r", encoding="utf-8").read()
> chars = sorted(set(text))
> stoi = {ch: i for i, ch in enumerate(chars)}  # char -> token id
> data = torch.tensor([stoi[c] for c in text], dtype=torch.long)
> device = "cuda" if torch.cuda.is_available() else "cpu"
> V, T, D, H = len(chars), 64, 128, 4  # vocab, context len, width, heads
> class Block(nn.Module):
>     def __init__(self):
>         super().__init__()
>         self.ln1, self.ln2 = nn.LayerNorm(D), nn.LayerNorm(D)
>         self.attn = nn.MultiheadAttention(D, H, batch_first=True)
>         self.ff = nn.Sequential(nn.Linear(D, 4 * D), nn.GELU(), nn.Linear(4 * D, D))
>     def forward(self, x):
>         mask = torch.triu(torch.ones(x.size(1), x.size(1), device=x.device, dtype=torch.bool), 1)
>         h = self.ln1(x)  # pre-LN before attention
>         x = x + self.attn(h, h, h, attn_mask=mask, need_weights=False)[0]  # residual add
>         return x + self.ff(self.ln2(x))
> m = nn.ModuleDict({"tok": nn.Embedding(V, D), "pos": nn.Embedding(T, D),
>                    "blocks": nn.Sequential(*[Block() for _ in range(3)]),
>                    "ln": nn.LayerNorm(D), "head": nn.Linear(D, V)}).to(device)
> opt = torch.optim.AdamW(m.parameters(), lr=3e-4)
> for step in range(1000):
>     ix = torch.randint(len(data) - T - 1, (32,))
>     xb = torch.stack([data[i:i+T] for i in ix]).to(device)
>     yb = torch.stack([data[i+1:i+T+1] for i in ix]).to(device)
>     x = m["tok"](xb) + m["pos"](torch.arange(T, device=device))
>     loss = F.cross_entropy(m["head"](m["ln"](m["blocks"](x))).view(-1, V), yb.view(-1))
>     opt.zero_grad(); loss.backward(); opt.step()
>     if step % 250 == 0:
>         print(f"step={step:4d}  loss={loss.item():.3f}")
> ```
> <15s on RTX 4060; loss drops `~4.2 → ~1.6–1.9`.

### Day 4 (~35 min) — Tokenization & Systems

- [ ] Watch the first 25m of [GPT Tokenizer](https://www.youtube.com/watch?v=zduSFxRajkE) + bookmark [Intro to LLMs (`<= 55m` slice)](https://www.youtube.com/watch?v=zjkBMFhNj_g), [Deep Dive into LLMs](https://www.youtube.com/watch?v=7xTGNNLPyMI), & [Reproduce GPT-2](https://www.youtube.com/watch?v=l8pRSuU81PU) *(split into `<= 55m` parts if watched later)*.
- [ ] **Book (*Illustrated Guide to AI*):** Read **Ch. 6 — Neural Scaling Laws** (*"AI can't cross this line and we don't know why"*, p. 217; Ex p. 239).
- [ ] Compare binned action tokens (`RT-2`/`OpenVLA`, discrete buckets) vs continuous action tokens (`ACT`/`π0`, smooth floats).
- [ ] Write a 2-sentence VLA tokenization summary *(you'll plug this directly into the **Mini-VLA from Scratch** capstone in [[Gemini Robotics SDK & Frontier VLAs]])*.

> **Why it matters:** How you turn continuous joint angles into tokens decides whether a robot moves crisply or jitterily.

## 4. Key Terms Used

| Term / Symbol | Plain-English meaning |
|---|---|
| `Q` / `K` / `V` | Query (what I'm looking for), Key (what I offer), Value (info to copy) |
| `d_k` / `1/√d_k` | Key vector size / scaling factor that stops dot products from getting too huge |
| `softmax` | Turns raw match scores into probabilities that sum to `1.0` |
| `Kᵀ` | Transposed `K` matrix so `Q @ Kᵀ` computes all pairwise match scores |
| `Causal mask` (`-inf`) | Blocks tokens from peeking into the future (`-inf` becomes `0` after softmax) |
| `B, T, D, H` | Batch size, sequence length (time tokens), model width, attention heads |
| `V` (vocab) / `stoi` | Number of unique tokens / string-to-integer lookup table |
| `Pre-LN` / `LayerNorm` | Normalizing inputs *before* attention/MLP to keep training stable |
| `Residual` | Skip connection `x + block(x)` that gives gradients a clean highway |
| `Positional embedding` | Learned tag telling the model where each token sits in sequence order |
| `AdamW` / `GELU` | Standard Transformer optimizer / smooth nonlinear activation |
| `RT-2` / `OpenVLA` / `ACT` / `π0` | Modern robot Transformer & VLA (vision-language-action) policy families |

## 5. Next Module

← [[CNNs & Visual Features]]  |  **Next:** [[Diffusion, Flow Matching & GenAI]] — Handle multimodal robot actions where averaging ruins the motion.
