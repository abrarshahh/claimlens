# ClaimLens

## What It Is

ClaimLens is a multi-tenant AI insurance claims triage and intelligence platform. It ingests claim documents, evidence, and audio, extracts and redacts sensitive fields, retrieves relevant policy clauses, scores fraud and severity with ML models, and produces grounded, citation-backed triage summaries for human adjusters.

## Architecture

> Placeholder — architecture diagram and service interaction details will be added as services are implemented.

The repository is organized as a `uv` workspace containing:
- `services/claims_api` — FastAPI API gateway, auth, tenants, uploads, audit, and MCP server
- `services/ingestion` — OCR, speech-to-text, PII redaction, chunking, and embedding pipeline
- `services/agent` — LangGraph triage workflow, retrieval, and guardrails
- `services/ml_scoring` — Fraud and severity model serving
- `services/metering` — Usage events and billing integration
- `libs/claimlens_common` — Shared events, logging, tracing, tenancy, and idempotency helpers
- `libs/claimlens_providers` — Config-swappable adapters for LLM, OCR, speech, storage, and embeddings

## How to Run

### Prerequisites
- Python 3.12+
- [`uv`](https://docs.astral.sh/uv/)
- Docker & Docker Compose

### Local Setup

```bash
cp .env.example .env
uv sync --all-packages
docker compose up -d
```

### Quality Checks & Tests

```bash
uv run ruff check .
uv run ruff format --check .
uv run mypy libs services
uv run pytest
```

## Evaluation Numbers

> Empty — evaluation harness metrics will be populated in Phase 4 (see [docs/scoreboard.md](docs/scoreboard.md)).

## Known Limitations

- Services and ML pipelines are currently scaffolding only (Phase 0).
- Local Docker Compose ports (`5432` and `6379`) assume no conflicting local Postgres or Redis services on the host.
- Evaluation datasets and CI eval gates are not yet populated.
