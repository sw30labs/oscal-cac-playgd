# ADR-0006: Diff review as a one-node LangGraph graph comparing whole documents

## Status
Accepted (retrospective, inferred 2026-12-16)

## Context
`review-diff` should produce a PR-style review of a change to an OSCAL file, with CI use in mind (README: "Write to file for CI/GitHub Actions").

## Decision
`diff_review/graph.py` compiles a `StateGraph` with one node (`START -> diff_review -> END`) over a `DiffState` of `path_before`, `path_after`, `review_markdown`. The node pretty-prints both JSON files in full (each cut at 30,000 characters) and asks the model for Summary, Controls Affected, Risk Assessment and Recommendations in Markdown; the model works out the differences itself. `-o` writes the review to a file. The graph docstring lists intended extensions: schema validation, semantic diffing, multi-pass analysis, tool-augmented review.

## Consequences
**Positive**
- A graph is in place for those extensions without changing the CLI.
- Output is ready to paste as a PR comment.

**Negative**
- No structural diff is computed, so the review depends on the model spotting changes; truncation can hide them (A-008, A-011).
- LangGraph adds a dependency for what is currently one function call.
- The GitHub Action that would post reviews is a roadmap item, not built.

## Alternatives considered
- Computing a JSON diff first and sending only the delta: not evidenced ("Semantic diffing" is listed as a future node).

## Evidence
- `src/oscal_cac/diff_review/graph.py`, `node.py`, `__init__.py`
- `src/oscal_cac/cli.py` (review_diff)
- `README.md` (Command 3; Roadmap)
