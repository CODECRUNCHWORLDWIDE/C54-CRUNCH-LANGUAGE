# Week 4 — Homework

Consolidate recurrence — then let it go, because next week attention makes most of it optional.

## Tasks

- Write the RNN recurrence and the LSTM cell update from memory, and annotate which term in the LSTM prevents vanishing gradients.
- Explain teacher forcing and exposure bias in a short paragraph a peer could learn from.
- Extend your seq2seq to report a proper sequence metric (exact-match or token accuracy) rather than eyeballing outputs.
- Read the Bahdanau et al. (2015) attention abstract and write two sentences connecting it to the bottleneck you measured.

## Definition of done

A committed repo that trains an RNN and an LSTM on the same task with a clear long-range comparison, builds a working seq2seq model with teacher forcing and autoregressive inference, quantifies degradation with input length, and includes a written explanation (with plots) of vanishing gradients, the information bottleneck, and how attention addresses them.

Submit by committing your work to your course repo under `week-04/`.
