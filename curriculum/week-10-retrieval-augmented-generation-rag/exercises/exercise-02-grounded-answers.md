# Exercise 2 — Generate grounded, cited answers

**Goal:** turn retrieved passages into a trustworthy answer.

## Tasks

1. Write a grounded-generation prompt that inserts the top-`k` retrieved chunks with source labels and instructs the model to answer only from them, cite sources by number, and abstain if unsupported.
2. Run the full pipeline (retrieve → generate) on 10 questions your corpus can answer. Check that answers cite the right sources.
3. Ask 3 questions your corpus *cannot* answer and confirm the system abstains rather than fabricating. If it fabricates, strengthen the abstain instruction and retry.
4. Find one answer whose citation does *not* actually support the claim, and note it.

## Deliverable

A notebook demonstrating grounded, cited answers plus correct abstention on unanswerable questions, and at least one caught unsupported-citation case. Abstention working correctly is as important as answering.
