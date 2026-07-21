# Exercise 3 — Disaggregate and probe for bias

**Goal:** run the single most valuable audit step — disaggregated evaluation.

## Tasks

1. Take a classification model and a test set with (or augmentable with) a group attribute (e.g. dialect markers, gendered terms, region — construct with templates if needed).
2. **Disaggregate:** compute your metric separately per group and report the gaps. Is performance equal across groups?
3. For a generative model, build minimal-pair template probes ("The [he/she] is a good [role]...") and compare completion sentiment or content across the swapped group term.
4. Optionally score outputs with a toxicity classifier over a benign and an adversarial prompt set and report the rates (noting the classifier's own limitations).

## Deliverable

A notebook with per-group metric gaps and/or template-probe disparities, quantified. State clearly what you tested, what you found, and what you did *not* test. This is the core evidence a model card's limitations section is built from.
