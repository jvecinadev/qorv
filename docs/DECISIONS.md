# Architecture Decisions

All decisions below are locked for V1. Revisit only after V1 is deployed.

## ADR-001: Use FastAPI for Core API
- Decision: FastAPI with Python 3.12.
- Reason: Native async support for AI and SSE streaming, strong Pydantic validation, automatic OpenAPI generation.

## ADR-002: Use PostgreSQL + pgvector Instead of a Separate Vector Database
- Decision: Store embeddings in PostgreSQL using `pgvector`.
- Reason: Single database simplifies backups, transactions, and RLS tenant isolation. HNSW index provides sufficient performance for V1.

## ADR-003: Use Postgres Row-Level Security for Multi-Tenancy
- Decision: Enforce tenant isolation in the database with RLS and `set_config('app.current_org_id', ...)`.
- Reason: Prevents cross-tenant leaks even if an application query forgets a `WHERE org_id` clause.

## ADR-004: Use ARQ Instead of Celery
- Decision: ARQ for background ingestion jobs.
- Reason: Native asyncio integration, lighter setup, fewer dependencies than Celery while supporting retries and Redis queues.

## ADR-005: Direct Presigned Uploads Instead of Proxying Files Through FastAPI
- Decision: Web client uploads PDFs directly to S3-compatible storage using a presigned PUT URL.
- Reason: Avoids API memory spikes and request timeouts on large PDFs.

## ADR-006: Use SSE Instead of WebSockets for Streaming Chat
- Decision: Server-Sent Events for answer streaming.
- Reason: One-way server-to-client streaming is all V1 requires. SSE works cleanly through proxies and is simpler to test and deploy.

## ADR-007: Hybrid Retrieval with RRF Instead of Vector-Only Search
- Decision: Combine pgvector cosine search and Postgres full-text search using Reciprocal Rank Fusion.
- Reason: Exact terms such as policy codes and acronyms are often missed by embeddings alone. Hybrid retrieval improves reliability for internal documents.

## ADR-008: Manual JWT Auth Instead of External Auth Provider
- Decision: Implement access and refresh tokens inside FastAPI.
- Reason: Full control over session security, token hashing, and RBAC without external vendor lock-in.

## ADR-009: Refuse Instead of Guessing
- Decision: If retrieval confidence is below threshold, return `"Not found in documents."`
- Reason: In corporate knowledge management, a wrong answer is worse than no answer. Refusal also feeds the Admin Knowledge Gaps dashboard.