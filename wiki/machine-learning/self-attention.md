---
Title: Self-Attention
Topic: machine-learning
Updated: 2026-04-24
Sources: Vaswani et al. 2017
Raw: [Attention Is All You Need](../../raw/machine-learning/2017-06-12-attention-is-all-you-need.md)
---

# Self-Attention

## Summary

Self-attention relates positions within the same sequence to compute contextual representations. In the Transformer, encoder self-attention lets each input position attend to all positions in the previous encoder layer, while decoder self-attention is masked so generation cannot attend to future output positions.

## Key Points

- Scaled dot-product attention maps queries, keys, and values to weighted sums of values. Scores are scaled by the square root of the key dimension before softmax.
- The scaling factor is used because large dot products can push softmax into regions with very small gradients.
- Multi-head attention applies several attention operations in parallel over learned projections, concatenates the results, and projects them back to the model dimension.
- The base Transformer uses 8 attention heads, each with 64-dimensional keys and values.
- In the paper's ablations, one attention head underperformed the base multi-head setup, while too many heads also reduced quality.

## Evidence

- The paper compares self-attention with recurrent and convolutional layers using per-layer complexity, minimum sequential operations, and maximum path length between positions.
- Self-attention has constant maximum path length between any two positions in the layer, which the authors connect to learning long-range dependencies.
- The authors report that some attention heads appear to specialize in syntactic or semantic patterns in visualizations, but present this as suggestive interpretability evidence rather than proof.

## Conflicts And Caveats

- Self-attention's per-layer complexity is quadratic in sequence length. The paper notes that restricted self-attention could reduce cost for long sequences but would increase maximum path length.
- Attention visualizations do not by themselves establish causal explanations of model behavior.

## See Also

- [Transformer Architecture](transformer-architecture.md)
- [Positional Encoding](positional-encoding.md)
