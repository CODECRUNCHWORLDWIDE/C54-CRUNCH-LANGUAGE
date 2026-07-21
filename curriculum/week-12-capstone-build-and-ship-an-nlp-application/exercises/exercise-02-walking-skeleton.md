# Exercise 2 — Build the walking skeleton

**Goal:** get the whole pipeline shipping end to end before improving the model.

## Tasks

1. Build the thinnest complete pipeline: data → a (possibly weak) model → saved to disk → a `serve.py` that loads it and returns a prediction for an input.
2. Confirm the served endpoint returns structured output and handles a bad/empty/oversized input without crashing.
3. Write a stub README with install/train/evaluate/serve commands, and a stub model card with the sections filled as placeholders.
4. Commit this end-to-end skeleton. Everything from here is improvement inside a pipeline that already ships.

## Deliverable

A committed repo where `train.py` produces a saved model and `serve.py` returns a prediction — even if the model is weak. This de-risks the entire capstone; the model only gets better from here.
