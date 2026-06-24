---
description: "Automate publish flows without losing editorial control."
icon: rocket
---

# Trigger publishing workflows

Publishing automation is useful when a site should go live after an external release, campaign approval, or content freeze.

## Suggested flow

```mermaid
sequenceDiagram
    participant CMS as Source system
    participant Job as Release job
    participant Framer as Framer project
    participant Reviewer as Reviewer
    CMS->>Job: Content approved
    Job->>Framer: Sync changes
    Job->>Reviewer: Send preview
    Reviewer-->>Job: Approve
    Job->>Framer: Publish
```

## Guardrails

- Keep preview and publish as separate steps when brand, legal, or product teams need signoff.
- Store a run ID for every sync and publish action.
- Include rollback instructions in the same place as publish instructions.
- Notify the owning channel or project when a publish completes.

