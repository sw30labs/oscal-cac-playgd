# ADR-0003: SP 800-53 Rev 5 as the only catalog, read from JSON on each call

## Status
Accepted (retrospective, inferred 2026-12-16)

## Context
Control lookup (`list-controls`, `show-control`, `suggest-remediation`) needs one catalog and one serialization.

## Decision
`loader.py` reads only JSON (`json.load`), only the 800-53 Rev 5 catalog, and walks `groups -> controls -> controls` (base controls plus one level of enhancements). Control ids are matched case-insensitively; the family filter is a prefix match on the group id. Prose is collected recursively from `parts`. The catalog is loaded from disk on every call; nothing is cached. `explain` and `review-diff` also accept JSON files only. The vendored catalog has 20 families, 324 base controls and 872 enhancements, which matches QUICKSTART's "1000+ controls".

## Consequences
**Positive**
- Small, dependency-free loader that is easy to follow.

**Negative**
- XML and YAML OSCAL files (also vendored) cannot be used.
- Other catalogs (rev4, SP 800-171, CSF) and baselines are on disk but unused; profiles are not resolved.
- A one-letter family filter matches several families (e.g. `a` matches ac, at, au) (A-007).
- Re-reading a multi-MB catalog per command; acceptable for a CLI but noted (A-006).

## Alternatives considered
- Multi-catalog or profile resolution: not evidenced; 'Integration with oscal-cli/compliance-trestle' is on the roadmap.

## Evidence
- `src/oscal_cac/loader.py`, `src/oscal_cac/config.py`
- `QUICKSTART.md`
- Vendored catalog structure (counted from the JSON)
