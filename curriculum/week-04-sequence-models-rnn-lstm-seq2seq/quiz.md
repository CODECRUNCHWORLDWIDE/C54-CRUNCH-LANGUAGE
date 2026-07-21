# Week 4 — Quiz

Ten questions. Answer key below.

**1. The hidden state of an RNN serves as:**

- A. The output label
- B. The vocabulary
- C. The learning rate
- D. A fixed-size running memory of the sequence so far

**2. RNNs reuse the same weights at every timestep, which:**

- A. Prevents training
- B. Lets one network handle sequences of any length
- C. Removes the need for gradients
- D. Makes them bidirectional

**3. Vanishing gradients in RNNs arise because backpropagation through time:**

- A. Repeatedly multiplies by the recurrent weight, shrinking gradients over many steps
- B. Adds gradients
- C. Uses the wrong loss
- D. Skips early tokens

**4. The LSTM cell state resists vanishing gradients because it is updated:**

- A. Mostly additively, forming a gradient highway
- B. By random noise
- C. Only at the last step
- D. By repeated matrix multiplication

**5. The LSTM forget gate controls:**

- A. The output vocabulary
- B. Which tokens to tokenize
- C. How much of the previous cell state to erase
- D. The learning rate

**6. A key efficiency limitation of recurrent models is that they are:**

- A. Inherently sequential and cannot be parallelized across the sequence
- B. Unable to use embeddings
- C. Only for images
- D. Too small

**7. In a seq2seq model, the encoder produces:**

- A. The learning rate
- B. A context vector summarizing the whole input
- C. One label per token
- D. The attention heatmap

**8. Teacher forcing during training causes exposure bias, meaning:**

- A. The model overfits the labels
- B. Gradients explode
- C. The vocabulary is too small
- D. At inference the model must consume its own (possibly wrong) outputs it never trained on

**9. The information bottleneck of basic seq2seq is that:**

- A. The decoder is too deep
- B. The entire input must be squeezed into a single fixed-size vector
- C. Attention is too expensive
- D. Embeddings are too short

**10. Attention was originally introduced to:**

- A. Speed up tokenization
- B. Replace embeddings
- C. Remove the need for training
- D. Let the decoder look back over all encoder states instead of one fixed vector

---

## Answer key

1. **D. A fixed-size running memory of the sequence so far** — At each step the RNN updates a hidden state summarizing everything it has read.
2. **B. Lets one network handle sequences of any length** — Weight sharing across time is what makes recurrence handle variable-length input.
3. **A. Repeatedly multiplies by the recurrent weight, shrinking gradients over many steps** — Factors below 1 multiplied over many timesteps drive the gradient toward zero, erasing long-range signal.
4. **A. Mostly additively, forming a gradient highway** — c_t = f_t ⊙ c_{t-1} + i_t ⊙ c~_t is additive, so information and gradient can flow far unchanged.
5. **C. How much of the previous cell state to erase** — A sigmoid near 0 forgets old information, near 1 keeps it.
6. **A. Inherently sequential and cannot be parallelized across the sequence** — Step t needs step t-1, so training cannot parallelize over positions — a problem Transformers solve.
7. **B. A context vector summarizing the whole input** — The decoder then generates the output sequence starting from this context vector.
8. **D. At inference the model must consume its own (possibly wrong) outputs it never trained on** — Training on gold previous tokens leaves the model unpracticed at recovering from its own mistakes.
9. **B. The entire input must be squeezed into a single fixed-size vector** — One vector cannot hold a long input, so quality collapses as input length grows.
10. **D. Let the decoder look back over all encoder states instead of one fixed vector** — Bahdanau attention fixed the seq2seq bottleneck and later grew into the Transformer.
