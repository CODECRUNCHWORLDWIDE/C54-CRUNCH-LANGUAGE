# Mini-Project — A Transformer Encoder, Built From the Equation Up

## Brief

Build the Transformer encoder yourself, from `softmax(QKᵀ/√d_k)V` up to a trainable stack of blocks. This is the single most important implementation in the course: every model in Weeks 6–12 is a variation on what you build here, so building it by hand means none of them is ever a black box.

## Requirements

1. **Scaled dot-product attention** from scratch, with masking support, verified against `F.scaled_dot_product_attention`.
2. **Multi-head attention** from scratch, verified against `nn.MultiheadAttention`.
3. **Full encoder block:** attention + feed-forward + residuals + layer norm (pre-norm), plus positional encoding.
4. **Trainable model:** stack the blocks with an embedding layer and a task head; train on real text and beat the majority baseline.
5. **Interpretation:** attention-weight heatmaps for a few sentences, with honest commentary on what is and is not readable.
6. **Ablation:** with vs without positional encoding on an order-sensitive task.

## Stretch

- Add a causal (masked) attention mode and note that this single change turns your encoder toward a decoder — a preview of Week 7.
- Benchmark your from-scratch block's speed against `nn.TransformerEncoderLayer` and explain the gap (fused kernels, not different math).

## What you're proving

You understand the Transformer at the level of having implemented every part of it. When you fine-tune BERT next week and generate with GPT the week after, you will know exactly what is inside — because you wrote it. That is the difference between using large language models and understanding them.
