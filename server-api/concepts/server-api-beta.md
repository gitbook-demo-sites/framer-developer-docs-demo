---
description: "How to think about backend automation for Framer projects."
icon: flask
---

# Server API beta

Use the Server API when external systems need to update Framer without asking a person to run a plugin in the editor.

## Good use cases

- Sync CMS collections from a product database.
- Publish approved website changes after release gates pass.
- Keep localized content in step with a translation workflow.
- Build internal tools that inspect project and site state.

## Design considerations

| Concern | Recommendation |
| --- | --- |
| Credentials | Keep tokens in server-side secret storage. |
| Idempotency | Use stable external IDs and safe retries. |
| Review | Separate content sync from publish when humans need approval. |
| Observability | Log every mutation with source, timestamp, and result. |

