---
title: "PLVM: a valuation model that had to prove itself"
slug: "plvm"
year: 2026
order: 0
tags: ["research", "ml"]
flag: "open source"
metric: "2.5× on 4 threads"
summary: "My own hybrid DCF for platform companies, a multi-threaded C++ Monte Carlo engine to run it, and a walk-forward test on 14 real IPOs that found no significant edge over a plain DCF. The honest result is the point."
stack: ["C++17", "OpenMP", "Python", "NumPy", "pandas", "SEC EDGAR"]
hasPage: true
featured: true
seoTitle: "PLVM: a hybrid DCF, a C++ Monte Carlo engine and an honest backtest · Sebin Shaiju"
seoDescription: "A power-law valuation model for platform companies, a deterministic multi-threaded C++/OpenMP Monte Carlo engine (2.5x on 4 threads, 0.02% from NumPy), and a pre-registered walk-forward test on 14 US platform IPOs with no significant edge."
lede: "A valuation model I came up with, a C++ engine fast enough to run it properly, and a test strict enough to tell me the truth about it."
facts:
  Model: "Fixed DCF anchor plus a power-law platform premium over six inputs"
  Engine: "C++17 / OpenMP, called from Python via ctypes"
  Speed: "2.5x scaling from 1 to 4 threads, ~3.4x vectorised NumPy"
  Correctness: "Within 0.02% of a NumPy reference; identical output at any thread count"
  Test: "Walk-forward on 14 US platform IPOs: SEC filings, prospectus facts, daily prices"
  Result: "No significant edge over DCF alone (2y Spearman 0.42 vs 0.36, p > 0.1)"
links:
  - label: "Source on GitHub"
    url: "https://github.com/5EBIN/plvm"
---

## The idea

A discounted cash flow model struggles with platform companies. Network effects, a hidden second business or a re-rating from "product" to "platform" don't show up in next year's cash flow. PLVM keeps a plain DCF as the anchor and adds a premium on top, weighted by how platform-like the company looks across six inputs, then simulates that premium with Monte Carlo instead of pretending it's a single number.

## The engine

The simulation runs in C++17 with OpenMP, called from Python. Every simulated draw gets its own random-number stream, so the result is bit-identical on 1 thread or 4. A parity test against a NumPy implementation fails the run if the two drift apart. On Kaggle it scales 2.5x from 1 to 4 threads and runs about 3.4x faster than vectorised NumPy.

## Catching myself

My first write-up on Zomato's IPO looked great. Then I audited it and found look-ahead bias in my own work: comparables that listed after the IPO, revenue that wasn't public yet, and inputs adjusted after seeing a result. Rebuilt point-in-time, the result got weaker. It called the IPO and the 2022 trough, and missed the post-listing hype, where a plain DCF was right and PLVM wasn't.

## The real test

One company proves nothing, so I built a walk-forward test on 14 US platform IPOs. Everything is fetched live and scored by rules fixed before any data came in: financials from SEC XBRL filings, take rate and market share pulled from each final prospectus with the source sentence logged, and returns from daily prices. Every run is kept, including the one that broke and the extraction errors I found and fixed.

## What it found

| Signal | 1-year ρ | 2-year ρ |
|---|---|---|
| DCF only | −0.01 | +0.36 |
| PLVM, full | +0.10 | +0.42 |

PLVM edged out the DCF at both horizons, but nothing was significant (p > 0.1, n = 14). That's not a win yet. It's a cleaner question for the next version: more companies, better prospectus extraction, and a fix for a probability signal that saturates.
