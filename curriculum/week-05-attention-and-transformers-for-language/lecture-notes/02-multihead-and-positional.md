# Lecture 2 — Multi-head attention and positional encoding

Single-head self-attention is powerful but limited: one set of Q/K/V matrices can only learn *one* notion of "what to attend to." Real language needs many simultaneous relationships. Multi-head attention provides them, and positional encoding fixes the one thing attention throws away — order.

## Multi-head attention: several attentions in parallel

Instead of one attention with big vectors, run `h` attentions ("heads") in parallel, each with its own smaller Q/K/V projections, then concatenate their outputs and mix them with a final linear layer:

```
head_i = Attention(Q Wᵢ^Q, K Wᵢ^K, V Wᵢ^V)
MultiHead = Concat(head_1, ..., head_h) W^O
```

Why this helps: different heads specialize. Studied Transformers show heads that track syntactic dependencies (a verb attending to its subject), heads that attend to the previous token, heads that resolve coreference ("it" → "dog"), heads that attend to punctuation. One head cannot be a syntax tracker *and* a coreference resolver at once; eight heads can divide the labor. It is the attention analogue of using many convolutional filters. Total computation is similar because each head is smaller — you split the dimension across heads rather than adding cost.

```mermaid
flowchart TD
  X["Input x"] --> H1["Head 1 syntax"]
  X --> H2["Head 2 previous token"]
  X --> H3["Head 3 coreference"]
  X --> H4["Head 4 punctuation"]
  H1 --> C["Concatenate heads"]
  H2 --> C
  H3 --> C
  H4 --> C
  C --> O["Linear layer W-O"]
  O --> Out["MultiHead output"]
```
*Each head learns its own relationship in a smaller subspace, then all heads are concatenated and mixed back together.*

## Attention has no sense of order

Here is a subtle, crucial fact: self-attention is **permutation-equivariant**. Look again at `softmax(QKᵀ/√d_k)V` — it is a set operation. Shuffle the input tokens and you get the same outputs, just shuffled. The mechanism has *no idea* which token came first. For language, where "dog bites man" ≠ "man bites dog", that is unacceptable. We must inject position explicitly.

## Positional encoding: putting order back

Add a **positional encoding** to each token's embedding so that the vector carries both *what* the token is and *where* it sits. The original Transformer used fixed sinusoidal functions of the position:

```
PE(pos, 2i)   = sin(pos / 10000^(2i/d))
PE(pos, 2i+1) = cos(pos / 10000^(2i/d))
```

Different dimensions oscillate at different frequencies, giving each position a unique, smoothly varying signature that the model can learn to read — and, because it is a function of relative offsets, it generalizes to sequence lengths not seen in training. Modern models often use **learned** positional embeddings (a trainable vector per position) or **rotary** positional embeddings (RoPE, which rotates queries and keys by angle proportional to position). The details differ; the necessity does not — attention is orderless, so position must be added.

```python
x = token_embeddings + positional_encoding(seq_len, d_model)
```

## Putting it together conceptually

A token entering a Transformer layer is: its meaning (embedding) + its position (positional encoding). Multi-head self-attention then lets it gather relevant information from every other position, through several relationship-lenses at once. That enriched representation is what the rest of the block refines.

**Takeaway:** multiple attention heads let the model track several kinds of relationships simultaneously (syntax, coreference, adjacency), each in its own subspace. Because self-attention is orderless, positional encodings (sinusoidal, learned, or rotary) inject where each token sits. Meaning + position + multi-head attention is the core of every Transformer.
