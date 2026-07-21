# Challenge 1 — Visualize and interpret attention heads

Attention weights are interpretable — sometimes. Explore what your heads actually do, and stay honest about the limits of reading them.

1. Take a trained multi-head attention (yours from Exercise 2/3, or a pretrained BERT via Hugging Face) and extract attention weights for several sentences with interesting structure (coreference, long-distance agreement, punctuation).
2. Plot per-head heatmaps (token × token). Look for interpretable heads: one attending to the previous token, one linking pronouns to their referents, one focusing on the [SEP]/[CLS] tokens.
3. Document at least two heads with a plausible function and one head whose behavior you *cannot* interpret.
4. Read the caution: attention weights are *not* a faithful explanation of model decisions (there is real debate — "Attention is not Explanation" vs "Attention is not not Explanation"). Write two sentences on why a pretty heatmap is suggestive, not proof.

**Deliverable:** annotated heatmaps and your honest write-up including the interpretability caveat. Being able to *use* attention visualizations while not *overclaiming* them is the mature stance.
