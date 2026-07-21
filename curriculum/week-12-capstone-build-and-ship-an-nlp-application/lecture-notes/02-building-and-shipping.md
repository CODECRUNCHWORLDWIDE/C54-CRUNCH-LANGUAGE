# Lecture 2 — Building, shipping, and the repository as the deliverable

A brilliant model no one can run or understand does not count. The capstone deliverable is a *repository and a story*, not a notebook of cells you ran once. This lecture is how to build so it ships, and what shipping means.

## Build the walking skeleton first

Do not perfect the model before you can serve it. Build a **walking skeleton**: the thinnest possible version of the whole pipeline, working end to end, from day one:

```
data → (baseline) → a weak model → saved to disk → a serving script that loads it and returns a prediction
```

Even if the first model is barely better than the baseline, having the entire path working — including serving and a stub model card — de-risks the whole project. Then you improve the model *inside* a pipeline that already ships. Most failed projects invert this: they polish the model and run out of time for serving, evaluation, and documentation — the parts that actually make it usable.

```mermaid
flowchart LR
  A["Data"] --> B["Baseline"]
  B --> C["Weak model"]
  C --> D["Saved to disk"]
  D --> E["Serving script returns a prediction"]
```
*The walking skeleton: the whole pipeline working end to end before the model gets any better.*

## Serving: a small, honest API

Wrap your trained model in a minimal inference API — a `/predict` endpoint (FastAPI or Flask) that takes input text and returns the model's output. Keep it small; this is not a distributed-systems course. What matters:

- **Load the model once** at startup, not per request.
- **Validate and bound input** (length limits, type checks) — remember truncation from Week 1.
- **Return structured output** (JSON) with the prediction and, where relevant, confidence and — for RAG — citations.
- **Handle failure gracefully** — abstain or return an error rather than crash or hallucinate.
- **For any generative endpoint, treat input as untrusted** (Week 9's injection lesson) and never let it trigger consequential actions on its own authority.

If deployment is out of reach, a documented local `serve.py` plus example requests is an acceptable "ship." The point is that the model is *callable*, not trapped in a notebook.

## Reproducibility is not optional

Someone must be able to clone your repo and reproduce your results. That means:

- **A README** that states the problem, how to install, how to run training, how to evaluate, and how to serve — with exact commands.
- **Pinned dependencies** (a `requirements.txt` with versions) and **fixed random seeds**.
- **Scripts, not just notebooks:** a `train.py` that produces the saved model and an `evaluate.py` that produces the metrics. Notebooks are fine for exploration; the pipeline should be runnable headless.
- **Saved artifacts:** the trained model/adapter, the tokenizer/vocab, and the evaluation outputs, so results are inspectable without a full retrain.

## Tell the story honestly

The best capstones do not hide the warts — they *explain* them. "Here is what worked, here is what did not, here is what I would do with more time or data" reads as competence. Overclaiming reads as the opposite. Your Week-11 evaluation already found the failure modes; put them in the story, in the README and the model card. "Beat the TF-IDF baseline by 6 macro-F1 on held-out data, but underperforms on short inputs and shows a measured gap across dialect groups — do not use for X" is a stronger, more trustworthy result than a bare "94% accuracy."

**Takeaway:** build the walking skeleton — data to served prediction — first, then improve the model inside a pipeline that already ships. Serve behind a small, input-validating, structured-output API that treats input as untrusted. Make it reproducible (README, pinned deps, seeds, scripts, saved artifacts), and tell an honest story that names the failure modes. The repository someone can clone, run, and trust *is* the deliverable.
