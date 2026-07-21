# Week 10 — Retrieval-augmented generation (RAG)

> **Goal:** by Sunday you can build a retrieval-augmented generation pipeline end to end — chunk and embed a corpus, index it in a vector store, retrieve relevant passages for a query, and generate a grounded, cited answer — and evaluate both retrieval and answer quality.

Week 7 named the core problem of generation: models hallucinate because they optimize for plausible, not true, and their knowledge is frozen at training time and uncitable. **Retrieval-augmented generation** (RAG) is the strongest practical answer. Instead of trusting the model's parametric memory, you *retrieve* relevant passages from a real corpus at query time and put them in the prompt, so the model answers *from sources it can cite*. This grounds answers in verifiable text, lets you update knowledge by updating documents (no retraining), and makes answers auditable. You will build the full pipeline — chunk, embed, index, retrieve, generate — and, in this course's spirit, evaluate whether it actually reduces hallucination rather than assuming it does.

## Learning objectives

By the end of this week, you will be able to:

- **Explain** why RAG grounds generation and reduces hallucination compared to relying on parametric memory.
- **Build** a retrieval pipeline: chunk documents, embed them, and index them in a vector store.
- **Retrieve** relevant passages with semantic (dense) search and combine them with a generator to answer.
- **Generate** grounded answers that cite their sources and abstain when retrieval finds nothing relevant.
- **Evaluate** RAG at both stages — retrieval quality and answer faithfulness — with real metrics.

## Prerequisites

- The previous week's mini-project, committed and working.

## This week

**Lectures**

1. [Lecture 1 — Why retrieval-augmented generation](lecture-notes/01-why-rag.md)
2. [Lecture 2 — Building the retrieval half: chunk, embed, index, search](lecture-notes/02-building-retrieval.md)
3. [Lecture 3 — Grounded generation, citations, and evaluating RAG](lecture-notes/03-grounded-generation-and-eval.md)

**Exercises**

1. [Exercise 1 — Chunk, embed, and index a corpus](exercises/exercise-01-chunk-and-embed.md)
2. [Exercise 2 — Generate grounded, cited answers](exercises/exercise-02-grounded-answers.md)
3. [Exercise 3 — Evaluate the retriever](exercises/exercise-03-eval-retrieval.md)

**Challenges**

1. [Challenge 1 — Prove RAG reduces hallucination](challenges/challenge-01-rag-vs-bare.md)
2. [Challenge 2 — Improve a weak retriever](challenges/challenge-02-harden-retrieval.md)

**Then:** the [mini-project](mini-project/) is the week's real build. Finish it before Week 11.

## Deliverable

A working RAG system over a document corpus you choose: chunking + embedding + vector index + retrieval + grounded, cited generation, with an evaluation of retrieval quality (e.g. recall@k) and answer faithfulness, and an explicit abstain-when-unsupported behavior.

See also: [homework](homework.md) · [quiz](quiz.md) · [resources](resources.md).
