---
title: "Do LLMs take a wasteful path to their answers?"
slug: "wasteful-path"
year: 2026
order: 9
tags: ["research"]
flag: "v2"
metric: "3 phases"
summary: "An interpretability study that started with one question, whether a transformer's internal path to an answer is wasteful, and kept going: a circuit-finding replication, then an attempt to prune the model down to what it actually uses. The wandering turned out to be load-bearing, and the pruning failed honestly."
stack: ["Python", "PyTorch", "Qwen2.5", "logit lens", "Kaggle 2×T4"]
hasPage: true
seoTitle: "Do LLMs take a wasteful path to their answers? · Sebin Shaiju"
seoDescription: "A three-phase interpretability study on Qwen2.5: residual-stream trajectories with a random-init control, a replication of component-level circuit finding with self-repair, and a pruning plus distillation attempt that failed."
lede: "A hypothesis about cheaper inference, disproven by its own evidence, followed by two more phases asking which parts of the model really do the work, and whether you can keep only those."
facts:
  Models: "Qwen2.5 0.5B (all phases) and 1.5B (phase 1)"
  Compute: "Kaggle, 2× T4"
  Phase 1: "Trajectories: answer commits in the last ~20% of layers; route ~9× straight-line"
  Control: "Random-init twin: arithmetic routing 0.65 trained vs 0.01 random"
  Phase 2: "Replicated component-level circuit finding: ~28–30% of components, mostly MLPs; self-repair replicated"
  Phase 3: "Pruned 68% of heads and 40% of MLP neurons plus 5M-token distillation: failed"
links:
  - label: "Source on GitHub"
    url: "https://github.com/5EBIN/Do-LLMs-take-a-wasteful-path-to-their-answers"
---

## The question

If a transformer's internal representation ambles toward an answer instead of heading straight there, that slack looks like an opportunity: skip the wandering, and inference gets cheaper. This started as a test of whether that wandering is removable, and grew into three phases.

## Phase 1: is the path wasteful?

Reading the residual stream at every layer with the logit lens and cosine similarity, on Qwen2.5 at 0.5B and 1.5B:

- Answer entropy stays high through most of the network and collapses only in the final ~20% of layers.
- The directional path runs roughly 9× the straight-line distance.
- Route consistency depends on the task: arithmetic around 0.65, factual recall only 0.25 to 0.29.
- Paraphrasing a question while keeping its answer fixed keeps the route more consistent than unrelated facts. The wandering tracks content, not inefficiency.

**Control.** Every measurement was repeated on a randomly initialised twin of the model. Most of the detour is architecture (9.07 trained vs 7.11 random), but arithmetic's consistent routing is created by training (0.65 vs 0.01). That's the finding that survived.

## Phase 2: which components actually matter?

I replicated a recent component-level circuit-finding method (Jo et al.) on Qwen2.5-0.5B. Across tasks, roughly 28 to 30% of components carry the behaviour, mostly MLPs rather than attention heads, and knocking out a component triggers self-repair elsewhere in the network, which replicated cleanly.

## Phase 3: can you keep only those?

Arithmetic shared the most circuit across prompts, so it was the best case for pruning. I removed 68% of attention heads and 40% of MLP neurons and tried to recover quality with 5 million tokens of knowledge distillation. It didn't recover, and my component selection only tied a simpler optimisation-based baseline. The circuit being identifiable didn't make the rest of the model disposable.

## What it adds up to

Three ways of asking whether a model is doing unnecessary work, and three answers saying mostly no: the path is content-driven, the important parts are spread widely and repair each other, and cutting the rest breaks things. A useful negative result, measured carefully.
