# Week 8 — Quiz

Ten questions. Answer key below.

**1. Fine-tuning a pretrained model for a new task shape mainly changes the:**

- A. Task head and loss, keeping the shared Transformer body
- B. Number of layers
- C. Positional encodings
- D. Tokenizer and vocabulary

**2. The classic silent bug in token-classification fine-tuning is:**

- A. Forgetting the [CLS] token
- B. Wrong learning rate
- C. Misaligning word-level labels to subword tokens
- D. Using too few layers

**3. The text-to-text (T5) framing casts every task as:**

- A. Text in, text out
- B. A retrieval problem
- C. An embedding lookup
- D. A classification with a fixed head

**4. LoRA works because the weight change during fine-tuning is empirically:**

- A. Random
- B. Full-rank and dense
- C. Low-rank, approximable by two small matrices
- D. Always zero

**5. A major advantage of PEFT/LoRA over full fine-tuning is:**

- A. Higher accuracy always
- B. No need for data
- C. Faster tokenization
- D. Tiny per-task adapters that are cheap to store and hot-swap over a frozen base

**6. LoRA resists catastrophic forgetting because:**

- A. It uses a huge learning rate
- B. The base weights are frozen, preserving general ability by construction
- C. It retrains from scratch
- D. It removes attention

**7. A base (non-instruction-tuned) language model, asked a question, tends to:**

- A. Always refuse
- B. Return an error
- C. Cite sources
- D. Produce a plausible internet-style continuation, not necessarily a helpful answer

**8. Supervised instruction tuning teaches a model to:**

- A. Tokenize better
- B. Produce helpful, direct responses given an instruction, from (instruction, response) pairs
- C. Run faster
- D. Ignore prompts

**9. RLHF and DPO further tune a model using:**

- A. A larger vocabulary
- B. Random rewards
- C. More unlabeled text
- D. Human preference data (which of two responses is better)

**10. Alignment (instruction tuning + preference learning):**

- A. Shifts behavior toward helpfulness but does not eliminate hallucination
- B. Removes the need for evaluation
- C. Only changes the tokenizer
- D. Makes models factually infallible

---

## Answer key

1. **A. Task head and loss, keeping the shared Transformer body** — Sequence/token/span/seq2seq tasks swap the head and loss on the same pretrained body.
2. **C. Misaligning word-level labels to subword tokens** — Subword splitting means one word label must map to several tokens; misalignment trains on garbage while code runs.
3. **A. Text in, text out** — Unifying tasks as generating target text foreshadows prompting a single decoder for everything.
4. **C. Low-rank, approximable by two small matrices** — A low-rank correction B·A captures most of the adaptation with ~1% of the parameters.
5. **D. Tiny per-task adapters that are cheap to store and hot-swap over a frozen base** — One frozen base plus many few-megabyte adapters is cheap to train, store, and serve.
6. **B. The base weights are frozen, preserving general ability by construction** — You add a task skill via the adapter without overwriting the pretrained foundation.
7. **D. Produce a plausible internet-style continuation, not necessarily a helpful answer** — It completes the text distribution it learned, which often is not a direct, helpful response.
8. **B. Produce helpful, direct responses given an instruction, from (instruction, response) pairs** — Fine-tuning on curated instruction–response pairs installs instruction-following behavior.
9. **D. Human preference data (which of two responses is better)** — Preference learning pushes the model toward more-preferred, more-helpful, safer outputs.
10. **A. Shifts behavior toward helpfulness but does not eliminate hallucination** — Aligned models are more helpful and hedge more, but still hallucinate and can be jailbroken.
