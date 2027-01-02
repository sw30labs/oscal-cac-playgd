# ADR-0007: Hand-written demo OSCAL samples for trying the commands

## Status
Accepted (retrospective, inferred 2026-12-16)

## Context
Users need small files to run `explain` and `review-diff` on without real system data.

## Decision
`data/samples/` holds four hand-written JSON files: `demo-ssp.json` (moderate demo cloud app with three implemented requirements), `demo-profile.json` (a 114-control demo baseline with two parameter settings), and `ssp-before.json`/`ssp-after.json` (a version 1 to 2 change that adds ac-3 and au-2, raises sensitivity from low to moderate and rewrites ac-2). The README and QUICKSTART use them in examples.

## Consequences
**Positive**
- Commands can be demonstrated offline from secrets and real SSPs.
- The before/after pair exercises a meaningful risk change.

**Negative**
- The samples' `href`s do not resolve inside the repo: `demo-ssp.json` imports `../profiles/demo-profile.json` (no such folder) and `demo-profile.json` imports `../../oscal-content/...`, which from `data/samples/` points outside `data/` (A-005).
- Statements use a `description` field; whether the files validate against OSCAL 1.1 schemas is unverified (A-005).

## Alternatives considered
- Using NIST's own example SSPs (vendored under `data/oscal-content/examples/ssp`): available but not used in the docs.

## Evidence
- `data/samples/*.json`
- `README.md`, `QUICKSTART.md` (examples)
