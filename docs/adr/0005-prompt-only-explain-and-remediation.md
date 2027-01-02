# ADR-0005: Explain and remediation as single grounded prompts, with size caps

## Status
Accepted (retrospective, inferred 2026-12-16)

## Context
`explain` and `suggest-remediation` turn OSCAL content into prose for a security engineer.

## Decision
`explain` loads a JSON file, optionally narrows it with a simple slash-separated pointer ("Not full RFC 6901, but good enough for a playground"; list indexes allowed; returns a message if the pointer does not resolve), pretty-prints the fragment, truncates it to 50,000 characters and asks the model to explain it. `suggest-remediation` looks the control up in the catalog first (returning a not-found message without calling the LLM), passes id, family, title and prose plus optional user context, and asks for a remediation narrative and a draft SSP `implemented-requirements` JSON snippet with a `{{uuid}}` placeholder.

## Consequences
**Positive**
- Remediation is grounded in the official control text rather than model memory.
- No LLM call is made for unknown controls or bad pointers.

**Negative**
- Truncation is silent apart from a `[truncated]` marker inside the prompt; large documents are explained partially (A-008).
- Generated snippets are not validated against the OSCAL schema (schema validation is a roadmap item).

## Alternatives considered
- Full RFC 6901 pointers: explicitly deferred in the docstring.

## Evidence
- `src/oscal_cac/explain.py`, `src/oscal_cac/remediation.py`
- `README.md` (Commands 1-2; Roadmap)
