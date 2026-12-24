---
title: "GridDocket"
slug: "griddocket"
year: 2026
order: 2.5
tags: ["fullstack", "agents"]
metric: "human-approved"
summary: "A document review assistant for project offices. A vision model reads invoices, minutes, requirement PDFs and identity documents; a person approves every extracted field before it becomes a task."
stack: ["Next.js", "TypeScript", "SQLite", "Better Auth", "vision LLM"]
hasPage: true
featured: true
seoTitle: "GridDocket: a document review assistant for project offices · Sebin Shaiju"
seoDescription: "A Next.js document review assistant: vision-LLM extraction with confidence scores and human approval, invoice-to-PO checks, role-routed tasks with overdue tracking, and document Q&A that cites the page and line or says it isn't there."
lede: "Project offices run on paperwork. GridDocket reads it, shows how sure it is, and waits for a person to approve before anything becomes work."
facts:
  Stack: "Next.js, TypeScript, SQLite, Better Auth"
  Extraction: "Vision LLM via OpenRouter, fields shown with confidence scores"
  Documents: "Invoices, meeting minutes, client requirement PDFs, identity documents (KYC-style)"
  Control: "A person approves every extracted field"
  Q&A: "Answers cite the page and quoted line, or say the answer isn't there"
---

## What it does

Upload an invoice, a set of meeting minutes, a client requirement PDF or an identity document. A vision model extracts the fields, each with a confidence score, and nothing moves until a person approves them.

## Where it earns its keep

- **Invoices** are checked against purchase orders.
- **Approved requirements and action items** become tasks routed to the responsible role, with overdue tracking and role-based access.
- **Document Q&A** answers with the page and the quoted line, or says plainly that the document doesn't contain the answer.
- **A project view** shows cost and schedule health (CPI, SPI, EAC) on sample data.

## The design rule

The model proposes, a person approves. Extraction is where language models are genuinely useful, and also where a confident wrong number does the most damage, so every value stays visible, scored and approvable rather than silently trusted.
