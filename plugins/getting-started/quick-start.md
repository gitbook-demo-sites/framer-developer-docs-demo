---
description: "Create a first Framer plugin workflow."
icon: bolt
---

# Quick start

This quick start shows the shape of a plugin workflow without assuming a specific external service.

{% stepper %}
{% step %}
### Start with one editor action

Pick a small workflow, such as inserting an image, creating a CMS item, or selecting layers by convention.
{% endstep %}

{% step %}
### Decide whether the plugin needs UI

Use a floating plugin window when a creator needs to make choices. Run without UI for simple actions that should complete immediately.
{% endstep %}

{% step %}
### Read project context

Inspect the selected layer, current CMS collection, or available assets before mutating anything.
{% endstep %}

{% step %}
### Make one change and notify the user

Perform the action, then return a short success or error message so the creator knows what happened.
{% endstep %}
{% endstepper %}

{% tabs %}
{% tab title="With UI" %}
Use this pattern when the creator needs to choose from records, preview results, or authorize a service.
{% endtab %}

{% tab title="Without UI" %}
Use this pattern for repeatable utilities like formatting selections, inserting a template layer, or refreshing a CMS collection.
{% endtab %}
{% endtabs %}

