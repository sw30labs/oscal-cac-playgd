# Assumptions register

Assumptions made while writing the retrospective ADRs in [adr/](adr/README.md) on 2026-12-16. Every entry is open until Pedro confirms or refutes it.

| ID | Assumption | Why it was needed | Evidence / source | How to verify | Confidence | Status |
|---|---|---|---|---|---|---|
| A-001 | `data/oscal-content` was meant to be a git submodule (per `.gitmodules`, README, QUICKSTART and CLI messages) but the files were committed directly, probably by accident. | ADR-0002; tree and docs disagree, intent unknown. | `.gitmodules`; `git ls-tree -r HEAD` (no gitlink); commit 35afc39 | Ask Pedro: keep vendored (and fix docs/.gitmodules) or convert to a real submodule. | medium | open |
| A-002 | The vendored snapshot corresponds to an upstream oscal-content commit from around late 2025 (catalog last-modified 2025-08-26, Rev 5.2.0, OSCAL 1.1.3). | ADR-0002; no upstream SHA is recorded. | Catalog metadata; commit 35afc39 date 2025-12-09 | Compare file hashes with usnistgov/oscal-content history. | medium | open |
| A-003 | The intended license is Apache-2.0; `license = "MIT"` and the MIT classifier in pyproject are leftovers. | ADR-0009. | `LICENSE`; `README.md`; `pyproject.toml` | Ask Pedro. | medium | open |
| A-004 | `gpt-4o-mini` was chosen as default for low cost. | ADR-0004 rationale not stated. | `src/oscal_cac/config.py`; `.env.example` | Ask Pedro. | low | open |
| A-005 | The demo samples are illustrative, not schema-valid OSCAL: their import `href`s do not resolve in the repo and statements use `description`. | ADR-0007. | `data/samples/demo-ssp.json`, `demo-profile.json`, `ssp-*.json` | Validate with oscal-cli or compliance-trestle against OSCAL 1.1 schemas. | medium | open |
| A-006 | Reloading the catalog on every call is acceptable because each CLI invocation does at most one lookup. | ADR-0003. | `src/oscal_cac/loader.py` | Ask Pedro / time `list-controls`. | medium | open |
| A-007 | Prefix matching for `--family` is intended (so `a` lists ac, at and au). | ADR-0003. | `src/oscal_cac/loader.py` (list_controls) | Ask Pedro. | low | open |
| A-008 | Silent truncation at 50,000 (explain) and 30,000 (review-diff) characters per document is an accepted limit for a playground. | ADR-0005/0006. | `explain.py`; `diff_review/node.py` | Ask Pedro whether large SSPs should warn or fail. | medium | open |
| A-009 | CI has not run on `main` (only on the VulnOps branch); the reason is unknown (Actions may have been disabled when d840add was pushed). | ADR-0008. | `gh run list -R sw30labs/oscal-cac-playgd` (2 runs, both on vulnops/pin-20261104) | Check the repo's Actions settings/history. | medium | open |
| A-010 | Placeholder URLs (`yourusername`, `<your-username>`) in pyproject and README are leftovers to replace with `sw30labs/oscal-cac-playgd`. | ADR-0001. | `pyproject.toml` ([project.urls]); `README.md` (Setup) | Ask Pedro. | high | open |
| A-011 | Whole-document comparison (no computed diff) was chosen for simplicity, with semantic diffing deferred to a later graph node. | ADR-0006 rationale inferred from the graph docstring. | `diff_review/graph.py` docstring | Ask Pedro. | medium | open |
| A-012 | Dependencies are intentionally floor-only (`>=`); open VulnOps PR #1 would pin them. | ADR-0004. | `pyproject.toml`; PR #1 (vulnops/pin-20261104) | Ask Pedro whether to merge or close PR #1. | high | open |
