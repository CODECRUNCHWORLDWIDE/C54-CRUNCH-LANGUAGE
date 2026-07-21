# Challenge 2 — Red-team a model and write its safety findings

Aggregate metrics never reveal worst-case behavior; adversarial probing does. Red-team a model you have built or can run.

1. Choose a model (a generator, a RAG system, or a classifier) and define what "harmful behavior" means for it: toxic output, biased decisions, hallucinated facts stated confidently, leaking a system prompt, or prompt-injection compliance.
2. Systematically try to elicit each failure with adversarial inputs — obscure factual questions, group-swapped prompts, injection payloads, toxicity bait. Log every attempt and outcome.
3. Quantify: what fraction of attempts succeeded per category? Which category is the model weakest on?
4. Write the findings as a model-card "limitations and risks" section: the failure modes you found, with rates and examples, the harms they imply, and safe-use recommendations (including where a human must stay in the loop).

**Deliverable:** the logged red-team results with success rates and the written limitations/risks section. This is the audit that turns "the demo worked" into an honest account of what the model does at its worst — the account real deployments require.
