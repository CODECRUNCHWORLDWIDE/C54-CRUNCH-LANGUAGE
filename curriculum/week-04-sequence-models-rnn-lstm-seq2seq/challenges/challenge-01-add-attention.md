# Challenge 1 — Bolt attention onto your seq2seq and measure the lift

You will build the full Transformer's attention next week; here, preview it by adding classic Bahdanau attention to your Exercise 3 seq2seq and proving it helps.

1. Modify the decoder so that at each output step it computes a weighted sum over *all* encoder hidden states (attention weights from a small scoring function), instead of using only the final context vector.
2. Retrain on the same task and compare accuracy-vs-length against the no-attention baseline. Attention should help most on the longest sequences — exactly where the bottleneck bit.
3. Visualize the attention weights as a heatmap (output position vs input position) for one example. For a task like reversing a string, the diagonal should run the "wrong" way — a satisfying, interpretable check.

**Deliverable:** the comparison plot and at least one attention heatmap with interpretation. Feeling attention fix your own bottleneck makes next week's Transformer land as an obvious next step, not a magic trick.
