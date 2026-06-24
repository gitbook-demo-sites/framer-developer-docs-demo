---
description: "Use plugins to help creators sync structured content into Framer CMS collections."
icon: database
---

# Sync CMS content

CMS sync is a common plugin pattern for teams that manage content elsewhere but want editors to control publishing in Framer.

```mermaid
sequenceDiagram
    participant Editor as Framer editor
    participant Plugin as Plugin
    participant Source as External source
    participant CMS as Framer CMS
    Editor->>Plugin: Run sync
    Plugin->>Source: Fetch records
    Source-->>Plugin: Return normalized data
    Plugin->>CMS: Create or update items
    CMS-->>Editor: Content ready to review
```

## Recommended workflow

1. Map source fields to the Framer collection schema.
2. Validate required fields before writing.
3. Upsert records by a stable external ID.
4. Show a summary of created, updated, skipped, and failed records.

{% hint style="success" icon="circle-check" %}
For scheduled or fully automated CMS sync, use the Server API instead. Plugins are best when a creator should inspect or trigger the sync manually.
{% endhint %}

