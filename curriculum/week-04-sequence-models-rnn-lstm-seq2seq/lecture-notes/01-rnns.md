# Lecture 1 — Recurrent networks: a model with memory

Every model so far treated a document as an unordered set (bag-of-words) or a set of independent word vectors. Language is a *sequence*: order matters and context accumulates. The **recurrent neural network** (RNN) is the first model in this course that reads tokens in order and remembers what it has seen.

## The recurrence

An RNN processes a sequence one token at a time, maintaining a **hidden state** `h` that is its running summary of everything so far. At each step it combines the current input with the previous hidden state:

```
h_t = tanh(W_x x_t + W_h h_{t-1} + b)
y_t = W_y h_t + b_y          # optional per-step output
```

The *same* weights `W_x`, `W_h`, `W_y` are reused at every timestep — this **weight sharing** is what lets one small network handle sequences of any length, and it is the recurrent analogue of a convolution sharing filters across space. The hidden state is a bottleneck memory: everything the model knows about the past must fit in that fixed-size vector.

## Unrolling and backpropagation through time

To train an RNN, "unroll" it across the sequence into a deep feedforward network — one layer per timestep, all sharing weights — and run ordinary backprop. This is **backpropagation through time** (BPTT). A 50-token sequence becomes an effectively 50-layer-deep computation, which is the source of both the RNN's power and its central problem.

```mermaid
flowchart LR
  H0["h0 initial state"] --> H1["h1"]
  X1["x1"] --> H1
  H1 --> H2["h2"]
  X2["x2"] --> H2
  H2 --> H3["h3"]
  X3["x3"] --> H3
```
*Unrolled across time, the same shared weights carry the hidden state forward one token at a time.*

## What RNNs are good at

- **Language modeling:** predict the next character or word given all previous ones — the training task that later becomes GPT's whole objective.
- **Sequence classification:** run the RNN over a sentence and use the final hidden state as a summary vector for sentiment or topic.
- **Sequence labeling:** emit a label per token (part-of-speech tags, named entities).

```python
import torch.nn as nn
rnn = nn.RNN(input_size=emb_dim, hidden_size=256, batch_first=True)
out, h_n = rnn(embedded_batch)   # out: per-step states; h_n: final state
```

## The catch, stated now

Because the same weight `W_h` multiplies the hidden state at *every* step, gradients flowing back through many steps get multiplied by that matrix over and over. If its relevant factors are below 1, the gradient **vanishes** to nothing over long distances; above 1, it **explodes**. This is the same vanishing/exploding-gradient arithmetic from deep networks, but recurrence makes it acute — a 100-token sequence is a 100-deep chain. The practical consequence: a vanilla RNN cannot connect information across long spans. "The keys ... are" fails. Lecture 2's LSTM is the fix.

**Takeaway:** an RNN reads a sequence in order, carrying a fixed-size hidden state as memory, with shared weights across timesteps trained by backpropagation through time. It is the first order-aware model in the course — but repeated multiplication by the same recurrent weight makes gradients vanish or explode over long sequences, capping its memory.
