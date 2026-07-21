# Challenge 2 — Base model vs instruction-tuned model

Instruction tuning changes behavior dramatically. Demonstrate the difference and reason about it.

1. Find a base model and its instruction-tuned counterpart at similar size (many open model families ship both, e.g. a base and an "-instruct"/"-chat" variant).
2. Give both the *same* set of instructions (a question, a "summarize this", a "write X in the style of Y", a request the model should refuse). Record both outputs.
3. Categorize the differences: does the base model continue-instead-of-answer? Does the instruct model format better, refuse appropriately, hedge on uncertainty?
4. Find one case where the instruction-tuned model is *more* confidently wrong (alignment does not fix hallucination). Document it.

**Deliverable:** a side-by-side comparison across your instructions with analysis, including the hallucination-still-present example. Understanding *why* the two behave so differently — same knowledge, different fine-tuning — is the payoff of this week's third lecture.
