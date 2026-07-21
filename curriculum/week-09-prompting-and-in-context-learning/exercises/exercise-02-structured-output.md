# Exercise 2 — Reliable structured output

**Goal:** get machine-parseable output you can trust in a pipeline.

## Tasks

1. Design a prompt that returns strict JSON with specified keys (e.g. `{"label": ..., "confidence": ...}`) for your task.
2. Run it over your held-out set and measure the **parse-success rate** (fraction of outputs that are valid JSON with the right keys and an in-vocabulary label).
3. Improve reliability: add a format example, constrain the label space, and add a repair/retry step for parse failures. Re-measure the parse-success rate.
4. Report accuracy computed only over successfully parsed outputs, and discuss how you would handle failures in production.

## Deliverable

A notebook reporting parse-success rate before and after your reliability improvements, plus final accuracy. In production, parseability is often more important than a couple accuracy points — this exercise makes that concrete.
