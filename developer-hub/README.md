---
description: "Extend Framer with plugins, server workflows, Fetch, code components, and overrides."
icon: house
layout:
  width: wide
  title:
    visible: true
  description:
    visible: true
  tableOfContents:
    visible: false
  outline:
    visible: false
  pagination:
    visible: false
---

# Framer for Developers

Framer's developer surface lets teams extend the editor and published sites while keeping the design canvas editable. This demo reorganizes the public developer content into a GitBook experience for builders who need to choose the right extension point quickly.

{% hint style="info" icon="wand-magic-sparkles" %}
This is a demo draft based on Framer's public developer documentation and brand system. It is structured to show how GitBook can turn a developer landing page into a multi-section docs experience.
{% endhint %}

<table data-view="cards"><thead><tr><th></th><th></th><th></th><th data-hidden data-card-target data-type="content-ref"></th></tr></thead><tbody>
<tr>
  <td><h3><i class="fa-plug" style="color:$primary;">:plug:</i></h3></td>
  <td><strong>Build a plugin</strong></td>
  <td>Create small apps that interact with the editor, canvas, CMS, assets, and published site data.</td>
  <td><a href="https://app.gitbook.com/s/w7RJqT3BJ3lm0G7XbLLc/">plugins</a></td>
</tr>
<tr>
  <td><h3><i class="fa-server" style="color:$primary;">:server:</i></h3></td>
  <td><strong>Automate with the Server API</strong></td>
  <td>Sync CMS content and publish changes from external systems and back-office workflows.</td>
  <td><a href="https://app.gitbook.com/s/JUVcLjcGU7vPDCO4Yiky/">server-api</a></td>
</tr>
<tr>
  <td><h3><i class="fa-code" style="color:$primary;">:code:</i></h3></td>
  <td><strong>Extend the canvas with code</strong></td>
  <td>Use Fetch, React code components, and overrides when visual controls need custom behavior.</td>
  <td><a href="https://app.gitbook.com/s/itmihpS32RnvbELRMSDk/">code-extensions</a></td>
</tr>
<tr>
  <td><h3><i class="fa-clock-rotate-left" style="color:$primary;">:clock-rotate-left:</i></h3></td>
  <td><strong>Track changes</strong></td>
  <td>Follow platform updates and API changes in a timeline that is easier to scan and subscribe to.</td>
  <td><a href="https://app.gitbook.com/s/rxGeVagYeaYhQIR9Di5b/">updates</a></td>
</tr>
</tbody></table>

## How to choose

{% columns %}
{% column width="50%" %}
Use a *plugin* when you need a custom editor workflow, like inserting assets, syncing CMS records, or acting on selected canvas nodes.

Use the *Server API* when the work starts outside Framer, such as a CMS, product database, release workflow, or scheduled publishing process.
{% endcolumn %}

{% column width="50%" %}
Use *Fetch* when designers need no-code access to API-backed data on a site.

Use *code components* or *overrides* when the published experience needs custom React behavior that should still remain available on the canvas.
{% endcolumn %}
{% endcolumns %}

