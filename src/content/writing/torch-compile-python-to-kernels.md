---
title: "How torch.compile turns PyTorch code into GPU kernels"
slug: "torch-compile-python-to-kernels"
date: 2026-12-03
readingTime: "2 min + 9 slides"
tags: ["PyTorch", "compilers", "learning in public"]
summary: "One if statement can quietly shrink torch.compile's speedup. A 9-slide walk from TorchDynamo's FX graph through AOTAutograd and TorchInductor to a Triton kernel, and why graph breaks stop fusion."
seoTitle: "How torch.compile turns PyTorch code into GPU kernels"
seoDescription: "Why one data-dependent if statement causes a graph break that stops torch.compile's fusion, and how TorchDynamo, AOTAutograd, TorchInductor and Triton turn Python into a GPU kernel."
links:
  - label: "Slides (PDF, 9 pages)"
    url: "/writing/torch-compile-python-to-kernels.pdf"
  - label: "Original LinkedIn post"
    url: "https://www.linkedin.com/posts/sebin-shaiju-93bb41282_how-torchcompile-turns-pytorch-code-into-ugcPost-7533181307506376705-AcA4/"
---

One if statement can quietly shrink torch.compile's speedup.

torch.compile's main win is fusion. Think of a desk and a storeroom. In eager mode, each op carries its result to the storeroom (GPU memory), and the next op fetches it back. Fusion merges the ops into one kernel, so the in-between results stay on the desk (on-chip registers) and far fewer results get filed.

To fuse anything, torch.compile first records your model as an FX graph: every tensor operation in order, showing which result feeds which. But an `if` on a tensor's value, like `if t.sum() > 0`, can't be resolved while recording. That's a graph break: the graph is cut, that line runs in eager Python, and fusion stops at every cut. `torch.where` or `torch.cond` keeps it in the graph, and `fullgraph=True` turns breaks into errors so you can find them.

TorchDynamo builds the FX graph: it watches your Python run and records every tensor operation as a node, plus checks on shapes and types so it knows when to rebuild it. AOTAutograd tidies the FX graph down to a small set of basic PyTorch operations (called ATen) and works out the backward pass ahead of time. TorchInductor merges the ops so the work stays on the desk, and writes it as a GPU kernel in Triton. Triton compiles that kernel to PTX.

I learned this going through the PyTorch 2 paper and docs, and turned my notes into 9 slides. Slide 5 shows the line that causes the cut and how to fix it. Slide 7 shows the kernel Inductor writes.

**[Read the slides (PDF, 9 pages) →](/writing/torch-compile-python-to-kernels.pdf)**

<iframe src="/writing/torch-compile-python-to-kernels.pdf" title="How torch.compile turns PyTorch code into GPU kernels (slides)" width="100%" height="720" loading="lazy" style="border:1px solid #ddd;border-radius:8px"></iframe>
