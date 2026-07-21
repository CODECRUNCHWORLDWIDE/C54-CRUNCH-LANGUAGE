# Exercise 3 — A tiny sequence-to-sequence model

**Goal:** build the encoder–decoder pattern and see the bottleneck.

## Tasks

1. Pick a toy seq2seq task with short sequences: reversing a string, sorting digits, or number-to-words. Build encoder and decoder LSTMs.
2. Train with teacher forcing. At inference, generate autoregressively (feed the model's own output back).
3. Evaluate accuracy as a function of input length. Show quality degrading as sequences get longer — the fixed-vector bottleneck in action.
4. Note at least one example of exposure bias: an early wrong token cascading into a wrong tail.

## Deliverable

A notebook with the seq2seq model, an accuracy-vs-length curve, and one annotated exposure-bias failure. You should be able to explain, pointing at your own plot, why attention was invented.
