# Scope Lock

This document is the single source of truth for Qorv V1. Any feature not listed under `MVP IN` is forbidden until V1 is deployed and verified.

## Product Summary

Qorv is a private, multi-tenant web application that ingests company PDF documents and answers employee questions strictly from those documents with deterministic page-level citations.

## Target Users

- Small to mid-sized companies (10 to 200 employees)
- HR, operations, and engineering teams managing internal handbooks, SOPs, and policies

## MVP IN (Locked)

1. Organization registration and user login using email and password.
2. JWT access tokens and rotating refresh tokens stored as SHA-256 hashes.
3. Three roles: `OWNER`, `ADMIN`, `MEMBER`.
4. PostgreSQL Row-Level Security enabled on all tenant-owned tables.
5. Direct presigned uploads for PDF files up to 20 MB.
6. SHA-256 file hash deduplication per organization.
7. Asynchronous ingestion worker with status lifecycle (`PENDING`, `PROCESSING`, `COMPLETED`, `FAILED`).
8. Page-aware text chunking with token overlap.
9. Hybrid retrieval combining pgvector HNSW search and Postgres full-text search via Reciprocal Rank Fusion (RRF).
10. SSE streaming chat endpoint with strict grounding and explicit refusal when context is missing.
11. Deterministic citations containing document title, page number, and chunk ID.
12. PDF viewer panel that jumps to the cited page.
13. Admin dashboard listing unanswered questions (Knowledge Gaps).
14. Usage tracking (embedding tokens, chat tokens, query counts) and per-org rate limits.
15. Structured logs, request IDs, and error tracking.

## MVP OUT (Forbidden Until V1 Is Live)

- Mobile apps (iOS, Android)
- Support for DOCX, XLSX, TXT, or web URLs
- Payment processing, Stripe, or subscription tiers
- Google, GitHub, or Microsoft OAuth
- Slack, Teams, or email notifications
- Automated document expiration or version diffing
- Advanced BI dashboards or export reports

## Constraints

- Maximum file size: 20 MB per PDF.
- Allowed MIME type: `application/pdf` only.
- Every database query must run inside a transaction scoped to the authenticated user's `org_id`.
- No raw stack traces or LLM provider errors may be returned to the client.

## Definition of V1 Done

V1 is complete when all 15 items in `MVP IN` are implemented, automated tests pass in CI, and a public staging demo runs the end-to-end flow: register org, upload PDF, wait for ingestion, ask question, receive streamed answer with clickable page citation, and refuse an out-of-document question.