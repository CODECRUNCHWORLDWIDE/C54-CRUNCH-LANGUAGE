# Mini-Project — An Evaluation-and-Audit Report with a Model Card

## Brief

Take any model you built earlier in the course and subject it to the honest, structured evaluation a responsible deployment demands. The deliverable is not a higher metric — it is a trustworthy, complete account of what the model does, where it fails, and for whom.

## Requirements

1. **Task-appropriate metrics** with justification for the choice, computed on truly held-out data, including a **per-group disaggregated breakdown** (the non-negotiable step).
2. **Generation evaluation** (if applicable): automatic metrics *with* a stated account of their limits, plus a human or validated-LLM-judge rubric.
3. **Audit:** quantified findings on at least two of bias / toxicity / hallucination, with documented failure examples and the scope of what you did and did not test.
4. **Model card:** complete — intended use and explicit non-use, training-data provenance and license, headline and disaggregated metrics, limitations, failure modes, ethical risks, and safe-use recommendations.
5. **Honesty:** no overclaiming; residual risks named.

## Stretch

- Add a validated LLM-as-judge evaluation (Challenge 1) or a red-team findings section (Challenge 2).
- Compare two models on the same audit and recommend which to ship given the trade-offs, cost and risk included.

## What you're proving

You can evaluate an NLP system the way a professional must — measuring what matters, disaggregating over the people it affects, probing for harm, and documenting all of it in a model card. This is the exact skill the capstone is graded on, and the one that separates someone who builds demos from someone who ships systems people can trust.
