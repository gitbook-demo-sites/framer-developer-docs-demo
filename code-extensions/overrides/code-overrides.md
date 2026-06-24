---
description: "Use overrides carefully to modify existing layers at runtime."
icon: wand-magic-sparkles
---

# Code overrides

Overrides are higher-order components that can modify the behavior or props of a layer. They are powerful because they attach to existing layers, but that also means they can accidentally break expected behavior.

{% hint style="warning" icon="triangle-exclamation" %}
Prefer first-class Framer features for common animation, interaction, and dynamic-data needs. Use overrides when those features cannot express the behavior.
{% endhint %}

## Basic pattern

```tsx
import type { ComponentType } from "react"

export function withHalfOpacity(Component): ComponentType {
  return (props) => {
    return <Component {...props} style={{ ...props.style, opacity: 0.5 }} />
  }
}
```

## Review checklist

- Preserve incoming props.
- Keep effects compatible with React 18.
- Test links, variants, and interactions after applying the override.
- Document which layers the override is intended to support.

