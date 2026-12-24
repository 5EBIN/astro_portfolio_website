---
title: "Attention, from code to silicon"
slug: "attention-code-to-silicon"
date: 2026-12-01
readingTime: "2 min + 11 slides"
tags: ["GPUs", "PyTorch", "learning in public"]
summary: "One attention layer at 4,096 tokens: standard attention writes 2 GiB to GPU memory, FlashAttention writes none of it. An 11-slide walk through autograd, fused projections, RoPE, tiling and why the same maths can give different bits."
seoTitle: "Attention, from code to silicon: an 11-slide walkthrough"
seoDescription: "Why standard attention writes 2 GiB to GPU memory at 4,096 tokens and FlashAttention writes none of it, plus autograd, fused QKV projections, RoPE and why the last bits can differ. With the full slide deck as a PDF."
links:
  - label: "Slides (PDF, 11 pages)"
    url: "/writing/attention-from-code-to-silicon.pdf"
  - label: "Original LinkedIn post"
    url: "https://www.linkedin.com/posts/sebin-shaiju-93bb41282_attention-from-code-to-silicon-one-layer-ugcPost-7533169804288032769-lXR4/"
---

One attention layer. 4,096 tokens. Standard attention writes 2 GiB to GPU memory. FlashAttention writes none of it.

With 32 heads in fp16, the score matrix and the probability matrix are 1 GiB each. Standard attention writes both to HBM and reads them back across three kernels. FlashAttention works through them a tile at a time in on-chip SRAM and writes only the final output, so neither matrix ever lands in GPU memory.

Think of a desk and a storeroom. Standard attention carries every half-finished sheet to the storeroom and back. FlashAttention keeps a small stack on the desk, finishes it there, and only files the answer.

Same maths. The last bits of the answer can still come out different.

The deck walks the whole layer in order. As `forward()` runs, autograd builds a graph of every step. `.backward()` walks that graph in reverse, applying one local gradient per node. Then 24 small projections become one big matrix multiply, and RoPE adds word order by rotating Q and K while V passes straight through.

I worked through the FlashAttention paper, RoFormer and the PyTorch docs, then turned my notes into 11 slides. Slide 4 runs the graph with real numbers, slide 8 shows the tiling, and the closing slides show why the bits shift.

**[Read the slides (PDF, 11 pages) →](/writing/attention-from-code-to-silicon.pdf)**

<iframe src="/writing/attention-from-code-to-silicon.pdf" title="Attention, from code to silicon (slides)" width="100%" height="720" loading="lazy" style="border:1px solid #ddd;border-radius:8px"></iframe>
