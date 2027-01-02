# Architecture Decision Records

Retrospective ADRs for oscal-cac-playground, written on 2026-12-16 from a full read of `main` at d840add (all source, tests, CI, pyproject, README, QUICKSTART, samples, ignore/env files) and its three commits. The vendored NIST content under `data/oscal-content/` (about 115 MB of third-party JSON/XML/YAML) was reviewed by structure and metadata only.

Decisions were inferred from code and commits. Where a reason is inferred rather than stated, it is labelled and logged in [../assumptions.md](../assumptions.md).

Format: Title; Status; Context; Decision; Consequences (positive/negative); Alternatives considered; Evidence.

| ADR | Title | Status |
|---|---|---|
| [0001](0001-typer-cli-src-layout.md) | Installable Typer CLI (`oscal-cac`) in a src-layout package | Accepted (retrospective, inferred 2026-12-16) |
| [0002](0002-vendor-nist-oscal-content.md) | Use NIST `usnistgov/oscal-content` as the source of truth, vendored under `data/oscal-content` | Accepted (retrospective, inferred 2026-12-16) |
| [0003](0003-sp800-53-rev5-json-only.md) | SP 800-53 Rev 5 as the only catalog, read from JSON on each call | Accepted (retrospective, inferred 2026-12-16) |
| [0004](0004-openai-via-langchain.md) | OpenAI chat models through LangChain, default `gpt-4o-mini`, temperature 0 | Accepted (retrospective, inferred 2026-12-16) |
| [0005](0005-prompt-only-explain-and-remediation.md) | Explain and remediation as single grounded prompts, with size caps | Accepted (retrospective, inferred 2026-12-16) |
| [0006](0006-single-node-langgraph-diff-review.md) | Diff review as a one-node LangGraph graph comparing whole documents | Accepted (retrospective, inferred 2026-12-16) |
| [0007](0007-hand-written-demo-samples.md) | Hand-written demo OSCAL samples for trying the commands | Accepted (retrospective, inferred 2026-12-16) |
| [0008](0008-offline-smoke-tests-ci.md) | Offline CLI smoke tests and a minimal GitHub Actions CI | Accepted (retrospective, inferred 2026-12-16) |
| [0009](0009-apache-2-license.md) | Apache-2.0 license (with an MIT leftover in pyproject) | Accepted (retrospective, inferred 2026-12-16) |
