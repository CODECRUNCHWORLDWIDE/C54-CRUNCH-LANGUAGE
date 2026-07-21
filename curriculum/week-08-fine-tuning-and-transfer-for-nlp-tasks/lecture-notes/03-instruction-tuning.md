# Lecture 3 — Instruction tuning: from base model to assistant

A base language model — pure next-token prediction on web text — is not the helpful assistant you interact with. Ask a base GPT "What is the capital of France?" and it might continue with *more questions*, because question-lists are a plausible web continuation. **Instruction tuning** (and alignment) is the fine-tuning that closes the gap between "predicts plausible text" and "does what you ask." Understanding it demystifies how modern chat models came to be.

## The problem: base models complete, they do not assist

A base model learned the distribution of internet text. That distribution includes helpful answers, but also spam, arguments, unfinished thoughts, and lists of more questions. Given a prompt, the base model produces a *plausible continuation of internet text*, which is often not a helpful, direct response. It has the *capability* (the knowledge is in there) but not the *behavior*.

## Step 1: Supervised instruction tuning

Fine-tune the base model on a curated dataset of **(instruction, good response)** pairs — thousands of examples of "here is a request, here is a helpful answer." This is ordinary supervised fine-tuning (next-token loss on the response), but the *data* teaches a behavior: when given an instruction, produce a direct, helpful, well-formatted answer. After this step the model follows instructions, formats responses, and generalizes the *style* of helpfulness to instructions it never saw. Datasets like FLAN and open instruction sets made this reproducible.

## Step 2: Learning from preferences (RLHF / DPO)

Supervised instruction tuning teaches "a good answer looks like this." A further step teaches "this answer is *better* than that one" using human **preference** data: show people two model responses, record which they prefer, and train the model to produce more-preferred outputs. Classic approaches use reinforcement learning from human feedback (**RLHF**) — train a reward model on the preferences, then optimize the policy against it; newer approaches like **DPO** (Direct Preference Optimization) skip the separate reward model and optimize preferences directly, more simply. The effect: the model becomes more helpful, more honest about uncertainty, and more likely to refuse harmful requests. You do not need to implement RLHF in this course, but you must understand *what it does* and *why chat models behave differently from base models*.

```mermaid
flowchart LR
  Base["Base language model - next token prediction"] --> SFT["Supervised instruction tuning - instruction response pairs"]
  SFT --> Pref["Preference learning - RLHF or DPO"]
  Pref --> Assist["Aligned assistant - helpful and steerable"]
```
*Two fine-tuning stages turn a raw next-token predictor into a steerable assistant.*

## What alignment does and does not fix

Alignment makes models more helpful, more likely to say "I'm not sure," and more resistant to obvious misuse. It does **not** make them truthful oracles — an instruction-tuned model still hallucinates, just more politely, and can be jailbroken. Alignment shifts behavior; it does not install a fact-checker. Keep Week 7's rule: a fluent, well-aligned answer is still not necessarily a correct answer.

## Why this matters for the rest of the course

Weeks 9–10 (prompting, in-context learning, retrieval-augmented generation) *assume* an instruction-following model — they work because instruction tuning made models steerable by natural-language descriptions of tasks. When you write a prompt in Week 9 and the model just *does* the task, that responsiveness is the direct product of instruction tuning. And the honesty caveats you attach to those systems trace back to alignment's limits.

## The practical spectrum, unified

You now have the full adaptation toolkit, from most to least training:

1. **Full fine-tuning** — update everything (Week 6).
2. **PEFT / LoRA** — train a tiny adaptation (this week).
3. **Instruction tuning** — a special fine-tune that installs task-following behavior (this lecture).
4. **Prompting / in-context learning** — no training at all, steer with words (Week 9).
5. **Retrieval augmentation** — add knowledge at inference, no training (Week 10).

Each row is cheaper and less permanent than the one above. The engineering skill is choosing the lightest tool that meets the need.

**Takeaway:** base models predict plausible text; instruction tuning (supervised on instruction–response pairs) plus preference learning (RLHF/DPO) converts them into helpful, steerable assistants that follow requests and express uncertainty. It shifts behavior, not truthfulness — models still hallucinate. Instruction tuning is why the prompting and retrieval of Weeks 9–10 work at all.
