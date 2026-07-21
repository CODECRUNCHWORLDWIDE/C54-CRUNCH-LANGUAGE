# Challenge 1 — Build and validate an LLM-as-judge

Automatic metrics are weak and human eval is slow; LLM-as-judge is the scalable middle path — but only if you validate it. Do both.

1. Take a generation task and a set of outputs (from two systems, or one system at different settings). Write a rubric (e.g. relevance and factuality, 1–5 each) and a judging prompt that scores an output against it.
2. Use a strong model as the judge to score all outputs. Also collect *your own* careful human ratings on the same sample.
3. **Validate the judge:** measure agreement/correlation between the LLM judge and your human ratings. Is it trustworthy?
4. Probe the judge's biases: does it favor longer answers? The first-presented one in a pairwise comparison? Show at least one bias with a controlled test.
5. Write a short note on when you would and would not trust this judge as an evaluation tool.

**Deliverable:** the judge scores, the human-agreement validation, at least one demonstrated judge bias, and your trust recommendation. The lesson — that an LLM judge is a validated instrument, never assumed ground truth — is essential as these evaluations become standard.
