# Exercise 3 — Chain-of-thought on a reasoning task

**Goal:** measure whether step-by-step prompting actually helps.

## Tasks

1. Choose a reasoning task (grade-school math word problems, multi-hop questions, or simple logic). Hold out an evaluation set with known answers.
2. Evaluate two prompts on the same set: direct-answer and chain-of-thought ("show your steps, then give the final answer"). Parse out the final answer for scoring.
3. Report accuracy for each and the token/latency cost difference.
4. Find one example where the model's *reasoning looks correct but the answer is wrong* (or vice versa) and note what it says about CoT as an "explanation."

## Deliverable

A notebook with the direct-vs-CoT accuracy comparison, the cost difference, and the unfaithful-reasoning example. You should be able to state when CoT is worth its token cost.
