# Linear Build Plan

Rules:
1. Complete phases in order.
2. Do not start Phase N+1 until Phase N exit criteria are verified.
3. New feature ideas go to `docs/FUTURE.md`, not into the active build.

## Phase 1: Local Infrastructure and Repo Foundation
Tasks:
- Create monorepo folders: `apps/api`, `apps/web`, `packages/shared-types`, `docs`.
- Add `docker-compose.yml` with Postgres 16 (`pgvector` image) and Redis 7.
- Initialize FastAPI app with `/api/v1/health`.
- Add structured logging and request ID middleware.
- Add `.env.example` files and `.gitignore`.
Exit criteria:
- `docker compose up -d` starts database and Redis.
- `GET /api/v1/health` returns `{"status":"ok","database":"ok","redis":"ok"}`.

## Phase 2: Database Migrations and RLS Foundation
Tasks:
- Configure SQLAlchemy async engine and Alembic.
- Create migrations for all tables in `DATABASE.md`.
- Add extensions, indexes, and RLS policies.
- Add session dependency that executes `SELECT set_config('app.current_org_id', org_id, true);`.
Exit criteria:
- `alembic upgrade head` succeeds on a clean database.
- Integration test verifies a query without `app.current_org_id` returns zero rows.

## Phase 3: Authentication and RBAC
Tasks:
- Implement register, login, refresh, logout endpoints.
- Store refresh tokens hashed with SHA-256 and rotate on refresh.
- Implement `get_current_user` and `require_role` dependencies.
Exit criteria:
- Pytest verifies register -> login -> refresh -> protected route flow.
- A `MEMBER` token receives `403` on admin-only routes.

## Phase 4: Document Upload Flow
Tasks:
- Implement `POST /documents/upload-url` with PDF and size validation.
- Enforce SHA-256 deduplication per organization.
- Implement `POST /documents/confirm` to create `PENDING` row and enqueue ARQ job.
- Add `GET /documents` and `GET /documents/{id}` with signed view URL.
Exit criteria:
- Uploading a sample PDF creates a `PENDING` document.
- Re-uploading same file returns `409 Conflict`.

## Phase 5: Asynchronous Ingestion Worker
Tasks:
- Configure ARQ worker with Redis.
- Download PDF from storage, parse with PyMuPDF preserving page numbers.
- Implement chunker (600 target, 750 max, 90 overlap).
- Generate embeddings in batches of 64.
- Insert chunks inside a transaction after deleting prior chunks for the document.
- Update status `PROCESSING` -> `COMPLETED` or `FAILED` with retries.
Exit criteria:
- Confirming a 10-page PDF produces rows in `document_chunks` with accurate `page_number` and non-null `embedding`.
- Re-running worker job does not duplicate rows.

## Phase 6: Hybrid Retrieval and SSE Chat
Tasks:
- Implement vector search top 20 and keyword search top 20 scoped by org.
- Implement RRF merge (`k = 60`) and cutoff logic.
- Build prompt with strict context delimiters and refusal rule.
- Implement `POST /chat/stream` returning SSE events: `meta`, `token`, `citations`, `done`.
- Save messages and citations; log `usage_events` and `knowledge_gaps`.
Exit criteria:
- Asking a question from the PDF streams an answer with accurate page citations.
- Asking a question not in the PDF returns `"Not found in documents."` and upserts `knowledge_gaps`.

## Phase 7: Web App Auth and Document Management
Tasks:
- Initialize Next.js app with Tailwind.
- Build login and register screens storing access token in memory and refresh token securely.
- Build document upload flow using presigned URL.
- Build document table showing status and page count.
Exit criteria:
- User can register, log in, upload a PDF from browser, and watch status reach `COMPLETED`.

## Phase 8: Web Chat UI and PDF Citation Viewer
Tasks:
- Build chat interface consuming SSE stream token by token.
- Render citation chips under assistant messages.
- Build PDF viewer panel that opens signed document URL at the cited page.
- Persist conversation history view.
Exit criteria:
- Clicking a citation opens the PDF at the exact cited page.
- Refusal response renders clearly without citations.

## Phase 9: Admin Governance and Usage Controls
Tasks:
- Implement `GET /admin/gaps` and `GET /admin/usage`.
- Build Admin dashboard pages for Knowledge Gaps and Usage.
- Add per-org rate limiting in Redis (50 queries per day and 10 per minute for V1).
Exit criteria:
- Admin sees unanswered questions list updated after refusals.
- Exceeding rate limit returns `429` with `Retry-After`.

## Phase 10: Hardening, Evaluation, and Deployment
Tasks:
- Add Sentry and structured logs with request IDs.
- Add `scripts/eval_retrieval.py` and run golden Q&A set.
- Write pytest suite for auth, RLS isolation, deduplication, ingestion idempotency, and refusal.
- Deploy API and worker to Render or Fly.io; deploy web to Vercel; use managed Postgres, Redis, and R2/S3.
- Update `README.md` with architecture diagram, screenshots, and demo link.
Exit criteria:
- Eval passes Hit Rate at 5 >= 0.85 and Refusal Accuracy >= 0.90.
- Public staging demo completes full flow end to end.