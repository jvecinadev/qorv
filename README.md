# Qorv

Private, grounded document Q&A for teams. Upload company PDFs, ask questions in plain language, and receive streamed answers with deterministic page-level citations.

## Problem

Company knowledge is scattered across PDFs. Keyword search misses meaning, public AI tools risk leaking internal data, and generic AI answers invent policies. Teams need a private workspace that answers only from approved documents and proves where every answer came from.

## Architecture

```mermaid
flowchart LR
    Web["Next.js Web App"] --> API["FastAPI Core API"]
    API --> DB[("PostgreSQL 16 + pgvector\n(RLS Enabled)")]
    API --> Redis[("Redis 7\nQueue + Rate Limit")]
    API --> Obj[("S3 / R2 Object Storage")]
    Redis --> Worker["ARQ Background Worker"]
    Worker --> Obj
    Worker --> DB
    API --> AI["Embedding + LLM Provider"]
    Worker --> AI
```

## Core Capabilities (V1 Locked Scope)

- Multi-tenant organizations with PostgreSQL Row-Level Security (RLS)
- JWT authentication with short-lived access tokens and rotating hashed refresh tokens
- Role-Based Access Control (`OWNER`, `ADMIN`, `MEMBER`)
- Direct presigned PDF uploads with SHA-256 deduplication
- Asynchronous ingestion pipeline (parse, page-aware chunking, batch embeddings)
- Hybrid retrieval (pgvector HNSW + Postgres full-text search merged via RRF)
- Server-Sent Events (SSE) streaming chat with strict grounding and refusal on missing context
- Clickable page citations linked to the original PDF page
- Admin Knowledge Gap dashboard for unanswered questions
- Per-organization rate limiting and token usage accounting

## Explicitly Out of Scope for V1

- Mobile applications
- DOCX, XLSX, TXT, or URL scraping
- Billing or Stripe integration
- Third-party OAuth providers
- Slack or Teams integrations
- Advanced BI charts or exports

## Tech Stack

| Layer | Technology |
| :--- | :--- |
| Backend API | Python 3.12, FastAPI, SQLAlchemy 2.0, Alembic, Pydantic v2 |
| Async Worker | ARQ (Redis-backed asyncio queue) |
| Database | PostgreSQL 16 + `pgvector` + `pg_trgm` + Row-Level Security |
| Object Storage | S3-compatible bucket (Cloudflare R2 / AWS S3 / Supabase Storage) |
| Frontend | Next.js (App Router), TypeScript, Tailwind CSS |
| AI | Configurable embedding model (1536 dims) + LLM chat model |
| Observability | Structured JSON logs, request IDs, Sentry |

## Local Setup

### Prerequisites
- Docker and Docker Compose
- Python 3.12+
- Node.js 20+ and pnpm

### 1. Start Infrastructure
```bash
docker compose up -d
```

### 2. Configure Environment
```bash
cp .env.example apps/api/.env
cp .env.example apps/web/.env.local
```

### 3. Run Migrations
```bash
cd apps/api
alembic upgrade head
```

### 4. Start API and Worker
```bash
cd apps/api
uvicorn app.main:app --reload --port 8000
arq app.workers.main.WorkerSettings
```

### 5. Start Web App
```bash
cd apps/web
pnpm install
pnpm dev
```

## Documentation Index

- [Scope Lock](docs/SCOPE.md)
- [Requirements](docs/REQUIREMENTS.md)
- [Architecture](docs/ARCHITECTURE.md)
- [Database Schema and RLS](docs/DATABASE.md)
- [API Specification](docs/API_SPEC.md)
- [AI Pipeline and Prompts](docs/AI_PIPELINE.md)
- [Architecture Decisions](docs/DECISIONS.md)
- [Linear Build Plan](docs/BUILD_PLAN.md)
- [Testing Strategy](docs/TESTING.md)