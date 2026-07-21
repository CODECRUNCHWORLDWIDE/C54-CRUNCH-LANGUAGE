# Week 7 — Quiz

Ten questions. Answer key below.

**1. Causal (autoregressive) language modeling trains a model to:**

- A. Classify sentences
- B. Sort the vocabulary
- C. Predict the next token from all previous tokens
- D. Fill in masked middle tokens

**2. The only structural difference between a BERT encoder block and a GPT decoder block is:**

- A. Causal (triangular) attention masking so tokens cannot see the future
- B. The optimizer
- C. The number of layers
- D. The embedding size

**3. During training, a decoder can process all positions in parallel because:**

- A. It uses beam search
- B. It has no attention
- C. Teacher forcing feeds the whole target sequence and the mask keeps each position honest
- D. It generates one token at a time

**4. Greedy decoding tends to produce:**

- A. Maximally diverse text
- B. Random gibberish
- C. Repetitive, myopic text that can loop
- D. The globally most probable sequence

**5. Beam search is best suited to:**

- A. Open-ended creative writing
- B. Removing hallucination
- C. Maximizing diversity
- D. Tasks with a single right-ish answer like translation

**6. Raising the sampling temperature above 1 makes generation:**

- A. More deterministic
- B. Identical to greedy
- C. More diverse but more error-prone
- D. Impossible

**7. Top-p (nucleus) sampling keeps:**

- A. A fixed number of tokens regardless of confidence
- B. The entire vocabulary
- C. Only the single best token
- D. The smallest token set whose cumulative probability exceeds p

**8. Language models hallucinate fundamentally because they are trained to produce text that is:**

- A. Probable, not necessarily true
- B. Copied verbatim
- C. Always short
- D. Grammatically wrong

**9. Fluent generated falsehoods are especially dangerous because:**

- A. Fluency signals confidence to humans and comes with plausible specifics
- B. They are rare
- C. They are always obvious
- D. They crash the model

**10. The strongest practical mitigation for factual hallucination covered in this course is:**

- A. Longer generation
- B. Removing the tokenizer
- C. Grounding the model in retrieved source documents and citing them
- D. Higher temperature

---

## Answer key

1. **C. Predict the next token from all previous tokens** — Left-to-right next-token prediction is GPT's objective and the basis of generation.
2. **A. Causal (triangular) attention masking so tokens cannot see the future** — Encoders use full attention; decoders mask future positions to enable next-token prediction.
3. **C. Teacher forcing feeds the whole target sequence and the mask keeps each position honest** — The full sequence is known, so one masked forward pass yields a loss at every position at once.
4. **C. Repetitive, myopic text that can loop** — Taking the top token each step is myopic, repeats, and misses better overall sequences.
5. **D. Tasks with a single right-ish answer like translation** — It finds high-likelihood sequences, ideal for translation/summarization but bland for open text.
6. **C. More diverse but more error-prone** — Higher temperature flattens the distribution, adding tail probability and thus variety and mistakes.
7. **D. The smallest token set whose cumulative probability exceeds p** — The candidate set adapts to the model's confidence, usually the best open-ended default.
8. **A. Probable, not necessarily true** — Nothing in next-token likelihood rewards truth; plausibility is the objective, so fluent falsehoods arise.
9. **A. Fluency signals confidence to humans and comes with plausible specifics** — We trust articulate statements, and hallucinations include realistic fake details that are hard to spot.
10. **C. Grounding the model in retrieved source documents and citing them** — Retrieval-augmented generation (Week 10) gives the model real sources to draw from and cite.
