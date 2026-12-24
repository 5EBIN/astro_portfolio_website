---
title: "Samar"
slug: "samar"
year: 2026
order: 0.5
tags: ["fullstack", "agents"]
flag: "open source"
metric: "0 uploads"
summary: "Free browser tools that never upload your files. PDFs, images, spreadsheets, resumes and prompts are processed in the tab with WebAssembly and Web Workers, and a website maker turns a business's details into six distinct sites with no language model at all."
stack: ["Next.js", "TypeScript", "WebAssembly", "Web Workers", "onnxruntime-web", "AGPL-3.0"]
hasPage: true
featured: true
seoTitle: "Samar: browser tools that never upload your files · Sebin Shaiju"
seoDescription: "Open-source, privacy-first browser tools: PDF, image, data, developer and AI-prompt tools that run entirely in the tab, a local RAG search, and a deterministic website maker that generates six distinct multi-page sites with no language model."
lede: "A tool site built on one promise you can check yourself: open DevTools, use any tool, and watch no request carry your file."
facts:
  Live: "samar.orchideai.com (pre-release)"
  Privacy: "Files processed in the tab; CSP blocks requests to other sites"
  Engines: "pdf-lib, pdf.js, fflate, tesseract.js, onnxruntime-web, each behind one adapter"
  AI: "No generative model; small static embeddings (~8 MB) run on the device"
  Enforced in CI: "Playwright asserts no cross-origin request; same input, same score"
  Licence: "AGPL-3.0-only; sites you make are yours (CC0)"
links:
  - label: "Live site"
    url: "https://samar.orchideai.com"
  - label: "Source on GitHub"
    url: "https://github.com/5EBIN/Samar"
---

## Why

Most online tools upload your file to someone's server to compress a PDF or strip a photo's location data. Samar does the work in your browser instead, with WebAssembly, Web Workers and the browser's own engines. No account, no server-side processing, and the page's security policy blocks it from talking to other sites even by accident.

## What's in it

PDF tools (compress, merge, split, sign, redact, OCR), image tools (compress, convert, resize, remove EXIF), data tools (Excel and CSV, JSON, joins, anonymising), developer utilities, an ATS resume checker with deterministic scores that explain every point, a prompt library and linter, and a local search over your own files that builds a cited prompt you paste into any model.

## The website maker

The featured tool turns a small business's details into six home page designs that genuinely differ, then builds the picked one into a full multi-page site, exported as HTML or a React or Vue project. There's no language model in the loop: layouts come from a rule-based composer that scores and diversifies candidates, and a tiny on-device embedding model only suggests where the owner's own paragraphs should go. Same input and seed, same six designs, every time.

## How it's built

Every library sits behind exactly one engine adapter, tools are declared as manifests, and a build-time registry generates the routes, sitemap, structured data and `llms.txt`. The invariants (no file leaves the device, no `eval`, no layout shift at phone width, every claim on a page true at runtime) are checked in CI, not just promised.

## Prior art, on purpose

The README publishes the website maker, local search and scoring methods in enough detail to reimplement them, so no one else can patent them, while the AGPL licence keeps the code open.
