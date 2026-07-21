# Week 5 — Homework

The Transformer is the spine of the whole second half. Over-learn it this week.

## Tasks

- Write out `softmax(QKᵀ/√d_k)V` from memory and annotate the shape of every intermediate tensor for a length-L, dimension-d sequence.
- Explain in a paragraph why self-attention is permutation-equivariant and what positional encoding does about it.
- Extend your block to support a causal mask and confirm (by printing the weight matrix) that no token attends to a later one.
- Read the *Attention Is All You Need* paper's Section 3 and list every component of a Transformer layer and its purpose.

## Definition of done

A committed repo implementing scaled dot-product attention, multi-head attention, and a full Transformer encoder block (with residuals, layer norm, feed-forward, and positional encoding) from scratch, numerically verified against PyTorch modules, trained on a real text task, with attention-weight visualizations and a positional-encoding ablation.

Submit by committing your work to your course repo under `week-05/`.
