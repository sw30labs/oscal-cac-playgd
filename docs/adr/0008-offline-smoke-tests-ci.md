# ADR-0008: Offline CLI smoke tests and a minimal GitHub Actions CI

## Status
Accepted (retrospective, inferred 2026-12-16)

## Context
The initial commit had no tests; commit d840add added CI and smoke tests.

## Decision
`tests/test_cli_smoke.py` uses Typer's `CliRunner` for three tests: `--help` text, `list-controls` with `list_controls` monkeypatched (no catalog read), and `explain` on a missing file (exit 1). None call an LLM. `.github/workflows/ci.yml` runs on every push and pull request on ubuntu-latest with Python 3.11, installs `.[dev]`, runs `ruff check tests` and `pytest -q`, with a dummy `OPENAI_API_KEY=test-key`.

## Consequences
**Positive**
- Fast, free, deterministic tests that guard the CLI wiring.
- CI needs no secrets.

**Negative**
- No coverage of the loader, pointer navigation, prompts or the graph; `ruff` runs on `tests/` only, not `src/`.
- Dev extras declare `pytest-asyncio` and `mypy`, but there are no async tests and mypy is not run.
- GitHub shows CI runs only on `vulnops/pin-20261104` (cd76d25, success), none on `main` (A-009).

## Alternatives considered
- Live LLM tests: not evidenced.

## Evidence
- `tests/test_cli_smoke.py`
- `.github/workflows/ci.yml`
- `pyproject.toml` ([project.optional-dependencies], [tool.ruff], [tool.mypy])
- Commit d840add; `gh run list` output
