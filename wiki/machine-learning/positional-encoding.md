---
Title: Positional Encoding
Topic: machine-learning
Updated: 2026-04-24
Sources: Vaswani et al. 2017
Raw: [Attention Is All You Need](../../raw/machine-learning/2017-06-12-attention-is-all-you-need.md)
---

# Positional Encoding

## Summary

Positional encoding gives the Transformer information about token order. Because the architecture removes recurrence and convolution, it needs a separate positional signal added to token embeddings at the bottom of the encoder and decoder stacks.

## Key Points

- Vaswani et al. use sine and cosine functions at different frequencies to construct fixed positional encodings.
- The positional encodings have the same dimensionality as token embeddings, so they can be added directly.
- The authors chose sinusoidal encodings because they expected them to support learning relative offsets and possibly extrapolate to longer sequence lengths than those seen during training.
- Learned positional embeddings were also tested and produced nearly identical results in the reported ablation.

## Evidence

- The source states that without recurrence or convolution, token order must be injected explicitly for the model to use sequence position.
- In the model-variation table, replacing sinusoidal positional encoding with learned positional embeddings produced nearly the same development BLEU as the base model.

## Conflicts And Caveats

- The paper hypothesizes better extrapolation from sinusoidal encodings but does not present a dedicated long-context extrapolation benchmark.
- The ablation suggests learned and sinusoidal encodings were similar for the reported translation setting, so the source does not establish sinusoidal encoding as universally superior.

## See Also

- [Transformer Architecture](transformer-architecture.md)
- [Self-Attention](self-attention.md)
