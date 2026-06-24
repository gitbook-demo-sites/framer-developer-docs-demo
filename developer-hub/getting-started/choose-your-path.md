---
description: "Pick the right Framer developer entry point for your job."
icon: route
---

# Choose your path

Start with the job you are trying to get done, then pick the smallest extension point that gives you the control you need.

| Goal | Start with | Why |
| --- | --- | --- |
| Add editor tools or automate canvas actions | Plugins | Plugins run inside the editor and can interact with the current project. |
| Keep CMS content in sync with external data | Server API or Plugins | Use the Server API for backend sync. Use plugins when a creator needs to trigger the workflow in-editor. |
| Let designers connect API data without code | Fetch | Fetch turns endpoints into usable data sources on a site. |
| Render custom UI or visual logic | Code Components | Components stay visible and configurable on the canvas. |
| Modify layer behavior at runtime | Overrides | Overrides are powerful but should be used sparingly. |

{% hint style="success" icon="circle-check" %}
Default to the highest-level Framer feature that solves the problem. Reach for code only when it preserves designer control or removes manual maintenance.
{% endhint %}

## Decision flow

```mermaid
flowchart TD
    A[What needs to change?] --> B{Inside the editor?}
    B -->|Yes| C[Plugin]
    B -->|No| D{External system driving it?}
    D -->|Yes| E[Server API]
    D -->|No| F{Needs dynamic data?}
    F -->|Yes| G[Fetch]
    F -->|No| H{Needs custom React UI?}
    H -->|Yes| I[Code Component]
    H -->|No| J[Built-in Framer feature or Override]
```

