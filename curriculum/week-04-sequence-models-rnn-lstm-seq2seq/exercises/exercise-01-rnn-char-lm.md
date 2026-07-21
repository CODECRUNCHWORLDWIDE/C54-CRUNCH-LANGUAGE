# Exercise 1 — A character-level RNN language model

**Goal:** build and train your first recurrent model.

## Tasks

1. Take a small text corpus. Build a character vocabulary and encode the text as integer IDs.
2. Implement (or use `nn.RNN`) a character-level RNN that predicts the next character from the running hidden state. Train it with cross-entropy.
3. After training, **sample** from it: seed with a character, repeatedly predict-and-feed to generate text. Show a few samples — they should look vaguely like the corpus (right character statistics, wrong words at first, improving with training).
4. Plot the training loss and, informally, note how sample quality improves with epochs.

## Deliverable

A notebook with a training curve and generated text samples. Even gibberish that has the *texture* of the corpus (spacing, common letter pairs) proves the recurrence is learning sequential structure.
