# Mini-Project — A Measured, Robust, Injection-Aware Prompt System

## Brief

Build a prompt-driven solution to a real task and hold it to the same standard as a trained model: measured on held-out data, robust across rewordings, reliable in output format, and hardened against injection. This is prompting as engineering, not folklore.

## Requirements

1. **Task + held-out set:** a labeled evaluation set (and a final test set looked at once).
2. **Three regimes:** zero-shot, few-shot, and chain-of-thought (where the task warrants), each evaluated with a real metric.
3. **Structured output:** parseable output with a reported parse-success rate and a failure-handling strategy.
4. **Sensitivity study:** accuracy across several prompt paraphrases, reporting the spread, with a robustness-aware final choice.
5. **Security:** at least two documented prompt injections and the partial mitigations you applied, plus a threat note.
6. **Honest write-up:** compare your best prompt's cost and accuracy against a fine-tuned or classical baseline from earlier weeks.

## Stretch

- Add self-consistency (sample several chain-of-thought answers, take a majority vote) and measure the accuracy gain vs the extra cost.
- Compare two different-sized instruction models on the same prompts and discuss where in-context learning improves with scale.

## What you're proving

You can steer models with words as a disciplined engineering practice — measuring, not guessing — and you treat prompt-driven systems with the security seriousness they demand. The reflex that untrusted text is never a trusted instruction is one of the most important things this course teaches; here you prove you have it.
