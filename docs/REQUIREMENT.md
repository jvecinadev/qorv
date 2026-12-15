# Software Requirements Specification (SRS)

## 1. Functional Requirements

### 1.1 Authentication and Sessions
- `FR-AUTH-01`: Users register with `email`, `password`, and `organization_name`. The first user of an organization receives role `OWNER`.
- `FR-AUTH-02`: Passwords must be hashed with `bcrypt` before storage. Minimum length 8 characters.
- `FR-AUTH-03`: Login returns a short-lived JWT access token (15 minutes) and a refresh token (7 days).
- `FR-AUTH-04`: Refresh tokens must be stored in the database as SHA-256 hashes with expiration and revocation flags.
- `FR-AUTH-05`: Refresh requests rotate the refresh token and revoke the previous token.

### 1.2 Multi-Tenancy and RBAC
- `FR-TEN-01`: Every tenant table contains a non-null `org_id` UUID column.
- `FR-TEN-02`: Every database transaction must execute `SELECT set_config('app.current_org_id', '<uuid>', true);`.
- `FR-TEN-03`: PostgreSQL Row-Level Security must enforce `org_id = current_setting('app.current_org_id', true)::uuid`.
- `FR-TEN-04`: Role permissions:
  - `OWNER`: full access including organization settings.
  - `ADMIN`: upload, delete, and view documents; view Knowledge Gaps and usage.
  - `MEMBER`: list documents, chat, and view citations only.

### 1.3 Document Upload and Lifecycle
- `FR-DOC-01`: `ADMIN` and `OWNER` can request a presigned upload URL for a PDF up to 20 MB.
- `FR-DOC-02`: On upload confirmation, the API verifies the SHA-256 `file_hash` and prevents duplicates within the same organization.
- `FR-DOC-03`: Duplicate uploads return `409 Conflict` with the existing `document_id`.
- `FR-DOC-04`: Confirmed uploads create a `documents` row with status `PENDING` and enqueue a worker job.
- `FR-DOC-05`: Worker transitions status `PENDING` -> `PROCESSING` -> `COMPLETED` or `FAILED`. `FAILED` rows store `error_message`.

### 1.4 Ingestion Pipeline
- `FR-ING-01`: Worker downloads the PDF from object storage using the stored `file_key`.
- `FR-ING-02`: Text extraction preserves page numbers using PyMuPDF.
- `FR-ING-03`: Chunks target 600 tokens with max 750 tokens and 15 percent overlap (90 tokens).
- `FR-ING-04`: Each chunk stores `document_id`, `org_id`, `page_number`, `content`, `token_count`, `embedding`, and `tsv`.
- `FR-ING-05`: Re-running the same job must be idempotent and must not insert duplicate chunks.
- `FR-ING-06`: Worker retries transient failures up to 3 times with exponential backoff.

### 1.5 Retrieval and Chat
- `FR-RAG-01`: Chat endpoint accepts a question and optional `conversation_id`.
- `FR-RAG-02`: Query embedding searches top 20 vector chunks scoped to `org_id`.
- `FR-RAG-03`: Full-text query searches top 20 keyword chunks scoped to `org_id`.
- `FR-RAG-04`: Results are merged using Reciprocal Rank Fusion (`k = 60`) and deduplicated by `chunk_id`.
- `FR-RAG-05`: Top 5 chunks above the similarity threshold are passed to the LLM prompt.
- `FR-RAG-06`: If no chunk meets the threshold, the API returns a deterministic refusal message, records the question in `knowledge_gaps`, and does not call the LLM.
- `FR-RAG-07`: Chat responses stream via SSE using event types `meta`, `token`, `citations`, `done`, and `error`.
- `FR-RAG-08`: Citations return `chunk_id`, `document_id`, `document_title`, `page_number`, and `snippet`.

### 1.6 Admin and Governance
- `FR-ADM-01`: `GET /api/v1/admin/gaps` lists aggregated unanswered questions with frequency and last asked timestamp.
- `FR-ADM-02`: `GET /api/v1/admin/usage` returns per-org query count, embedding tokens, and chat tokens.
- `FR-ADM-03`: Rate limits return `429 Too Many Requests` with `Retry-After` header.

## 2. Non-Functional Requirements

- `NFR-SEC-01`: Secrets must never be committed. `.env.example` documents all required variables.
- `NFR-SEC-02`: All API responses include an `X-Request-ID` header for tracing.
- `NFR-SEC-03`: File access uses short-lived signed URLs (5 minutes).
- `NFR-PERF-01`: First SSE event must arrive within 3 seconds of a valid chat request.
- `NFR-PERF-02`: Keyword and vector searches must use GIN and HNSW indexes respectively.
- `NFR-REL-01`: Background jobs must be idempotent and retryable.
- `NFR-OBS-01`: Logs must be structured JSON with `request_id`, `org_id`, `user_id`, and `route`.
- `NFR-COST-01`: Every AI call must log token counts to `usage_events`.