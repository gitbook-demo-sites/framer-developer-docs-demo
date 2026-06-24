---
description: "How plugins run inside the Framer editor."
icon: window-restore
---

# Plugin runtime

A plugin can be interactive, background-only, or a hybrid of both. The right choice depends on how much input the creator needs to provide.

| Runtime shape | Use it for | Avoid it when |
| --- | --- | --- |
| Floating UI | Selecting external records, choosing options, previewing generated content | The action has no meaningful choices |
| Background action | One-click utilities, project cleanup, simple inserts | The user needs to inspect or approve changes |
| Hybrid | Auth flows, long-running sync, multi-step workflows | A simpler action would be clearer |

{% hint style="warning" icon="triangle-exclamation" %}
Do not store sensitive secrets, access tokens, or private API keys in project data or client-side plugin state.
{% endhint %}

## Editor interaction

Plugins can work with the canvas, CMS, assets, site metadata, and code files. Keep permissions and error handling explicit so creators understand what the plugin changed.

