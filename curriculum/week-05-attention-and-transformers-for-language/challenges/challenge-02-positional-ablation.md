# Challenge 2 — Prove positional encoding matters

Attention is orderless; positional encoding is what fixes it. Demonstrate this empirically rather than taking it on faith.

1. Take your Exercise 3 Transformer classifier and train two versions: one *with* positional encodings and one *without* (positions removed entirely).
2. Design or choose a task where order matters — e.g. detecting whether a sentence contains "not good" vs "good not" as a bigram, or any order-sensitive label. On such a task, the no-position model should be crippled.
3. Also test on a bag-of-words-solvable task (topic classification) where order barely matters — here the two should be close, showing that position helps *only when order carries signal*.
4. Compare a learned positional embedding against the sinusoidal one on the order-sensitive task.

**Deliverable:** a results table (with/without position × order-sensitive/order-insensitive task) and a paragraph explaining, from your numbers, exactly when and why positional information matters. This cements that a Transformer without position is a set model.
