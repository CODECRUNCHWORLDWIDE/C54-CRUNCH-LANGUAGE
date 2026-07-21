# Challenge 1 — Quantify prompt fragility

A result that holds for only one exact wording is not a result. Measure how fragile your prompt is.

1. Take your best task prompt and create 6–10 semantically-equivalent paraphrases: reword the instruction, reorder few-shot examples, change the label phrasing ("positive" vs "good"), tweak formatting.
2. Evaluate every variant on the same held-out set. Report the full distribution of accuracies — min, max, mean, and spread.
3. Identify which changes mattered most (example order? label wording?). 
4. Select the most *robust* prompt (good mean, low variance across rewordings), and argue why robustness should be a selection criterion alongside peak accuracy.

**Deliverable:** the accuracy distribution across variants and a written analysis of what drove the variance, plus your robustness-aware choice. Reporting the spread — not just your luckiest prompt — is the honest way to make prompt-based claims.
