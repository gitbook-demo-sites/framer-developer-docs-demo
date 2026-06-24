---
description: "A map of Framer extension points and how they fit together."
icon: diagram-project
---

# Developer surface map

Framer's developer surface spans three places: the editor, external services, and the published site.

```mermaid
flowchart LR
    Editor[Framer Editor] --> Plugins[Plugins]
    Plugins --> Canvas[Canvas nodes]
    Plugins --> CMS[CMS collections]
    Plugins --> Assets[Assets]
    External[External systems] --> ServerAPI[Server API]
    ServerAPI --> CMS
    ServerAPI --> Publish[Publish workflow]
    Site[Published site] --> Fetch[Fetch endpoints]
    Site --> Components[Code components]
    Site --> Overrides[Code overrides]
```

## Working model

| Surface | Primary user | Best for |
| --- | --- | --- |
| Plugins | Creators and plugin authors | Interactive editor actions, CMS utilities, asset insertion, project-aware workflows |
| Server API | Platform and backend teams | Automated CMS sync, publishing, external system integration |
| Fetch | Designers and marketers | API-backed content without custom UI code |
| Code Components | Designers and developers | Reusable custom React components with visual controls |
| Overrides | Developers | Targeted runtime changes to existing layers |

