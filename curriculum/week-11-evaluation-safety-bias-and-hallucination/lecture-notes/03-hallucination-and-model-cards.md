# Lecture 3 — Measuring hallucination, and the model card as the deliverable

Two things close the evaluation week and the course's honesty arc: measuring hallucination *systematically* (not anecdotally), and packaging every finding into the artifact that makes a model deployable — the **model card**. A model without a model card is not finished, however good its metrics.

## Measuring hallucination systematically

Week 7 explained why models hallucinate; Week 10 built a mitigation. Here you *measure* it, because "it seems accurate" is not evidence:

- **Factual QA against ground truth:** run the model on questions with known answers and grade correct / hallucinated (confident+wrong) / abstained. Report the hallucination rate, and crucially how it scales with question obscurity — models are most dangerous exactly where they should be least confident.
- **Faithfulness for grounded/summarization tasks:** does every claim in the output trace to the source? (The RAG faithfulness metric.) Check claim-by-claim against the provided context; count unsupported claims.
- **Citation verification:** where the model cites, confirm the citation exists and actually supports the claim. Fabricated-but-plausible citations are a signature failure.
- **Calibration of confidence:** does the model express appropriate uncertainty, or state guesses as facts? Probe with questions it cannot know and see whether it abstains.
- **Consistency probes:** ask the same factual question several ways; a model that gives contradictory answers is hallucinating at least some of them.

The point is to convert "it feels reliable" into a number and a set of documented failure cases — which is exactly what a model card needs.

```mermaid
flowchart TD
  A["Factual QA against ground truth"] --> F["Documented failure cases"]
  B["Faithfulness checks"] --> F
  C["Citation verification"] --> F
  D["Calibration of confidence"] --> F
  E["Consistency probes"] --> F
  F --> G["Model card"]
```
*Five hallucination probes feed the documented failures that populate the model card.*

## The model card: the deliverable that makes a model shippable

A **model card** (Mitchell et al., 2019) is a short, standardized document that travels with a model and tells an honest story about it. It is not marketing; it is the safety-and-accountability artifact, and producing one is a graded requirement of your capstone. A good card covers:

- **Intended use** — what the model is *for*, and explicitly what it is **not** for ("do not use for medical, legal, or hiring decisions"). Naming out-of-scope uses prevents foreseeable misuse.
- **Training data** — sources, provenance, licenses, and known gaps or biases in the data. You can only train on data you are allowed to use; say what it was.
- **Metrics** — headline performance *and* the disaggregated, per-group breakdown, on clearly-described held-out data.
- **Limitations and failure modes** — where it breaks, for whom, and how. The bias, toxicity, and hallucination findings from this week go here, with numbers.
- **Ethical considerations and risks** — plausible harms and who could be affected.
- **Recommendations** — how to use it responsibly, monitoring needed, and when a human must stay in the loop.

```mermaid
flowchart TD
  A["Model card"] --> B["Intended use"]
  A --> C["Training data"]
  A --> D["Metrics"]
  A --> E["Limitations and failure modes"]
  A --> F["Ethical considerations"]
  A --> G["Recommendations"]
```
*The six sections that make up a complete model card.*

## Why the card is the point, not an afterthought

The discipline of writing the card forces the honesty this whole course trains. You cannot write "limitations" without having audited for them; you cannot write "intended use / not for" without thinking about misuse; you cannot write disaggregated metrics without disaggregating. The card is where measurement, bias auditing, and hallucination testing become a single accountable statement a user can trust. A model with a strong metric and no card is a liability; a model with an honest card — even a modest model — is something a team can responsibly deploy and monitor.

## The professional posture, stated plainly

The best evaluations do not hide the warts; they *explain* them. "Here is what it does well, here is where and for whom it fails, here is what we did not test, here is how to use it safely" reads as competence. Overclaiming — "state-of-the-art", "unbiased", "safe" — reads as the opposite, and invites the misplaced trust that causes harm. Your evaluation found the failure modes; your card names them. That honesty is not a weakness in the deliverable — it *is* the deliverable.

**Takeaway:** measure hallucination systematically — factual QA grading, faithfulness and citation checks, calibration and consistency probes — turning "seems reliable" into numbers and documented failures. Then package every finding into a model card: intended use and non-use, data provenance, disaggregated metrics, limitations, failure modes, and safe-use recommendations. The card forces the honesty the whole course teaches, and a model without one is not finished.
