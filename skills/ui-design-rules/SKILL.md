---
name: ui-design-rules
description: Apply when designing, building, editing or reviewing user interfaces, including forms, dashboards, websites, responsive layouts, spacing and visual clutter. Use the existing design system and verify across viewport sizes. Review requests are read-only.
---

# UI Design Rules

Use [the design standard](references/ui-standard.md) for every UI task. Read the relevant sections before designing or editing. Apply the spacing, responsive and accessibility checks even to small changes. For a focused review, inspect only the requested scope and related shared causes.

## Decide what is authorized

When reviewing or working under project-audit, use the standard as criteria only. Inspect source and existing artifacts locally. No writes, previews, requests, builds, tests, analytics, external services or fixes until separately authorized. Report findings with evidence, proposed fixes and verification gaps in chat. Audit restrictions take precedence over implementation instructions.

For an explicit build or edit request, implement within the requested scope. An audit finding alone never authorizes edits. Follow user constraints, preserve accessibility and important task information, then prefer documented product conventions over aesthetic defaults. Explain consequential exceptions.

## Implementation

1. Identify the user's main task, starting point and completion state. Inspect sibling screens, existing tokens, component variants, data states and supported devices. For a large redesign, consider three structurally different arrangements before coding. Choose by task speed, clarity, reflow and fit with the product. Use familiar production patterns. Consult external examples only when permitted and never upload private work.
2. Build the smallest coherent change using existing primitives, semantic HTML or native equivalents and real data contracts. Preserve routing, validation, permissions, localization, analytics contracts and keyboard behavior. Avoid introducing a second component library or dependencies for styling. Prefer a shared fix when all affected consumers are in scope. Flag other consumers before widening scope.
3. Implement responsive behavior and relevant states together. Remove obsolete handlers, imports, styles and state made redundant by the approved change after checking other callers. Avoid unrelated cleanup.
4. Within permitted verification, inspect the rendered result, measure gaps and exercise the primary task with touch and keyboard. Review siblings, remove redundant elements and recheck after the last edit. Run appropriate project checks when allowed. Report files changed, viewport/state evidence, remaining issues and unavailable checks. A passing build alone cannot establish visual correctness.
