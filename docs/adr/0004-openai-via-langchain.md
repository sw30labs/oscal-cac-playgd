# ADR-0004: OpenAI chat models through LangChain, default `gpt-4o-mini`, temperature 0

## Status
Accepted (retrospective, inferred 2026-12-16)

## Context
Three commands need an LLM.

## Decision
Each LLM module builds `langchain_openai.ChatOpenAI(model=OPENAI_MODEL, temperature=0)` with prompts as `ChatPromptTemplate`s. `config.py` loads `.env` via python-dotenv; `OPENAI_API_KEY` is required and `OPENAI_MODEL` defaults to `gpt-4o-mini`. `.env` is gitignored; `.env.example` holds placeholders. Dependencies also include `langchain-community` and `langgraph`.

## Consequences
**Positive**
- Swapping the OpenAI model is one environment variable.
- Temperature 0 makes outputs as repeatable as the provider allows.

**Negative**
- OpenAI only; multi-provider support (Azure OpenAI, Anthropic, Ollama) is a roadmap item.
- `_get_llm()` is duplicated in three modules.
- `langchain-community` is declared but not imported anywhere in `src/`.
- Why `gpt-4o-mini` is the default is not stated (A-004).

## Alternatives considered
- Direct OpenAI SDK calls: not evidenced.

## Evidence
- `src/oscal_cac/config.py`, `explain.py`, `remediation.py`, `diff_review/node.py`
- `pyproject.toml` (dependencies)
- `.env.example`, `.gitignore`
- `README.md` (Environment Variables; Roadmap)
