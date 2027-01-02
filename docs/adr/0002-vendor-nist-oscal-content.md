# ADR-0002: Use NIST `usnistgov/oscal-content` as the source of truth, vendored under `data/oscal-content`

## Status
Accepted (retrospective, inferred 2026-12-16)

## Context
The README promises "real NIST OSCAL JSON as the source of truth"; the code needs the SP 800-53 Rev 5 catalog on disk.

## Decision
`config.py` points at `data/oscal-content/nist.gov/SP800-53/rev5/json/NIST_SP-800-53_rev5_catalog.json`. At d840add the NIST repository's files (examples, nist.gov catalogs and baselines for SP 800-53 rev4/rev5, SP 800-171, SP 800-218, CSF 2.0, in JSON/XML/YAML, plus its `src/` and `.github/`) are committed as ordinary files: 206 of the 229 tracked files and about 115 MB, added in the initial commit 35afc39. At the same time `.gitmodules` declares `data/oscal-content` as a submodule of `https://github.com/usnistgov/oscal-content.git`, and the README, QUICKSTART and CLI error messages tell users to `git submodule add` it. The vendored catalog's metadata says SP 800-53 Rev 5.2.0, OSCAL 1.1.3, last modified 2025-08-26.

## Consequences
**Positive**
- Works straight after clone; no network or submodule step is actually needed.
- Content is fixed, so control lookups are reproducible.

**Negative**
- The repo is about 115 MB, almost all third-party data, and the vendored snapshot has no recorded upstream commit (A-002).
- Docs and code disagree with the tree: they describe a submodule that is not one; following the README's `git submodule add` on a clone would fail because the path already exists (A-001).
- NIST's own `.github/workflows` are carried along (they do not run from a subdirectory).

## Alternatives considered
- A real git submodule: declared in `.gitmodules` and documented, but not what is in the tree.
- Downloading the catalog at runtime: not evidenced.

## Evidence
- `src/oscal_cac/config.py`
- `.gitmodules`; `git ls-tree -r HEAD` (no gitlink entries)
- `README.md` (Setup; Project Structure); `QUICKSTART.md`; `src/oscal_cac/cli.py` (error messages)
- `data/oscal-content/README.md`; catalog `metadata` block
- Commit 35afc39
