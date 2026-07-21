# Lecture 2 — Parameter-efficient fine-tuning: LoRA and adapters

Fully fine-tuning a large model means updating and storing a complete copy of its parameters for every task — expensive in compute, memory, and disk. **Parameter-efficient fine-tuning** (PEFT) adapts a frozen large model by training a tiny number of *new* parameters. It is what makes customizing big models feasible on modest hardware, and LoRA is the method you must know.

## The key insight behind LoRA

**LoRA** (Low-Rank Adaptation; Hu et al., 2021) rests on an empirical observation: the *change* a task makes to a weight matrix during fine-tuning is **low-rank** — it can be well-approximated by the product of two much smaller matrices. So instead of updating a big weight matrix `W` (say 768×768 = ~590k parameters), you freeze `W` and learn a low-rank correction:

```
W_effective = W (frozen) + B A         # A: r×768,  B: 768×r,  rank r << 768
```

With rank `r = 8`, `A` and `B` together have `8×768 + 768×8 ≈ 12k` parameters — about 2% of the full matrix. You train only `A` and `B`; the original `W` never moves. At inference you can fold `BA` back into `W` for zero added latency.

```mermaid
flowchart LR
  X["Input x"] --> W["Frozen weight W"]
  X --> A["Low rank matrix A"]
  A --> B["Low rank matrix B"]
  W --> Sum["Add"]
  B --> Sum
  Sum --> Y["Output"]
```
*Only A and B are trained; the frozen W path and the low-rank BA path sum to produce the output.*

```python
from peft import LoraConfig, get_peft_model
cfg = LoraConfig(r=8, lora_alpha=16, target_modules=["q_proj", "v_proj"])
model = get_peft_model(base_model, cfg)
model.print_trainable_parameters()   # often <1% of total
```

## Why PEFT is more than a cost trick

- **Cheap to train:** far less memory (you do not store optimizer state for frozen weights), so large models fine-tune on a single modest GPU or even CPU for small models.
- **Cheap to store and swap:** each task's adapter is a few megabytes, not gigabytes. One frozen base model + many tiny task adapters, hot-swappable at serving time.
- **Resists catastrophic forgetting:** because the base weights are frozen, the model's general language ability is preserved by construction — you are adding a task skill, not overwriting the foundation.
- **Comparable accuracy:** on many tasks LoRA matches full fine-tuning within a point or two, for a fraction of the cost.

## Adapters and the PEFT family

LoRA is the most popular, but the family is broader: **adapter modules** (small bottleneck layers inserted between Transformer sub-layers, only they are trained), **prefix/prompt tuning** (learn a few virtual token vectors prepended to the input, freeze everything else), and **QLoRA** (LoRA on top of a *quantized* 4-bit base model, letting you fine-tune surprisingly large models on one consumer GPU). They share the philosophy: freeze the giant, train something small.

## When to use which

- **Full fine-tuning:** you have ample data and compute and want maximum performance on one task.
- **LoRA/PEFT:** the model is large, hardware is limited, or you need many task-specialized versions of one base model. This is the default for adapting large models today.
- **Feature extraction / linear probe:** quickest and cheapest, a fine baseline, weaker ceiling.
- **Prompting (Week 9):** no training at all — when even PEFT is more than the task warrants.

**Takeaway:** LoRA freezes a large model and learns a low-rank correction (two small matrices) to selected weight matrices, training under ~1% of parameters at near-full-fine-tuning accuracy. PEFT makes big-model customization cheap to train, tiny to store, hot-swappable, and resistant to forgetting — the standard way to adapt large models on limited hardware.
