# Week 10 — Homework

Cement RAG before the final evaluation-and-safety week ties every thread together.

## Tasks

- Explain in a paragraph the three problems with parametric knowledge (staleness, no provenance, hallucination) and how RAG addresses each.
- Describe the full RAG pipeline in order and name one design decision and failure mode at each stage.
- Extend your RAG evaluation to report recall@k and at least one answer-faithfulness number on a held-out query set.
- Read the original RAG paper (Lewis et al., 2020) abstract and summarize how it combined a retriever and a generator.

## Definition of done

A committed repo implementing a full RAG pipeline (chunk → embed → index → retrieve → grounded cited generation with abstention) over a corpus you are allowed to use, with a retrieval evaluation (recall@k), an answer-faithfulness evaluation, and a head-to-head demonstration that it reduces hallucination versus the bare model while honestly documenting its failure modes.

Submit by committing your work to your course repo under `week-10/`.
