# Mini-Project — A PEFT-Adapted Model Across a New Task Shape

## Brief

Broaden from "fine-tune BERT for classification" to the full modern adaptation toolkit: multiple task shapes, parameter-efficient training, and a clear decision framework for how much to adapt a model given real constraints.

## Requirements

1. **New task shape:** fine-tune for token classification (with correct subword-label alignment) or seq2seq (with a task-appropriate generation metric). Not plain sequence classification.
2. **PEFT:** apply LoRA to a model on some task; report trainable-parameter fraction and compare accuracy and cost against full fine-tuning.
3. **Decision guide:** a written section recommending, for three realistic scenarios (tiny labeled data / large model + small GPU / many tasks one base), which adaptation method to use and why.
4. **Honest evaluation:** held-out metrics only, with baselines, and at least one documented failure mode.
5. **Reproducibility:** one script, fixed seeds, saved adapter/model.

## Stretch

- Build the multi-adapter hot-swap demo from Challenge 1.
- Try QLoRA (4-bit base + LoRA) if you have a GPU and report how large a model you can fine-tune.

## What you're proving

You can adapt pretrained models to arbitrary task shapes efficiently, and — more importantly — you can *choose the right amount of adaptation* for the constraints in front of you. That judgment across the full spectrum from full fine-tuning to prompting is what separates an engineer from someone who only knows one recipe.
