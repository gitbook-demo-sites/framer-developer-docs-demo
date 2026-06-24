---
description: "Expose API data to Framer without custom frontend code."
icon: link
---

# Fetch endpoints

Fetch is useful when a designer needs structured data from an API but does not need to own the implementation details.

## Use Fetch for

- Pricing data that changes often.
- Product catalog or marketplace listings.
- Public stats, leaderboards, or partner directories.
- Campaign content managed outside Framer.

{% hint style="info" icon="lightbulb" %}
Fetch works best when the endpoint response is stable, cacheable, and already shaped for display.
{% endhint %}

## Endpoint design

```json
{
  "items": [
    {
      "title": "Launch plan",
      "description": "A package for teams shipping a new site.",
      "url": "https://example.com/launch"
    }
  ]
}
```

