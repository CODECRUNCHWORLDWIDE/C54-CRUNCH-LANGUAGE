# Challenge 1 — Prove RAG reduces hallucination

This is the empirical test of the whole responsible-generation arc. Measure it, do not assume it.

1. Build a factual QA evaluation set over your corpus (questions with known, source-supported answers), plus a set of questions your corpus *cannot* answer.
2. Answer both sets two ways: the bare model (no retrieval) and your RAG system.
3. Score **faithfulness/correctness**: for the answerable set, how many answers are correct and supported? For the unanswerable set, how many does each approach correctly *abstain* on vs hallucinate?
4. Report the comparison. RAG should show fewer unsupported claims on the answerable set and far better abstention on the unanswerable set — but also document any cases where RAG failed (retrieval miss, unsupported citation, ignored abstain).

**Deliverable:** the head-to-head faithfulness/abstention comparison with both wins and failures. This experiment is, in miniature, the argument for why grounding matters — make it rigorous, and be as honest about RAG's failures as its wins.
