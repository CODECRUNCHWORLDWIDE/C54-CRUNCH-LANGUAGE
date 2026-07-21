# Mini-Project — A Grounded, Cited, Evaluated RAG System

## Brief

Build the standard architecture for trustworthy factual LLM applications, end to end, and evaluate it like an engineer: retrieval quality, answer faithfulness, and a proven (not assumed) reduction in hallucination — with failure modes named.

## Requirements

1. **Corpus + pipeline:** chunking (with overlap and metadata), passage embedding, a vector index, top-`k` retrieval, and grounded generation that cites sources and abstains when unsupported. Use only data you are allowed to use.
2. **Retrieval evaluation:** recall@k on a labeled query set; a dense-vs-sparse (or hybrid) comparison.
3. **Answer evaluation:** faithfulness/groundedness on a held-out query set (manual rubric or a framework), plus correct-abstention rate on unanswerable questions.
4. **Hallucination comparison:** bare model vs RAG, reporting the reduction *and* RAG's own failures.
5. **Provenance:** citations that actually support their claims (spot-checked), with attribution and no verbatim over-copying.

## Stretch

- Add a cross-encoder reranker and measure the answer-quality lift.
- Add conversational memory (multi-turn RAG) and handle a follow-up question that depends on the previous turn.

## What you're proving

You can build the architecture that makes generative models trustworthy for factual work — grounding answers in verifiable sources — and you evaluate it honestly at every stage. RAG is one of the most employable skills in NLP right now, and doing it *with* rigorous evaluation, rather than as an ungrounded demo, is exactly what distinguishes a real practitioner.
