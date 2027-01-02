# ADR-0009: Apache-2.0 license (with an MIT leftover in pyproject)

## Status
Accepted (retrospective, inferred 2026-12-16)

## Context
The repo needs a license compatible with redistributing NIST content and its own code.

## Decision
`LICENSE` is the Apache License 2.0 text, the README badge and header say Apache 2.0, and GitHub detects Apache-2.0. `pyproject.toml`, however, says `license = "MIT"` and lists the "OSI Approved :: MIT License" classifier; authors are "OSCAL CaC Playground Contributors".

## Consequences
**Positive**
- Apache-2.0 has an explicit patent grant.

**Negative**
- Package metadata contradicts the LICENSE file, so a built wheel would advertise MIT (A-003).

## Alternatives considered
- MIT: present in pyproject, apparently a leftover (inferred).

## Evidence
- `LICENSE`, `README.md` (badge, header)
- `pyproject.toml` ([project] license, classifiers)
- GitHub API `license.spdx_id = Apache-2.0`
