---
name: Frontend Engineering
description: Build and review the Hexasphere23 frontend. Use for UI implementation, responsive layouts, design systems, forms, loading/empty/error states, accessibility, and API integration.
---

# Frontend Engineering

Read the API contract in `docs/PROJECT_MEMORY.md` and the selected stack decision before coding.

## Workflow

1. Confirm the stack, routing, and state approach from project memory.
2. Define or reuse design tokens: color, spacing, typography, radius, shadows.
3. Build reusable primitives (button, input, card, dialog, table) before page-specific code.
4. Implement screens with all required states:
   - loading, empty, error, success, disabled, unauthorized.
5. Wire real API calls. Never ship placeholder buttons or fake analytics.
6. Validate forms on the client for UX and on the server for correctness.
7. Add tests for critical components and user flows.
8. Verify responsive behavior at mobile, tablet, and desktop widths.
9. Update `docs/PROJECT_MEMORY.md` (frontend architecture) and `docs/STATUS.md`.

## Quality bar

- Semantic HTML and accessible names; keyboard navigation works.
- Visible focus states; sufficient contrast; no color-only meaning.
- No layout shift or overflow on small screens.
- Errors are actionable and do not expose internals.
- Network failures show a retry path.
- No secrets or privileged logic in client code.

## Validation checklist

- [ ] Screens work at 360 px, 768 px, and 1280 px.
- [ ] All states are implemented, not just the happy path.
- [ ] Forms reject invalid input with clear messages.
- [ ] API errors are handled and displayed safely.
- [ ] Tests added and executed.
- [ ] Build passes.
