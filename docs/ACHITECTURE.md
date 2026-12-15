# System Architecture

## 1. High-Level Components

```mermaid
flowchart TD
    subgraph Client["Next.js Web App"]
        UI["Auth, Upload, Document Table"]
        CHAT["Chat UI + SSE Client"]
        PDF["PDF Viewer with Page Jump"]
        ADM["Admin Gaps & Usage"]
    end

    subgraph API["FastAPI Core API"]
        MW["Auth + RBAC + Request ID + Rate Limit"]
        DOC["Documents Router"]
        RAG["Chat Router (SSE)"]
        GOV["Admin Router"]
    end

    subgraph Worker["ARQ Background Worker"]
        PARSE["PyMuPDF Page Parser"]
        CHUNK["Chunker (600 tok, 15% overlap)"]
        EMB["Embedding Batcher"]
    end

    DB[("PostgreSQL 16 + pgvector + RLS")]
    Redis[("Redis 7")]
    Obj[("S3 / R2 Bucket")]
    AI["LLM + Embedding Provider"]

    Client --> API
    API --> DB
    API --> Redis
    API --> Obj
    API --> AI
    Redis --> Worker
    Worker --> Obj
    Worker --> DB
    Worker --> AI
```

## 2. Monorepo Layout

```text
qorv/
├── apps/
│   ├── api/
│   │   ├── app/
│   │   │   ├── api/v1/routers/
│   │   │   ├── core/
│   │   │   ├── db/
│   │   │   ├── models/
│   │   │   ├── schemas/
│   │   │   ├── services/
│   │   │   ├── workers/
│   │   │   └── main.py
│   │   ├── alembic/
│   │   ├── tests/
│   │   └── pyproject.toml
│   └── web/
│       ├── src/app/
│       ├── src/components/
│       ├── src/lib/
│       └── package.json
├── packages/
│   └── shared-types/
├── docker-compose.yml
└── pnpm-workspace.yaml
```

## 3. Request Boundaries

### Synchronous Requests (FastAPI)
- Auth registration, login, refresh, logout.
- Presigned upload URL generation.
- Upload confirmation and queue enqueue.
- Chat query embedding, hybrid search, SSE stream initiation.
- Admin list endpoints.

### Asynchronous Jobs (ARQ Worker)
- Object storage download.
- PDF text extraction with page numbers.
- Chunking and token counting.
- Batch embedding generation.
- Transactional replacement of chunks for a document.
- Document status updates.

## 4. Security Boundaries

1. JWT verification middleware extracts `user_id`, `org_id`, and `role`.
2. Database session dependency opens a transaction and executes `SELECT set_config('app.current_org_id', :org_id, true);`.
3. PostgreSQL RLS blocks cross-tenant reads and writes even if application filtering is bypassed.
4. Object storage keys are strictly prefixed with `orgs/{org_id}/docs/{document_id}.pdf`.

## 5. Required Environment Variables

See root `.env.example` for exact keys. Production deployments must inject:
- `DATABASE_URL`
- `REDIS_URL`
- `JWT_SECRET`
- `S3_ENDPOINT_URL`, `S3_BUCKET_NAME`, `S3_ACCESS_KEY_ID`, `S3_SECRET_ACCESS_KEY`
- `AI_API_KEY`, `EMBEDDING_MODEL`, `CHAT_MODEL`