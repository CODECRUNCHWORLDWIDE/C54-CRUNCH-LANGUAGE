# Lecture 1 — Causal language modeling: predict the next token

BERT masks tokens in the middle and predicts them bidirectionally. GPT does something simpler and, it turns out, more general: predict the *next* token given everything before it, left to right. This is **causal** (or **autoregressive**) language modeling, and it is the objective behind the entire generative revolution.

## The objective in one line

Given a sequence of tokens, the model learns to predict token `t` from tokens `1 … t−1`:

```
maximize   Σ_t  log P(w_t | w_1, w_2, ..., w_{t-1})
```

Train this on enough text and the model must learn grammar, facts, reasoning patterns, and style — because all of those help predict the next word. "The capital of France is ___" is predicted correctly only by a model that knows the fact. Scale this objective up enough and next-token prediction alone produces the startling capabilities of large language models. That is the whole trick, and it is worth sitting with how simple it is.

## Masked attention makes it work on a Transformer

A decoder is a stack of Transformer blocks — the same blocks from Week 5 — with one change: **causal masking**. When token `t` computes attention, it must not see tokens `t+1, t+2, …` (the future it is trying to predict), or the task is trivial. We enforce this by setting the attention scores for future positions to −∞ before the softmax, so their weights become zero:

```python
mask = torch.triu(torch.ones(L, L), diagonal=1).bool()   # upper triangle = future
scores = scores.masked_fill(mask, float("-inf"))
weights = scores.softmax(dim=-1)                          # future gets weight 0
```

This triangular mask is the *only* structural difference between the BERT encoder block you built and a GPT decoder block. Encoder: full attention. Decoder: causal attention. One mask, two entire families of model.

## Autoregressive generation: predict, append, repeat

Once trained, the model generates by feeding its own output back in:

```
tokens = [prompt...]
for _ in range(max_new):
    logits = model(tokens)[-1]           # next-token distribution
    next_token = choose(logits)          # decoding strategy (Lecture 2)
    tokens.append(next_token)
    if next_token == EOS: break
```

Each new token conditions on everything generated so far. This is why the *decoding strategy* — how `choose` picks from the distribution — matters so much: errors and choices compound across hundreds of steps.

```mermaid
flowchart TD
  A["Prompt tokens"] --> B["Model computes next-token logits"]
  B --> C["Choose next token"]
  C --> D["Append token to sequence"]
  D --> E{"Token is EOS or max length"}
  E -->|No| B
  E -->|Yes| F["Stop and return generated text"]
```
*The autoregressive loop: each new token conditions on everything generated so far.*

## Training efficiency: all positions at once

A beautiful property: during *training*, you do not generate token-by-token. Because you already have the full target sequence, you feed the whole thing in one pass and, thanks to the causal mask, every position simultaneously predicts its next token with correct (past-only) context. This is called **teacher forcing** (you met it in Week 4) and it makes training fully parallel — one forward pass yields a loss at every position at once. Generation is sequential; training is parallel. That asymmetry is why these models are feasible to train yet slow to sample from.

## Encoder, decoder, encoder–decoder

Three Transformer configurations, three uses:

- **Encoder-only** (BERT): bidirectional understanding — classification, tagging, retrieval.
- **Decoder-only** (GPT): generation, and — as later weeks show — a shockingly general interface for *every* task by phrasing it as text.
- **Encoder–decoder** (T5, BART, the original Transformer): sequence-to-sequence tasks like translation and summarization, where you encode an input and decode an output.

```mermaid
flowchart TD
  T["Transformer block"] --> ENC["Encoder-only bidirectional attention"]
  T --> DEC["Decoder-only causal attention"]
  T --> ED["Encoder-decoder cross attention"]
  ENC --> ENCU["Classification tagging retrieval"]
  DEC --> DECU["Generation and general purpose interface"]
  ED --> EDU["Translation and summarization"]
```
*Three Transformer configurations and the task family each one suits.*

The field has largely converged on decoder-only models for general-purpose LLMs, because "predict the next token" turns out to subsume almost everything when scaled.

**Takeaway:** causal language modeling trains a Transformer *decoder* to predict the next token from left context only, enforced by a triangular attention mask — the single structural difference from a BERT encoder. Training is parallel (teacher forcing); generation is sequential (autoregressive). This one objective, scaled, is the foundation of every large language model.
