---
description: "A practical workflow for creating and maintaining Framer developer extensions."
icon: list-check
---

# Build, ship, maintain

Use a simple lifecycle so extensions remain easy to reason about after the first version ships.

{% stepper %}
{% step %}
### Define the extension point

Write down where the workflow starts, who triggers it, and whether it needs to run in the editor, on a server, or on the published site.
{% endstep %}

{% step %}
### Keep the canvas editable

Prefer APIs and patterns that preserve Framer's visual editing model. If an output cannot be edited visually later, document that tradeoff clearly.
{% endstep %}

{% step %}
### Test with real project data

Use a representative project with CMS records, components, assets, and publishing settings that match production complexity.
{% endstep %}

{% step %}
### Publish with a rollback path

For plugins and server workflows, keep versioned releases and a documented fallback. For code components and overrides, test both preview and published site behavior.
{% endstep %}
{% endstepper %}

## Maintenance checklist

- Track Framer API updates and beta changes.
- Avoid storing secrets in client-side plugin data.
- Keep external service credentials outside project content.
- Document any assumptions about CMS schemas, component props, or site publishing state.

