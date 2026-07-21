# Challenge 1 — Match decoding to task, and defend it

Decoding strategy should follow the task, not habit. Build the evidence for a principled default.

1. Choose two tasks with opposite needs: one where a single correct-ish answer matters (e.g. short factual completion or a constrained format) and one open-ended (e.g. story continuation).
2. Run all your decoding strategies on both, and design a *quantitative* proxy for each dimension: for coherence, e.g. repetition rate (fraction of repeated n-grams); for diversity, e.g. distinct-n (unique n-grams / total).
3. Plot coherence vs diversity for each strategy on each task. Identify the Pareto frontier.
4. Recommend a default strategy and parameters for each task, defended with your numbers, and note the reproducibility argument for greedy during evaluation.

**Deliverable:** the metric plots and your defended recommendations. Turning a vague "top-p feels better" into a measured trade-off is the professional move — and repetition-rate / distinct-n are real metrics used in generation research.
