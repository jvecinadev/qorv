# API Specification

Base URL: `/api/v1`

## Standard Error Envelope

```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Human readable message",
    "request_id": "uuid"
  }
}
```

## 1. Auth

### POST `/auth/register`
- Auth: Public
- Request:
```json
{
  "email": "owner@acme.com",
  "password": "minimum8chars",
  "organization_name": "Acme Corp"
}
```
- Response `201`:
```json
{
  "user_id": "uuid",
  "org_id": "uuid",
  "email": "owner@acme.com",
  "role": "OWNER",
  "access_token": "jwt",
  "refresh_token": "opaque-token"
}
```

### POST `/auth/login`
- Auth: Public
- Request:
```json
{
  "email": "owner@acme.com",
  "password": "minimum8chars"
}
```
- Response `200`: `access_token`, `refresh_token`, `user_id`, `org_id`, `role`

### POST `/auth/refresh`
- Auth: Public (requires valid refresh token)
- Request:
```json
{
  "refresh_token": "opaque-token"
}
```
- Response `200`: rotated `access_token` and `refresh_token`

### POST `/auth/logout`
- Auth: Bearer JWT
- Request:
```json
{
  "refresh_token": "opaque-token"
}
```
- Response `204`

## 2. Documents

### POST `/documents/upload-url`
- Auth: `OWNER` or `ADMIN`
- Request:
```json
{
  "filename": "handbook.pdf",
  "content_type": "application/pdf",
  "file_size_bytes": 1048576,
  "file_hash": "sha256-hex"
}
```
- Validation: must be `application/pdf`, size <= 20 MB.
- Response `200`:
```json
{
  "upload_url": "presigned-put-url",
  "file_key": "orgs/{org_id}/docs/{uuid}.pdf",
  "expires_in": 300
}
```
- Response `409` if `file_hash` already exists in organization:
```json
{
  "existing_document_id": "uuid"
}
```

### POST `/documents/confirm`
- Auth: `OWNER` or `ADMIN`
- Request:
```json
{
  "document_id": "uuid",
  "file_key": "orgs/{org_id}/docs/{uuid}.pdf",
  "title": "Employee Handbook",
  "file_hash": "sha256-hex",
  "file_size_bytes": 1048576
}
```
- Response `202`:
```json
{
  "document_id": "uuid",
  "status": "PENDING"
}
```

### GET `/documents`
- Auth: Any authenticated role
- Query params: `status`, `limit`, `offset`
- Response `200`:
```json
{
  "items": [
    {
      "id": "uuid",
      "title": "Employee Handbook",
      "status": "COMPLETED",
      "page_count": 42,
      "created_at": "iso8601"
    }
  ],
  "total": 1
}
```

### GET `/documents/{document_id}`
- Auth: Any authenticated role
- Response `200`: metadata plus short-lived `view_url`

### DELETE `/documents/{document_id}`
- Auth: `OWNER` or `ADMIN`
- Response `204`

## 3. Chat (SSE)

### POST `/chat/stream`
- Auth: Any authenticated role
- Headers: `Authorization: Bearer <jwt>`, `Accept: text/event-stream`
- Request:
```json
{
  "question": "How many days can I work remotely?",
  "conversation_id": "uuid-or-null"
}
```
- Response: `text/event-stream`

Event sequence on grounded answer:
1. `event: meta` -> `{"conversation_id": "uuid", "message_id": "uuid"}`
2. Multiple `event: token` -> `{"text": "..."}`
3. `event: citations` -> `[{"chunk_id": "uuid", "document_id": "uuid", "document_title": "Employee Handbook", "page_number": 12, "snippet": "..."}]`
4. `event: done` -> `{"message_id": "uuid", "refused": false}`

Event sequence on refusal:
1. `event: meta`
2. `event: token` -> `{"text": "Not found in documents."}`
3. `event: done` -> `{"refused": true}`

## 4. Admin

### GET `/admin/gaps`
- Auth: `OWNER` or `ADMIN`
- Response `200`:
```json
{
  "items": [
    {
      "question": "What is the dental reimbursement cap?",
      "frequency": 4,
      "last_asked_at": "iso8601"
    }
  ]
}
```

### GET `/admin/usage`
- Auth: `OWNER` or `ADMIN`
- Response `200`:
```json
{
  "queries_today": 12,
  "embedding_tokens": 45000,
  "chat_input_tokens": 12000,
  "chat_output_tokens": 3400
}
```

## 5. Health

### GET `/health`
- Auth: Public
- Response `200`:
```json
{
  "status": "ok",
  "database": "ok",
  "redis": "ok"
}
```