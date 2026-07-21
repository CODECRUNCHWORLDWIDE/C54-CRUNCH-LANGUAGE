# Challenge 1 — Beat your baseline, and prove it was not luck

The capstone's minimum bar: beat your documented baseline on held-out data, and *prove* the improvement is real, not noise or leakage.

1. Improve your model (better architecture, fine-tuning, PEFT, prompt engineering, retrieval — whatever fits your task) until it beats the baseline on the held-out metric.
2. **Prove it is not luck:** run with several random seeds and report mean and spread, or bootstrap a confidence interval on the metric. A one-run improvement inside the noise band is not a result.
3. **Rule out leakage/contamination:** confirm your test set was not seen in training (and, for large pretrained models, reason about pretraining contamination). Document how you checked.
4. Report the honest, defensible improvement with its uncertainty, and name the conditions under which it holds.

**Deliverable:** the results table with the baseline, your model, and a measure of uncertainty, plus your leakage check. Beating a baseline is easy to fake and hard to do honestly — the honesty is the challenge, and it is exactly what a skeptical reviewer will probe.
