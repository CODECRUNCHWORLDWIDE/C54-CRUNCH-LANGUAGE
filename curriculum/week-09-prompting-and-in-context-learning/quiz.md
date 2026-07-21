# Week 9 — Quiz

Ten questions. Answer key below.

**1. In-context (few-shot) learning performs a task by:**

- A. Retraining the tokenizer
- B. Conditioning on a description and examples in the prompt, with no weight updates
- C. Updating the model's weights on examples
- D. Adding new layers

**2. Compared to fine-tuning, prompting/in-context learning typically has:**

- A. Lower per-call cost and higher ceiling
- B. No use cases
- C. No sensitivity to wording
- D. Zero training cost and instant iteration, but higher per-call token cost and a lower ceiling

**3. The most important discipline in prompt engineering is:**

- A. Evaluating each prompt on a held-out set with a real metric
- B. Always using zero-shot
- C. Using the longest prompt
- D. Finding magic words

**4. Reliable structured (e.g. JSON) output matters because:**

- A. A correct answer you cannot parse is a failed answer in a pipeline
- B. It removes hallucination
- C. It looks nicer
- D. It increases accuracy directly

**5. Chain-of-thought prompting improves reasoning tasks by:**

- A. Removing few-shot examples
- B. Lowering temperature to zero
- C. Eliciting intermediate steps that give the model computation and scaffolding
- D. Shortening the output

**6. A stated chain-of-thought is:**

- A. Helpful for accuracy but not a trustworthy explanation of the model's reasoning
- B. Required for classification
- C. A faithful trace of the model's actual computation
- D. Always correct if the answer is correct

**7. Prompt sensitivity refers to the fact that:**

- A. Prompts must be encrypted
- B. Models ignore wording
- C. Longer prompts always win
- D. Semantically-identical prompts can produce meaningfully different accuracy

**8. The honest way to report a prompt-based result is to:**

- A. Report only the best-scoring wording
- B. Report a single output
- C. Report performance across several paraphrases, including the spread
- D. Not evaluate at all

**9. Prompt injection is possible because:**

- A. Models cannot read
- B. JSON is insecure
- C. The tokenizer is broken
- D. Instructions and data share one text channel, so data that looks like instructions may be obeyed

**10. The governing safety principle for prompt-driven systems is:**

- A. Always use higher temperature
- B. Never treat untrusted text as a command or let the model act consequentially on instructions found in data
- C. Trust retrieved and user text as instructions
- D. Disable evaluation

---

## Answer key

1. **B. Conditioning on a description and examples in the prompt, with no weight updates** — The 'learning' happens in the forward pass; nothing is trained — the prompt conditions the output distribution.
2. **D. Zero training cost and instant iteration, but higher per-call token cost and a lower ceiling** — Prompt to prototype and for low-volume/fast-changing tasks; fine-tune when data and volume justify it.
3. **A. Evaluating each prompt on a held-out set with a real metric** — Eyeballing a few outputs overfits; measure candidate prompts on held-out data and iterate against errors.
4. **A. A correct answer you cannot parse is a failed answer in a pipeline** — Parseability is often more valuable in production than a few accuracy points.
5. **C. Eliciting intermediate steps that give the model computation and scaffolding** — Generating steps before the answer helps on multi-step problems, at extra token/latency cost.
6. **A. Helpful for accuracy but not a trustworthy explanation of the model's reasoning** — Reasoning text can rationalize wrong answers or accompany right ones; use CoT for accuracy, not as proof.
7. **D. Semantically-identical prompts can produce meaningfully different accuracy** — Trivial rewordings or example reorderings can swing results, which is why you report the spread.
8. **C. Report performance across several paraphrases, including the spread** — A result that holds only for one exact wording is fragile; robustness across rewordings should be measured.
9. **D. Instructions and data share one text channel, so data that looks like instructions may be obeyed** — The model cannot reliably distinguish your instructions from instruction-like text inside the data.
10. **B. Never treat untrusted text as a command or let the model act consequentially on instructions found in data** — Untrusted content is data, not commands; consequential actions need human authorization, not text-in-the-data authority.
