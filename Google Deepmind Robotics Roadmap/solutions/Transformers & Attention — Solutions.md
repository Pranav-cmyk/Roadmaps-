# Transformers & Attention — Solutions
*Back to note: [[Transformers & Attention]] · Rule: spend 30 min first, then close this file and rewrite from memory.*

## Solution — Ex 1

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


## Solution — Ex 3

> [!check]- Solution — Ex 3
> ```python
> import math, random, statistics
> rng = random.Random(0)
> for d in [1, 64, 512, 4096]:
>     dots = [sum(rng.gauss(0, 1) * rng.gauss(0, 1) for _ in range(d)) for _ in range(200)]
>     print(f"d={d:4d}  Var(q·k)={statistics.variance(dots):7.2f}  Var(q·k/√d)={statistics.variance([v / math.sqrt(d) for v in dots]):.2f}")
> ```
> Seed 0: `Var(q·k)` = `1.32, 76.56, 530.71, 3656.98` vs scaled `1.32, 1.20, 1.04, 0.89`. Without $1/\sqrt{d_k}$, `softmax` saturates one-hot with vanishing grads.


## Solution — Ex 2 (Compact Runnable Tiny GPT Starter)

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

