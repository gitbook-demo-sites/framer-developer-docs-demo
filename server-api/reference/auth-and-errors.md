---
description: "Baseline guidance for secure backend API usage."
icon: key
---

# Auth and errors

Server-side automation needs a predictable auth and failure model.

## Authentication

- Store API tokens only in server-side secret storage.
- Rotate tokens on a regular schedule and after teammate offboarding.
- Scope tokens to the minimum set of projects and actions required.
- Never expose server tokens in plugins, browser code, or published site assets.

## Error handling

| Error type | Response |
| --- | --- |
| Validation failed | Skip the record, log the field, and report the issue. |
| Unauthorized | Stop the run and alert the owner. |
| Rate limited | Retry with backoff and preserve idempotency keys. |
| Publish failed | Keep content synced but do not mark release complete. |

