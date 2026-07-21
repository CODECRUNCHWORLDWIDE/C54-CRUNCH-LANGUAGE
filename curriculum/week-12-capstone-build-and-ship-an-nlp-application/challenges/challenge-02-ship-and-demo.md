# Challenge 2 — Ship it and record the demo

A model that only runs in your notebook is not shipped. Cross the last gap.

1. Make your API robust: load-once startup, input validation and bounding, structured output (with citations for RAG), graceful abstention/error handling, and — for generative endpoints — treatment of input as untrusted (no consequential actions on input authority).
2. Ensure reproducibility: pinned `requirements.txt`, fixed seeds, scripted `train`/`evaluate`/`serve`, saved artifacts, and a README a stranger can follow.
3. Record a short demo: call the API on a normal input, on an input where the model should abstain or fail gracefully, and (if generative) on an adversarial input to show your injection handling.
4. Do a final honesty pass: does the README/model card name the failure modes your evaluation found? Fix any overclaiming.

**Deliverable:** the robust served API, the reproducible repo, and the recorded demo including a graceful-failure case. Shipping — with honest failure handling on display — is what turns twelve weeks of learning into a portfolio piece someone can trust.
