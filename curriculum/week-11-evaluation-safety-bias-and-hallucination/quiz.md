# Week 11 — Quiz

Ten questions. Answer key below.

**1. Accuracy is a misleading metric primarily when:**

- A. Classes are imbalanced, so predicting the majority scores high while failing minorities
- B. The dataset is balanced
- C. You use F1
- D. The model is small

**2. Macro-F1 differs from micro-F1 in that macro:**

- A. Ignores rare classes
- B. Is always higher
- C. Only counts the majority class
- D. Averages F1 per class equally, so rare classes count as much as common ones

**3. BLEU and ROUGE are weak generation metrics because they measure:**

- A. Factual accuracy directly
- B. Human preference
- C. Surface n-gram overlap with references, not meaning or truth
- D. Model size

**4. A summary can achieve high ROUGE while:**

- A. Being a perfect summary
- B. Using no reference words
- C. Being empty
- D. Hallucinating a fact, because ROUGE does not check factuality

**5. LLM-as-judge evaluation should be:**

- A. Never used
- B. Validated against human labels and checked for its own biases before being trusted
- C. Trusted as ground truth automatically
- D. Used only for classification

**6. The single most valuable and most neglected bias-audit step is:**

- A. Disaggregating metrics per group and reporting the gaps
- B. Adding more layers
- C. Making the model bigger
- D. Lowering temperature

**7. Toxicity classifiers used in audits:**

- A. Measure accuracy
- B. Require no prompts
- C. Have their own biases (e.g. over-flagging some dialects) and are a signal, not gospel
- D. Are perfectly unbiased

**8. A responsible claim about a model's fairness is:**

- A. 'We measured these axes with these tests and found this disparity and residual risk'
- B. 'It has no failure modes'
- C. 'The model is unbiased'
- D. 'It is safe'

**9. Systematically measuring hallucination involves:**

- A. Computing perplexity only
- B. Trusting fluency
- C. Grading factual QA against ground truth, checking faithfulness and citations, and probing calibration
- D. Reading one output and judging

**10. A model card's purpose is to:**

- A. Advertise state-of-the-art results
- B. Replace evaluation
- C. Honestly document intended use and non-use, data, disaggregated metrics, limitations, and failure modes
- D. Hide weaknesses

---

## Answer key

1. **A. Classes are imbalanced, so predicting the majority scores high while failing minorities** — On skewed data a trivial majority predictor scores high; check per-class metrics and macro-F1.
2. **D. Averages F1 per class equally, so rare classes count as much as common ones** — Macro weights each class equally, revealing failures on minority classes that micro-F1 can hide.
3. **C. Surface n-gram overlap with references, not meaning or truth** — A correct paraphrase can score low and a fluent hallucination high; they miss meaning and factuality.
4. **D. Hallucinating a fact, because ROUGE does not check factuality** — Overlap metrics reward shared n-grams regardless of whether the content is true.
5. **B. Validated against human labels and checked for its own biases before being trusted** — Judge models have biases (length, self-style, order) and must be validated on a human-labeled sample.
6. **A. Disaggregating metrics per group and reporting the gaps** — Computing existing metrics separately per group reveals harm that aggregate averages hide.
7. **C. Have their own biases (e.g. over-flagging some dialects) and are a signal, not gospel** — They are useful but flawed; interpret their scores cautiously and validate against your context.
8. **A. 'We measured these axes with these tests and found this disparity and residual risk'** — You claim what you measured and the residual risk; 'unbiased'/'safe' overclaims and invites misplaced trust.
9. **C. Grading factual QA against ground truth, checking faithfulness and citations, and probing calibration** — Convert 'seems reliable' into rates and documented failures across QA, faithfulness, citations, and calibration.
10. **C. Honestly document intended use and non-use, data, disaggregated metrics, limitations, and failure modes** — It is the accountability artifact that makes a model responsibly deployable, warts included.
