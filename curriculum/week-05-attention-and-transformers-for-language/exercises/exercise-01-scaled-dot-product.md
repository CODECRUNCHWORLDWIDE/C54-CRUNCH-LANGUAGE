# Exercise 1 — Implement scaled dot-product attention

**Goal:** implement the core equation and verify it.

## Tasks

1. Implement `attention(Q, K, V, mask=None)` computing `softmax(Q Kᵀ / √d_k) V` with plain PyTorch tensor ops. Support an optional additive mask (set masked positions to −inf before softmax).
2. Test on tiny hand-made inputs where you can predict the result: e.g. keys that make one value dominate, and confirm the output equals that value.
3. Verify your attention-weight rows sum to 1.
4. Compare your output to `torch.nn.functional.scaled_dot_product_attention` on the same random inputs; confirm they match to numerical precision.

## Deliverable

A notebook with your implementation, the hand-checkable test, and the numerical match against PyTorch. This function is the atom of everything that follows — get it exactly right.
