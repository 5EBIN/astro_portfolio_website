---
title: "What is a compliance harness? Governing AI-generated code for regulated teams"
slug: "compliance-harness"
date: 2026-12-25
readingTime: "6 min"
tags: ["compliance harness", "AI-generated code", "regulated software", "agents"]
summary: "A compliance harness is the layer around AI-generated software that sets the rules before any code is written, checks every file against them as it is built, sends the decisions that matter to a person, and keeps a record an auditor can verify. Here are the seven layers I built in OrchideAI."
seoTitle: "What is a compliance harness? AI-generated code for regulated teams"
seoDescription: "A compliance harness sets the rules before AI writes code, checks every file as it is built, routes key decisions to a person and keeps an auditor-verifiable record. The seven layers, the evidence package and how it differs from agent harnesses and security scanners."
links:
  - label: "OrchideAI"
    url: "https://www.orchideai.com"
  - label: "OrchideAI project page"
    url: "/projects/orchideai"
---

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "DefinedTerm",
  "name": "Compliance harness",
  "description": "The layer around AI-generated software that sets the rules before any code is written, checks every file against them as it is built, sends the decisions that matter to a person, and keeps a record an auditor can verify.",
  "url": "https://sebinshaiju.com/writing/compliance-harness",
  "inDefinedTermSet": { "@type": "DefinedTermSet", "name": "Sebin Shaiju glossary" },
  "subjectOf": { "@type": "SoftwareApplication", "name": "OrchideAI", "url": "https://www.orchideai.com" }
}
</script>

**A compliance harness is the layer around AI-generated software that sets the rules before any code is written, checks every file against them as it is built, sends the decisions that matter to a person, and keeps a record an auditor can verify.**

I coined the term for AI-built software while building [OrchideAI](/projects/orchideai), an independent project of mine for regulated teams. A compliance harness is *harness engineering*, the practice of building the system around an AI model so that it writes code reliably, done compliance first: the rules shape the harness from the start, so it also proves which rule applied, who agreed and what was actually checked.

## Why AI-built software needs a compliance harness

AI coding tools are fast. But a model will happily write an endpoint that returns a customer's phone number to anyone, or a function that says "implement later", and still report success.

Regulated teams have to show which rule applied to each part of the system, who approved each change and what was really verified. Doing compliance at the end means rebuilding that story from memory. A compliance harness makes it part of how the software is built, and puts code, not the model, in charge of what counts as checked, what counts as passed and who has to agree.

## The seven layers of a compliance harness

**1. Requirements, regulations, then the plan, all as code.** It starts from what the software must do and the regulations it must meet, such as UAE PDPL, SAMA's cyber security rules, Saudi NCA ECC and ISO/IEC 27001. Each regulation's requirements are written as rules in code: for example, "an endpoint that reads personal data must check the caller is allowed to" becomes a check that runs on the code. The plan is made from both, and it pins down every endpoint, the database schema and the rest of the design. The plan is then written as rules in code too, so every file has to follow the plan and the regulations, and the code is built against them rather than only scanned for them afterwards.

**2. Each endpoint gets obligations.** Planning labels every endpoint by what it does, such as payments, reading personal data or admin. Code then maps those labels to the rules that apply. An endpoint with no label gets the strictest set, so a gap fails closed rather than open.

**3. Every file is checked as it is written.** Each file goes through a placeholder check (no TODOs, no empty functions), a model review against its purpose, and the selected rules. A file that finished but was never checked is marked unchecked and checked again without being rewritten.

**4. Results never round up.** A pass must point to evidence, down to a file and a line. A keyword inside a comment or a string does not count. If a rule has no detector for the project's language, the result is "not evaluated", shown in grey and never green. An AI opinion is labelled AI-assessed and only counts once a person confirms it.

**5. People make the decisions that matter.** Building waits for plan approval. The owner chooses automatic file approval or approving every file, and changes that look security sensitive go to a person either way. Accepting a failing rule is a recorded exception with a reason, an owner, a compensating control and an expiry date, and it never turns the fail into a pass.

**6. The plan stays the reference.** If the plan changes while a file is being built, the file is compared with the change and rebuilt if the change touches it. Standing rules such as "do not touch the checkout page" are checked by code before any design work is queued.

**7. The record can be verified.** Every event goes into a hash-chained audit trail. The compliance package includes that trail and a manifest with the hash of every file, so anyone can check that nothing was edited afterwards. One function decides the overall status, and "compliant" is printed only for a true pass.

## What the compliance package contains

- **COMPLIANCE_SUMMARY.pdf** gives the overview, with every selected regulation, its results and what was not checked.
- **regulatory_checks.json** has every rule result per file, with its evidence.
- **approval_chain.json** records who approved the plan and each file, and when.
- **decisions.json** records every decision made along the way.
- **traceability.md** shows which requirement led to which file.
- **audit_trail.jsonl** holds every event, hash-chained, so edits after the fact show.
- **manifest.json** lists the hash of every file in the package.
- **A DPIA draft**, a data protection impact assessment drafted from the project, with the parts only a person can answer marked.

## Compliance harness vs agent harness vs security scanner

| | Agent harness | Security scanner | Compliance harness |
|---|---|---|---|
| Main job | Runs the AI model and its tools | Finds issues in finished code | Governs what gets built and proves it |
| When it acts | During generation | After code exists | Before, during and after |
| Rules shape the plan | No | No | Yes |
| Human approval | Optional | No | Plan always, files by choice, security-sensitive always |
| Unchecked work | Often reported as done | Not in scope | Shown as not evaluated, never as a pass |
| Audit evidence | Logs | Findings report | Hash-chained record from requirement to delivery |

## Regulations as code

OrchideAI writes both the plan (every endpoint, the database schema and the rest of the design) and each regulation's requirements as rules in code (compliance as code), and runs them against every file, with every pass pointing to the file and line that satisfies it. Today that covers UAE PDPL, the SAMA Cyber Security Framework, Saudi NCA ECC (ECC-2:2024) and ISO/IEC 27001:2022, plus a GCC baseline that is always on.

## What a compliance harness does not do

- **It is not a certification.** Checks are an automated interpretation of the cited rules, and the audit opinion stays with people.
- **Per-file rule results are recorded, not used to reject files.** The review step rejects unfinished code, and the overall status cannot read as compliant while a rule fails.
- **Rules only pass where a detector exists** for the project's language. Everything else is honestly marked not evaluated.
- **Organisational rules can't be proven from code**, such as staff training or a written retention policy. They stay not evaluated or go to a person.
- **The DPIA is a draft.** The marked sections have to be completed by someone who knows the processing.

## FAQ

**Is a compliance harness the same as harness engineering?** It is harness engineering, done compliance first. Harness engineering builds the system that makes an AI model write code reliably. A compliance harness builds that system around the rules from the start, so it also shapes the plan with them, requires evidence for every pass, sends the decisions that matter to a person, and keeps an audit trail that can be verified.

**Does a compliance harness replace an auditor?** No. It produces the evidence an auditor needs, from requirement to delivered file, but the audit opinion stays with people.

**Which regulations does OrchideAI's compliance harness cover?** UAE PDPL, the SAMA Cyber Security Framework, Saudi NCA ECC (ECC-2:2024) and ISO/IEC 27001:2022, with a GCC baseline always on. Each regulation's requirements are written as rules in code that run against every file.
