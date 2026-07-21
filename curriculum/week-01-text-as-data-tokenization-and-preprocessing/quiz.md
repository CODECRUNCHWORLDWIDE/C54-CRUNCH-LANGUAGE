# Week 1 — Quiz

Ten questions. Answers and reasoning at the bottom — try each before you scroll.

**1. The core reason text needs special handling that images do not is that text is:**

- A. Discrete symbols with no built-in numeric distance
- B. Never labeled
- C. Always shorter than images
- D. Stored in UTF-8

**2. Subword tokenization (BPE/WordPiece) is preferred over word-level tokenization mainly because it:**

- A. Requires no training
- B. Preserves capitalization
- C. Runs faster on GPUs
- D. Eliminates the out-of-vocabulary problem with a fixed vocabulary

**3. Byte-Pair Encoding builds its vocabulary by:**

- A. Splitting on every space
- B. Removing stop words
- C. Repeatedly merging the most frequent adjacent symbol pair
- D. Sorting words alphabetically

**4. An attention mask is needed because:**

- A. Padding tokens must not be attended to as if they were real
- B. It removes punctuation
- C. It lowercases text
- D. Masks encrypt the input

**5. Lowercasing text is:**

- A. Always correct
- B. Required by PyTorch
- C. A judgment call that can destroy signal like proper nouns and acronyms
- D. Only for images

**6. Truncation in a tokenization pipeline exists to:**

- A. Enforce a maximum sequence length the model can process
- B. Merge subwords
- C. Speed up disk I/O
- D. Remove stop words

**7. A vocabulary in NLP is fundamentally:**

- A. A saved two-way map between tokens and integer IDs
- B. A dataset of sentences
- C. A neural network layer
- D. A list of grammar rules

**8. Which is a real risk of a silent tokenization bug?**

- A. The model trains on plausible-looking but corrupted tensors and quietly fails to learn
- B. It changes the license
- C. The code crashes immediately
- D. It doubles GPU memory

**9. Unicode normalization (e.g. NFC) matters because:**

- A. It translates languages
- B. It adds special tokens
- C. The same visible character can have multiple code-point encodings that should compare equal
- D. It compresses files

**10. Reserving [PAD] as ID 0 is a common convention because:**

- A. Padding then contributes a harmless, easily masked value
- B. It speeds up BPE
- C. Zero is the largest ID
- D. It is required by Unicode

---

## Answer key

1. **A. Discrete symbols with no built-in numeric distance** — Pixels are already numbers with a natural distance; symbols are not, so NLP must manufacture a useful numeric representation.
2. **D. Eliminates the out-of-vocabulary problem with a fixed vocabulary** — Any string can be built from subwords down to characters, so there is no [UNK] cliff, and the vocabulary stays modest.
3. **C. Repeatedly merging the most frequent adjacent symbol pair** — BPE is greedy frequency-based merging of adjacent pairs until it reaches the target vocabulary size.
4. **A. Padding tokens must not be attended to as if they were real** — Padding makes ragged sequences rectangular; the mask tells the model which positions are real vs. filler.
5. **C. A judgment call that can destroy signal like proper nouns and acronyms** — Case can be noise (sentiment) or signal (US vs us, Apple vs apple); you decide per task.
6. **A. Enforce a maximum sequence length the model can process** — Every model has a maximum context length; longer sequences must be cut, and you choose what to drop.
7. **A. A saved two-way map between tokens and integer IDs** — You need token->id to encode and id->token to decode; the map must be saved alongside the model.
8. **A. The model trains on plausible-looking but corrupted tensors and quietly fails to learn** — Tokenization bugs often produce valid-looking tensors, so they hide; round-trip decoding is how you catch them.
9. **C. The same visible character can have multiple code-point encodings that should compare equal** — For example an accented letter may be one code point or a base letter plus a combining mark; NFC collapses them.
10. **A. Padding then contributes a harmless, easily masked value** — A conventional zero pad is easy to mask and hard to confuse with a meaningful token.
