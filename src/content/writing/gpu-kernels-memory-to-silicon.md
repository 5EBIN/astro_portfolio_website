---
title: "GPU kernels, from memory to silicon"
slug: "gpu-kernels-memory-to-silicon"
date: 2026-12-08
readingTime: "2 min + 9 slides"
tags: ["GPUs", "compilers", "learning in public"]
summary: "Triton's matrix multiply trades a little precision for speed by default. The last of seven surprises from following one kernel from Python down to the chip: the code path to SASS, the memory path to registers, warps, and what's etched versus coded."
seoTitle: "GPU kernels, from memory to silicon: seven surprises"
seoDescription: "Following one Triton kernel from Python to the chip: Triton IR, LLVM IR, PTX and SASS, the HBM to register memory path, 32-thread warps, tensor cores etched in silicon, and tl.dot's TF32 default."
links:
  - label: "Slides (PDF, 9 pages)"
    url: "/writing/gpu-kernels-ptx-to-silicon.pdf"
  - label: "Original LinkedIn post"
    url: "https://www.linkedin.com/posts/sebin-shaiju-93bb41282_gpu-kernels-from-memory-to-silicon-ugcPost-7533174354721914880-LbKn/"
---

Triton's matrix multiply trades a little precision for speed by default, so it can run on the GPU's tensor cores. It's a smart choice, as long as you know it's there.

On newer NVIDIA GPUs, `tl.dot` rounds 32-bit inputs to TF32: 10 bits of detail instead of 23. Much faster, slightly different results. One setting, `input_precision`, lets you choose.

That was the last of seven surprises from following one kernel from Python down to the chip.

On the way down, the code changes form: Python → Triton IR → LLVM IR → PTX → SASS. Triton's compiler ends at PTX. NVIDIA's ptxas writes the final opcodes, like FFMA, in 128-bit words that carry notes telling the chip when to wait.

At the very bottom, the tensor core that does the matrix maths is etched into the silicon. It can't change after the chip is made. Everything above it is code whose job is to keep it fed.

The data makes its own trip: HBM → L2 → shared memory → registers. Each step up is smaller and faster, so a lot of speed comes from keeping data near the top.

And threads run in groups of 32 that do the same step at the same time, so an if/else that splits a group makes each side wait for the other.

I turned my notes into 9 slides. Slide 2 traces the memory, slide 5 follows the code into SASS, slide 6 opens up a 128-bit instruction, slide 7 shows what's etched and what's code, and slide 8 shows the precision setting.

**[Read the slides (PDF, 9 pages) →](/writing/gpu-kernels-ptx-to-silicon.pdf)**

<iframe src="/writing/gpu-kernels-ptx-to-silicon.pdf" title="GPU kernels, from memory to silicon (slides)" width="100%" height="720" loading="lazy" style="border:1px solid #ddd;border-radius:8px"></iframe>
