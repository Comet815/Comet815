# Comet815

> Qinghai · Qingbei Deer Studio · Shipping AI on-prem: local deployment, review verification, production pipelines

[中文](README.md) · **English**

I do one kind of work: put AI into other people's machines — and prove it did the job right.

Not API demos. Models, hardware, process, and an evidence chain, put together into something deliverable.

---

## Now

- Enterprise mentor at a public undergraduate university
- Teams I led won first prize at the 8th College Students' Ecological Civilization Construction Creative Works Competition (Dec 6, 2026) and a provincial first prize at the National Undergraduate Electronic Design Competition; now preparing a team for the national e-commerce innovation, creativity and entrepreneurship challenge, aiming for the national competition
- Local model deployment runs on Mac mini and Windows / Linux Mini PCs (N100 / 8845HS and similar) — it only counts if it actually runs

---

## Open-source projects

### [AuditX Court](https://github.com/Comet815/auditx-court) · The Courtroom

[![CI](https://github.com/Comet815/auditx-court/actions/workflows/ci.yml/badge.svg)](https://github.com/Comet815/auditx-court/actions/workflows/ci.yml)

**A "small-claims court" for code review: a repository goes in, a verdict comes out.**

It does not hunt for bugs itself — it seats three models from different vendors over the same
code, has each file findings independently, then cross-examines them block by block. The verdict
keeps only sustained items, each with file, line numbers, evidence, and reasoning; the whole
chain can be sealed into a signed ledger and re-checked by an independent verifier.
Fully calibrated on PyGoat (247 findings → 204 sustained after cross-examination),
with the process and the failures recorded in the repo.

`Python` `Multi-model adversarial review` `Cross-examination` `Evidence chains`

![AuditX Court architecture](docs/arch-court.png)

### [AuditX Verifier](https://github.com/Comet815/auditx-verifier) · The Independent Verifier

[![CI](https://github.com/Comet815/auditx-verifier/actions/workflows/ci.yml/badge.svg)](https://github.com/Comet815/auditx-verifier/actions/workflows/ci.yml)

**Don't trust me. Verify it yourself.**

An independent verifier for append-only review ledgers: hash chain + per-event Ed25519 signatures + a manifest of reviewed files + evidence text checks.
A client double-clicks one HTML file and the browser re-computes everything locally — no network, no Python install.

`Python` `JavaScript` `Cryptography` `Zero dependencies`

![AuditX Verifier architecture](docs/arch-verifier.png)

**[▶ Live demo](https://comet815.github.io/auditx-verifier/)** — open it and verify: green is the original ledger, red is the same ledger with one word changed.

**Where it fits:**

- Software acceptance for organizations: the deliverable is not a Word doc, but a ledger anyone can re-compute
- Code review: defects, remediation conditions, and conclusions are all on the record — changes can be caught
- Deliverables that need to stand up externally: who reviewed it, which version, and whether it was altered can all be verified

![The Courtroom](docs/auditx.png)

### [AuditX OCR Bridge](https://github.com/Comet815/auditx-ocr-bridge) · The Review Adapter

[![CI](https://github.com/Comet815/auditx-ocr-bridge/actions/workflows/ci.yml/badge.svg)](https://github.com/Comet815/auditx-ocr-bridge/actions/workflows/ci.yml)

Wires the output of the open-source reviewer [open-code-review](https://github.com/alibaba/open-code-review)
into the same ledger. It fixes three practical problems — line numbers drifting after chunking,
cross-chunk references misreported as "not imported", and the same defect counted twice.
All three diff modes (`--commit` / `--from` / `--to`) have been verified against real models in a
full matrix; the report is filed upstream as
[issue #2556](https://github.com/alibaba/open-code-review/issues/2556).

`Python` `Code review` `Line-number mapping`

![AuditX OCR Bridge architecture](docs/arch-bridge.png)

### [Skills](https://github.com/Comet815/skills) · Working Methods and Skills

How the day-to-day work is done, written up as reusable skills: clarifying requirements at the
intake, verifying live claims, keeping self-checks and independent verification separate, and
counting every number that goes into a ledger. Nine skills plus a bilingual methodology
(English / 中文), MIT.

`Agent Skills` `Workflow` `Bilingual`

![Skills — how we work](docs/arch-skills.png)

### [Hummingbird](https://github.com/Comet815/hummingbird)

**Spend on judgment where it's expensive; spend on execution where it's cheap.**

A one-person AI production pipeline: standards set in the cloud, work done locally, machine gates, and a different role for final review.
Code is not public. The method is.

📄 **[Full method → METHOD.md](https://github.com/Comet815/hummingbird/blob/main/METHOD.md)**

![Hummingbird architecture](docs/arch-hummingbird.png)

`Method` `LLM Pipeline` `Cost Engineering`

Measured: local writer 26.8 tok/s, gate tests 11/11 passed on the first run, cloud cost a few cents per run.

---

## What I'm doing

- Local model deployment (on Mac mini and Windows / Linux Mini PCs — it only counts if it actually runs)
- Local AI deployment for Windows industrial-control and embedded environments
- Software acceptance and code review for organizations, with verifiable reports
- Digitizing review workflows: turning paper / Word-based reviews into independently re-computable evidence chains

## How to work together

**Two kinds of engagements:**

1. **Local model deployment** — on Mac mini and Windows / Linux Mini PCs; it only counts if it actually runs
2. **Software acceptance and code review** — verifiable reports, not just a Word doc

**Process:**

1. Talk through requirements and the machine environment
2. Agree on acceptance criteria before work starts
3. Deploy / review locally, with a trace of the process
4. Deliver the report plus an independently verifiable ledger the client can re-compute

Timeline and pricing depend on the project — talk through the requirements first.

## Tech stack

Python · JavaScript · Ed25519 · JSONL hash chains · llama.cpp / local inference · Windows industrial environments

## Also available for development

JavaScript · PHP · Web development

---

## Contact

- Email: joe09598375@gmail.com
- WeChat: tk1264

---

*Qingbei Deer · Qinghai*
