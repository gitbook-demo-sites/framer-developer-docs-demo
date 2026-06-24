---
description: "Sync external records into Framer CMS collections from a backend service."
icon: database
---

# Sync CMS from a backend

Backend CMS sync should be idempotent, observable, and reversible.

{% stepper %}
{% step %}
### Model the collection

Define the target collection, fields, required values, and unique external key before writing any records.
{% endstep %}

{% step %}
### Normalize source data

Convert source records into the field types the Framer collection expects. Reject invalid records before they reach Framer.
{% endstep %}

{% step %}
### Upsert by external ID

Create missing items and update existing items using a stable identifier from the source system.
{% endstep %}

{% step %}
### Report the run

Write a summary of created, updated, skipped, failed, and retried records for support and rollback.
{% endstep %}
{% endstepper %}

```mermaid
flowchart LR
    Source[Source CMS] --> Normalize[Normalize]
    Normalize --> Validate[Validate fields]
    Validate --> Upsert[Upsert Framer items]
    Upsert --> Report[Run report]
```

