# Week 12 — Quiz

Ten questions to close the course. Answer key below.

**1. The most common capstone failure is:**

- A. Writing a model card
- B. A model that is too accurate
- C. A project scoped too big to finish or too vague to evaluate
- D. Using a baseline

**2. Before writing any code, a well-scoped capstone must define:**

- A. The metric and the baseline it must beat
- B. The color scheme
- C. The number of layers
- D. The GPU vendor

**3. A 'walking skeleton' means:**

- A. A notebook of experiments
- B. A fully optimized model
- C. The thinnest complete pipeline working end to end, including serving, from day one
- D. Only the training script

**4. The capstone deliverable is best described as:**

- A. A single high accuracy number
- B. A notebook you ran once
- C. A slide deck only
- D. A reproducible repository and an honest story someone can clone, run, and trust

**5. A served inference API for a generative endpoint should:**

- A. Trust all input as instructions
- B. Validate/bound input, return structured output, fail gracefully, and treat input as untrusted
- C. Retrain per request
- D. Never abstain

**6. To prove a baseline improvement is not luck, you should:**

- A. Use a larger font
- B. Remove the baseline
- C. Run once and report the number
- D. Report mean and spread across seeds or a confidence interval, and check for leakage

**7. Reproducibility in the capstone requires:**

- A. Only a trained model file
- B. README with commands, pinned dependencies, fixed seeds, scripts, and saved artifacts
- C. A GPU
- D. A live website

**8. The honest way to present limitations is to:**

- A. Name where and for whom the system fails, from your evaluation and audit
- B. Hide them
- C. Only show the demo
- D. Claim there are none

**9. A model card in the capstone must include:**

- A. Intended use and non-use, data provenance, disaggregated metrics, limitations, and safe-use recommendations
- B. Marketing copy
- C. The source code only
- D. Only the headline metric

**10. The habit this course most wants you to keep is:**

- A. Skip baselines
- B. Always use the largest model
- C. Implement to understand, measure on held-out data, audit for harm, and never mistake fluency for truth
- D. Trust fluent answers

---

## Answer key

1. **C. A project scoped too big to finish or too vague to evaluate** — Scope deliberately: define a finishable MVP with a clear metric and baseline before building.
2. **A. The metric and the baseline it must beat** — No metric and baseline means no way to know or defend whether the system works.
3. **C. The thinnest complete pipeline working end to end, including serving, from day one** — Ship the whole path early with a weak model, then improve inside a pipeline that already works.
4. **D. A reproducible repository and an honest story someone can clone, run, and trust** — Reproducibility, serving, and honest documentation are what make it usable, not just a metric.
5. **B. Validate/bound input, return structured output, fail gracefully, and treat input as untrusted** — Input validation, graceful failure, and untrusted-input handling (injection) are baseline requirements.
6. **D. Report mean and spread across seeds or a confidence interval, and check for leakage** — A single-run gain inside the noise band is not a result; quantify uncertainty and rule out contamination.
7. **B. README with commands, pinned dependencies, fixed seeds, scripts, and saved artifacts** — A stranger must be able to clone and reproduce every step from the README.
8. **A. Name where and for whom the system fails, from your evaluation and audit** — Explaining the warts reads as competence; overclaiming invites misplaced trust and reads as the opposite.
9. **A. Intended use and non-use, data provenance, disaggregated metrics, limitations, and safe-use recommendations** — The card is the accountability artifact that makes the model responsibly deployable.
10. **C. Implement to understand, measure on held-out data, audit for harm, and never mistake fluency for truth** — Those honesty-and-rigor habits outlast any specific model or architecture.
