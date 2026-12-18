# CLAUDE.md

## Project

Based on the Jam with AI "Production Agentic RAG" course (arXiv Paper Curator), extended into a production RAG system.
Goals: vector database, semantic search, BM25 keyword search, hybrid search with RRF, MMR, retrieval and RAG evaluation, a grounded chatbot with citations, a FastAPI API, and production hardening.
The roadmap is in `Plan.md`.

## Stack

- Python 3.12+, managed with `uv`; services run with Docker Compose (`compose.yml`)
- FastAPI (`src/main.py`, routers in `src/routers/`), port 8000
- PostgreSQL 16 for paper metadata; OpenSearch 2.19 for BM25, vector and hybrid (RRF) search
- Airflow 3.0 for ingestion DAGs (`airflow/`); Docling for PDF parsing
- Jina AI embeddings (`src/services/embeddings/`), Redis cache, Langfuse tracing
- LangGraph agentic RAG (`src/services/agents/`)
- Config: `src/config.py`, values loaded from `.env`

## Commands

```bash
uv sync                          # install dependencies (make setup)
docker compose up --build -d     # start services (make start)
docker compose ps / logs         # status and logs (make status / make logs)
uv run pytest                    # tests (make test)
uv run ruff format               # format (make format)
uv run ruff check --fix && uv run mypy src/   # lint and type check (make lint)
curl http://localhost:8000/api/v1/health      # API health check
```

Note: `make health` checks `/health` and Ollama, which are out of date for this project. Use `/api/v1/health` instead.

## Decisions

- **LLM:** use Groq as the primary provider and Gemini as the fallback, both behind one provider-agnostic wrapper on the OpenAI-compatible API. Do not use Ollama. Retry with exponential backoff on 429 errors before falling back.
- **Order:** build evaluation (retrieval and RAG metrics) before the chatbot.

## Rules

- Never commit secrets. `.env` stays git-ignored. When you add or rename a setting, update `.env.example` with a placeholder value.
- For anything the course does not cover (such as MMR and evaluation), explain the design briefly before writing code.
- Use one branch per task. Make small commits with clear messages.
- Ask before running anything that deletes data (for example `docker compose down -v`, `make clean`, or dropping indexes or tables) or installs system-wide software.
