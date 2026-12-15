# Testing Strategy

## 1. Test Pyramid

- Unit tests: chunking logic, RRF merge formula, token counting, password hashing.
- Integration tests: FastAPI routes against a test Postgres database with RLS enabled and a mocked AI provider.
- Evaluation tests: retrieval hit rate and refusal accuracy on committed PDF fixtures.

## 2. Required Automated Tests

### Auth
- Register creates org and `OWNER` user.
- Duplicate email in same org returns `409`.
- Login fails with wrong password.
- Refresh token rotates and revokes old token.

### Tenant Isolation
- Two organizations A and B each upload a document.
- Query as org A with `set_config('app.current_org_id', A, true)` never returns org B chunks.
- Fetching org B document by ID as org A returns `404`.

### Upload and Deduplication
- Non-PDF content type returns `400`.
- File over 20 MB returns `400`.
- Re-uploading same SHA-256 hash in same org returns `409`.
- Same SHA-256 hash in a different org is allowed.

### Ingestion Worker
- Processing fixture PDF creates chunks with `page_number >= 1`.
- Running ingestion twice for the same `document_id` leaves chunk count unchanged.
- Simulated provider failure marks document `FAILED` and stores `error_message`.

### Retrieval and Chat
- In-corpus question returns citations containing expected `document_id` and `page_number`.
- Out-of-corpus question returns refusal event and inserts or updates `knowledge_gaps`.
- Low-similarity hits do not call the LLM.

## 3. Golden Evaluation Set

- Store 3 fixture PDFs in `apps/api/tests/fixtures/`.
- Store 20 in-corpus questions and 5 out-of-corpus questions in `tests/fixtures/golden_qa.json`.
- Run via `python scripts/eval_retrieval.py`.
- Fail CI if Hit Rate at 5 < 0.85 or Refusal Accuracy < 0.90.

## 4. Manual Smoke Checklist Before Every Deploy

1. Register a fresh organization.
2. Upload a 5+ page PDF and confirm status becomes `COMPLETED`.
3. Ask 2 questions present in the PDF and verify citations open the correct page.
4. Ask 1 question absent from the PDF and verify refusal plus Admin Gap entry.
5. Log in as a `MEMBER` and verify upload endpoint returns `403`.
6. Verify logs contain `request_id` and `X-Request-ID` header is present on responses.