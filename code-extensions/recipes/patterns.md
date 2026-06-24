---
description: "Reusable decision rules for Framer code extension work."
icon: shapes
---

# Reusable patterns

These patterns help teams choose the lightest extension point.

| Pattern | Recommended surface |
| --- | --- |
| Editor utility with buttons and choices | Plugin |
| Scheduled backend content sync | Server API |
| Designer-managed external data | Fetch |
| Custom visual element with props | Code Component |
| Runtime layer modification | Override |

## Keep ownership clear

```mermaid
flowchart LR
    Designer[Designer owns layout] --> Native[Native Framer]
    Designer --> Fetch[Fetch data]
    Developer[Developer owns behavior] --> Component[Code Component]
    Platform[Platform owns automation] --> ServerAPI[Server API]
    Creator[Creator owns workflow] --> Plugin[Plugin]
```

