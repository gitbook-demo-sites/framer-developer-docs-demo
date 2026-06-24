---
description: "Use backend workflows to sync content and automate publishing in Framer."
icon: server
layout:
  width: wide
  tableOfContents:
    visible: false
  outline:
    visible: false
---

# Server API

The Server API is the right fit when a Framer workflow starts in another system: a CMS, product database, localization pipeline, or release process.

{% hint style="info" icon="flask" %}
This demo treats the Server API as a beta-style backend workflow surface. In a production site, add versioning and exact endpoint references from the canonical API specification.
{% endhint %}

<table data-view="cards"><thead><tr><th></th><th></th><th></th><th data-hidden data-card-target data-type="content-ref"></th></tr></thead><tbody>
<tr><td><h3>:flask:</h3></td><td><strong>Beta model</strong></td><td>Understand the API's role and how to frame it for builders.</td><td><a href="concepts/server-api-beta.md">server-api-beta</a></td></tr>
<tr><td><h3>:database:</h3></td><td><strong>CMS sync</strong></td><td>Push structured records into Framer from an external backend.</td><td><a href="guides/cms-sync.md">cms-sync</a></td></tr>
<tr><td><h3>:rocket:</h3></td><td><strong>Publishing</strong></td><td>Automate publishing with approval and rollback safeguards.</td><td><a href="guides/publish-workflow.md">publish-workflow</a></td></tr>
<tr><td><h3>:key:</h3></td><td><strong>Auth and errors</strong></td><td>Document secure tokens, predictable failures, and retry behavior.</td><td><a href="reference/auth-and-errors.md">auth-errors</a></td></tr>
</tbody></table>

