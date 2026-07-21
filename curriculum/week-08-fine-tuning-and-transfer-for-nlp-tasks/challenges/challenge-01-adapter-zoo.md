# Challenge 1 — One base model, many swappable skills

PEFT's superpower is many tiny task adapters over one frozen base. Build that and show it works.

1. Pick one base model and three different tasks (e.g. sentiment, topic, and a domain classification). Train a separate LoRA adapter for each, keeping the base frozen and shared.
2. Show that each adapter is only a few megabytes, versus a full fine-tuned copy per task.
3. Build a small demo that loads the shared base once and *hot-swaps* adapters to serve all three tasks. Confirm each adapter recovers its task's accuracy.
4. Discuss the serving economics: memory and disk for the adapter approach vs three full fine-tuned models, at, say, 100 tasks.

**Deliverable:** the three adapters, the hot-swap demo, and a written cost analysis at scale. This is exactly how real multi-tenant model-serving systems keep costs sane — you have built the core idea.
