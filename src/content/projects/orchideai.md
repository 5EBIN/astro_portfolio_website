---
title: "OrchideAI"
slug: "orchideai"
year: 2026
order: 0.2
tags: ["agents", "fullstack"]
flag: "compliance harness"
metric: "7 layers"
summary: "An AI software pipeline for regulated teams, built around a compliance harness: rules shape the plan, every file is checked as it is written, people sign off on what matters, and the record can be verified."
stack: ["Python", "FastAPI", "PostgreSQL", "Redis", "Next.js", "TypeScript"]
hasPage: true
featured: true
seoTitle: "OrchideAI: an AI software pipeline with a compliance harness · Sebin Shaiju"
seoDescription: "OrchideAI builds software with AI for regulated teams. Its compliance harness sets the rules before code is written, checks every file, routes key decisions to people and produces a hash-chained, auditor-verifiable record. UAE PDPL, SAMA CSF, NCA ECC, ISO/IEC 27001."
lede: "AI writes the code. A compliance harness decides what counts as checked, what counts as passed and who has to agree, and keeps the proof."
facts:
  What: "AI software pipeline for regulated teams"
  Core idea: "Compliance harness, a term I coined for AI-built software"
  Rules as code: "UAE PDPL, SAMA CSF, Saudi NCA ECC-2:2024, ISO/IEC 27001:2022, GCC baseline"
  Human control: "Plan approval always; security-sensitive changes always go to a person"
  Evidence: "Hash-chained audit trail and a manifest of every file"
  Stack: "FastAPI, PostgreSQL, Redis, Next.js, TypeScript"
links:
  - label: "Live site"
    url: "https://www.orchideai.com"
  - label: "What is a compliance harness?"
    url: "/writing/compliance-harness"
---

## What it is

OrchideAI is an independent project I'm building: an AI software pipeline for regulated teams. AI coding tools are fast, but they will report success on unfinished or unsafe code, and regulated teams have to prove which rule applied, who approved each change and what was actually checked.

## The compliance harness

While building OrchideAI I coined the term **compliance harness** for the layer that governs what the AI is allowed to ship. It puts code, not the model, in charge of what counts as checked, what counts as passed and who has to agree. In OrchideAI it works in seven layers:

1. **Requirements, regulations, then the plan, all as code.** It starts from what the software must do and the regulations it must meet, such as UAE PDPL, SAMA's cyber security rules, Saudi NCA ECC and ISO/IEC 27001, with each regulation's requirements written as rules in code. The plan made from both pins down every endpoint, the database schema and the rest of the design, and it is written as rules in code too, so every file must follow the plan and the regulations.
2. **Each endpoint gets obligations** by what it does, such as payments or personal data, and an endpoint with no label gets the strictest set.
3. **Every file is checked as it is written**, and a file that was never checked is marked unchecked and checked again.
4. **Results never round up.** A pass needs evidence down to the file and line, and a rule with no detector is shown as not evaluated, never green.
5. **People decide what matters.** The plan needs approval, security-sensitive changes always go to a person, and accepting a failing rule is a recorded exception with an owner and an expiry date.
6. **The plan stays the reference**, so a file is rebuilt when a plan change touches it.
7. **The record can be verified**, through a hash-chained audit trail and a manifest of every file in the compliance package.

The result is software an auditor can trace from requirement to delivery. The full explanation, including what's in the compliance package and what it deliberately doesn't claim, is in [What is a compliance harness?](/writing/compliance-harness).

## Built to keep running

Long AI pipelines have to survive restarts, retries and more than one worker. My two posts, *I almost fixed the exact thing keeping my agent alive* and *Two copies of my agent woke up owning the same task*, came out of making OrchideAI's pipeline reliable.
