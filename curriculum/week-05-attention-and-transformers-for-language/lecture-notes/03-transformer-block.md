# Lecture 3 — The Transformer block: residuals, norm, and feed-forward

Attention is the star, but a Transformer *block* has three more parts that are not optional — without them, deep Transformers do not train. This lecture assembles the full block you will implement, part by part, and each part earns its place.

## The block, top to bottom

A single Transformer encoder block is:

```
# x: (seq_len, d_model), already carrying positional info
a = MultiHeadAttention(x)
x = LayerNorm(x + a)                 # residual + norm
f = FeedForward(x)                   # two linear layers with a nonlinearity
x = LayerNorm(x + f)                 # residual + norm
```

Two sub-layers — attention and feed-forward — each wrapped in a **residual connection** and a **layer normalization**. Stack `N` of these (6, 12, 24, 96...) and you have a Transformer encoder.

```mermaid
flowchart TD
  X["Input x with position"] --> A["Multi-Head Attention"]
  A --> AR["Add residual and Layer Norm"]
  X --> AR
  AR --> F["Feed-Forward Network"]
  F --> FR["Add residual and Layer Norm"]
  AR --> FR
  FR --> Next["Output to next block"]
```
*One Transformer block: attention and feed-forward, each wrapped in a residual connection and layer norm.*

## The position-wise feed-forward network

After attention mixes information *across* tokens, each token is passed independently through a small two-layer MLP that mixes information *within* the token's own vector:

```
FFN(x) = W_2 · GELU(W_1 · x + b_1) + b_2
```

The inner dimension is usually 4× `d_model` (e.g. 768 → 3072 → 768). This is where a large fraction of a Transformer's parameters — and much of its stored knowledge — actually live. A useful mental model: **attention decides what information to gather; the feed-forward network processes it.** Both are needed.

## Residual connections: the training highway

Each sub-layer's output is *added* to its input (`x + sublayer(x)`) rather than replacing it. This residual (or "skip") connection — the same idea as ResNet in vision — gives gradients a direct path from the loss back to every layer, so a 96-layer Transformer can train without the gradient vanishing on the way down. It also lets each layer learn a *refinement* of the representation rather than a from-scratch transformation. Remove the residuals and deep Transformers simply will not converge.

## Layer normalization: keeping activations sane

**Layer normalization** normalizes each token's vector to zero mean and unit variance (across its features), then rescales with learned parameters. It stabilizes training by keeping activations in a consistent range regardless of depth. (Layer norm, not batch norm, because sequence models have variable-length, variably-padded batches where per-feature batch statistics are unreliable.) Modern Transformers usually apply it *before* each sub-layer ("pre-norm"), which trains even more stably than the original post-norm shown above.

## Encoder vs decoder blocks — a preview

The block above is an **encoder** block: every token attends to every other token (bidirectional). A **decoder** block adds two things: (1) **masked** self-attention, where each token can only attend to earlier tokens (so it cannot cheat by seeing the future it is trying to predict), and (2) in encoder–decoder models, a cross-attention sub-layer attending to the encoder's output. Week 6's BERT is a stack of encoder blocks; Week 7's GPT is a stack of masked decoder blocks. Same block, two masks, two families.

## Why this architecture won

It is fully parallel (trains fast on huge data), has constant-length paths between any two tokens (no long-range decay), and scales cleanly — make it wider, deeper, and feed it more data and it reliably gets better. That scalability is the entire foundation of the large-language-model era.

**Takeaway:** a Transformer block = multi-head attention + a position-wise feed-forward network, each wrapped in a residual connection and layer normalization. Residuals make depth trainable; layer norm keeps activations stable; the feed-forward network processes what attention gathers. Stack the block, choose your attention mask, and you have BERT or GPT. Build it once this week and the rest of the course is variations on it.
