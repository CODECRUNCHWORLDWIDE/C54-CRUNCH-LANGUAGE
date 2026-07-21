# Exercise 2 — RNN vs LSTM on a long-range task

**Goal:** feel the vanishing-gradient problem and the LSTM's fix, empirically.

## Tasks

1. Construct a task with a controllable long-range dependency — e.g. classify sequences by whether the first token matches the last token, with adjustable sequence length; or a "remember the first symbol" copy task.
2. Train a vanilla RNN and an LSTM on it at short sequence length (say 5–10). Both should do well.
3. Increase the sequence length (30, 60, 100) and retrain both. Show the vanilla RNN's accuracy collapsing while the LSTM holds up much longer.
4. Add gradient clipping and note its effect on stability.

## Deliverable

A notebook with an accuracy-vs-sequence-length plot for RNN and LSTM. This single plot is the whole argument for gating — make it clean and explain it.
