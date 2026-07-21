# Capstone — Build, Evaluate & Ship One NLP Application

## Brief

Run the entire course, on your own problem, to a shipped and trustworthy conclusion. This is the proof — to an employer and to yourself — that you can take an NLP task from raw text to a deployed, honestly-evaluated system that another person can clone, run, and rely on.

## Requirements

1. **Scoped problem:** a clear task on data you are legally and practically able to use, with the metric and baseline defined before building.
2. **Working system:** one of the shapes you built this course (classifier, generator, or RAG), beating a documented baseline on held-out data, with an uncertainty estimate and a leakage/contamination check.
3. **Honest evaluation:** task-appropriate, disaggregated metrics vs the baseline, plus a Week-11 audit (bias / toxicity / hallucination) with documented failure modes and an error analysis.
4. **Shipped:** a small inference API (or documented `serve.py`) with input validation, structured output, graceful abstention/failure, and untrusted-input handling for generative endpoints.
5. **Reproducible repo:** README with exact commands, pinned dependencies, fixed seeds, scripts, and saved artifacts.
6. **Model card:** complete and honest — intended use and non-use, data provenance, metrics, limitations, failure modes, safe-use recommendations.

## Stretch

- Deploy the API to a real host and share a live endpoint.
- Add monitoring hooks (log inputs/outputs, track a drift or quality signal) — a bridge to [C28 Crunch MLOps](../C28-CRUNCH-MLOPS/).
- Add a second baseline or model and recommend which to ship given cost, latency, and risk.

## What you're proving

Everything. That you can turn text into tensors, choose and build the right model, beat an honest baseline, evaluate and audit like a professional, and ship a documented, trustworthy system — never mistaking a fluent answer for a correct one. Twelve weeks ago none of this was in reach. Now it is a repository you can hand to anyone.
