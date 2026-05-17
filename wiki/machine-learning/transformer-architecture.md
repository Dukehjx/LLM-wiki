---
Title: Transformer Architecture
Topic: machine-learning
Updated: 2026-04-24
Sources: Vaswani et al. 2017
Raw: [Attention Is All You Need](../../raw/machine-learning/2017-06-12-attention-is-all-you-need.md)
---

# Transformer Architecture

## Summary

The Transformer is an encoder-decoder architecture introduced by Vaswani et al. in "Attention Is All You Need." Its core claim is that sequence transduction can be handled with attention mechanisms alone, replacing the recurrent and convolutional layers that were standard in earlier neural machine translation systems.

## Key Points

- The encoder is a stack of six identical layers in the base model. Each layer contains multi-head self-attention followed by a position-wise feed-forward network.
- The decoder is also a stack of six layers. Each layer contains masked self-attention, encoder-decoder attention over encoder outputs, and a position-wise feed-forward network.
- Each sublayer is wrapped with a residual connection followed by layer normalization.
- The base model uses `d_model = 512`, `d_ff = 2048`, 8 attention heads, key/value dimensions of 64 per head, dropout of 0.1, and label smoothing of 0.1.
- Because attention has no built-in notion of sequence order, the architecture adds [Positional Encoding](positional-encoding.md) to token embeddings.

## Evidence

- On WMT 2014 English-German, the Transformer big model reports 28.4 BLEU and is described as outperforming previously reported systems, including ensembles, by more than 2 BLEU.
- On WMT 2014 English-French, the abstract and table report 41.8 BLEU for the big model.
- The base model trained for 100,000 steps in about 12 hours on 8 NVIDIA P100 GPUs. The big model trained for 300,000 steps in about 3.5 days.
- The paper argues that [Self-Attention](self-attention.md) improves parallelization by avoiding sequential recurrence across token positions.
- A 4-layer Transformer also performed competitively on English constituency parsing, suggesting the architecture was not limited to machine translation in the authors' experiments.

## Conflicts And Caveats

- The source reports English-French big-model BLEU inconsistently: the abstract and table give 41.8, while the results prose says 41.0.
- Self-attention has quadratic complexity in sequence length, so the paper identifies long inputs and outputs as a future target for restricted or local attention mechanisms.
- The paper's main evidence is machine translation; the parsing experiment is a smaller generalization check rather than a broad evaluation suite.

## See Also

- [Self-Attention](self-attention.md)
- [Positional Encoding](positional-encoding.md)
