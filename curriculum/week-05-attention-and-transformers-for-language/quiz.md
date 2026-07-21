# Week 5 — Quiz

Ten questions. Answer key below.

**1. Self-attention builds a token's new representation as:**

- A. Its embedding unchanged
- B. A convolution over the sequence
- C. The average of its neighbors only
- D. A softmax-weighted sum of all tokens' value vectors

**2. In attention, the query, key, and value are:**

- A. The same vector
- B. Fixed constants
- C. Three learned projections of each token's representation
- D. The positional encodings

**3. The scaling factor √d_k in scaled dot-product attention:**

- A. Speeds up the softmax
- B. Increases the number of heads
- C. Adds positional information
- D. Keeps dot-product scores from growing large and saturating the softmax

**4. Compared to an RNN, self-attention connects two distant tokens in:**

- A. Never
- B. One step, a constant-length path
- C. A number of steps equal to their distance
- D. Two epochs

**5. Multiple attention heads are useful because they:**

- A. Let the model attend to different kinds of relationships simultaneously
- B. Make attention sequential
- C. Reduce parameters to zero
- D. Remove the need for positional encoding

**6. Self-attention without positional information is:**

- A. Permutation-equivariant — it ignores token order
- B. A recurrent network
- C. Unable to train
- D. Order-sensitive

**7. Positional encodings exist to:**

- A. Give the model information about each token's position
- B. Mask padding
- C. Normalize activations
- D. Replace the feed-forward network

**8. Residual (skip) connections in a Transformer primarily:**

- A. Perform tokenization
- B. Replace layer norm
- C. Give gradients a direct path so deep stacks train
- D. Add positional information

**9. The position-wise feed-forward network in a Transformer block:**

- A. Mixes information across tokens
- B. Computes attention weights
- C. Processes each token's vector independently, holding much of the model's parameters
- D. Adds positions

**10. A decoder Transformer block differs from an encoder block mainly by using:**

- A. No attention
- B. Batch normalization
- C. Only feed-forward layers
- D. Masked (causal) self-attention so a token cannot see future tokens

---

## Answer key

1. **D. A softmax-weighted sum of all tokens' value vectors** — Weights come from query–key similarity; the output blends every token's value.
2. **C. Three learned projections of each token's representation** — Q asks, K advertises, V carries the information retrieved.
3. **D. Keeps dot-product scores from growing large and saturating the softmax** — Without it, large-dimension dot products push softmax into low-gradient regions.
4. **B. One step, a constant-length path** — Any token attends to any other directly, removing the RNN's distance-dependent path length.
5. **A. Let the model attend to different kinds of relationships simultaneously** — Different heads specialize (syntax, coreference, adjacency) in separate subspaces.
6. **A. Permutation-equivariant — it ignores token order** — The equation is a set operation, so order must be injected via positional encodings.
7. **A. Give the model information about each token's position** — Attention is orderless; sinusoidal, learned, or rotary encodings add where each token sits.
8. **C. Give gradients a direct path so deep stacks train** — Adding the sub-layer output to its input keeps gradients flowing through many layers.
9. **C. Processes each token's vector independently, holding much of the model's parameters** — Attention mixes across tokens; the FFN then processes within each token, and stores a lot of knowledge.
10. **D. Masked (causal) self-attention so a token cannot see future tokens** — Causal masking is what lets a decoder do next-token prediction without cheating.
