# ADR-0001: Installable Typer CLI (`oscal-cac`) in a src-layout package

## Status
Accepted (retrospective, inferred 2026-12-16)

## Context
The project describes itself as "a CLI that treats OSCAL as compliance-as-code" with five commands.

## Decision
Ship one Python package, `oscal_cac` under `src/`, built with hatchling and exposed as the console script `oscal-cac = oscal_cac.cli:main` (also runnable as `python -m oscal_cac.cli`). `cli.py` uses Typer for commands (`explain`, `suggest-remediation`, `review-diff`, `list-controls`, `show-control`) and Rich for Markdown rendering and spinners; LLM commands accept `--raw` to print plain text. Python >= 3.10; version 0.1.0, "Development Status :: 3 - Alpha".

## Consequences
**Positive**
- Standard install (`pip install -e .`) and a single entry point.
- Rich Markdown output reads well in a terminal; `--raw` and `-o` keep output scriptable.

**Negative**
- Shell completion is disabled (`add_completion=False`).
- Project URLs in `pyproject.toml` and the README clone URL are placeholders (`yourusername`, `<your-username>`) (A-010).

## Alternatives considered
- Click or argparse directly: not evidenced.

## Evidence
- `pyproject.toml` ([project.scripts], [tool.hatch...])
- `src/oscal_cac/cli.py`, `src/oscal_cac/__init__.py`
- `README.md`, `QUICKSTART.md` (command tables)
