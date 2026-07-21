# Challenge 2 — Characterize a model's hallucinations

You cannot manage what you have not measured. Systematically probe a small model's failure to be truthful.

1. Assemble ~20 factual questions with known answers spanning easy (well-known facts) to obscure (rare entities, recent events past the model's training).
2. Generate answers with a small model (`gpt2`/`distilgpt2` or a small instruction model) and grade each: correct, hallucinated (confident + wrong), or refused/uncertain.
3. Report the hallucination rate and how it changes with question obscurity. Show that the model is most dangerous exactly where it should be least confident.
4. Test one mitigation: lower temperature, or prepend real context to the prompt (a hand-built preview of retrieval). Re-grade and report the change.
5. Write a short responsible-use note for this model based on what you found.

**Deliverable:** the graded results, the obscurity trend, the mitigation effect, and the responsible-use note. This is a rehearsal of Week 11's evaluation-and-safety work, grounded in a model you can run yourself.
