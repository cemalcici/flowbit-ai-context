---
description: Run the frontend engineer — implements UI components, pages, and client-side interactions from the architect's plan
agent: flowbit-frontend-engineer
model: minimax-coding-plan/MiniMax-M2.7
---

The backend is complete (marked "Backend complete — ready for frontend"). Read the architect's plan and the following context files:

1. `.opencode/contexts/ui-context.md`
2. `.opencode/contexts/code-standards.md`

Implement the frontend changes defined in the plan:

- Build all pages, components, and hooks defined in the feature spec.
- Consume the API routes already implemented by the backend engineer.
- Follow the design system in `ui-context.md` without exception — no hardcoded colours, no `dark:` Tailwind variants, no new radius values.
- Add shadcn/ui components via `npx shadcn-ui add` only — never edit `src/components/ui/` by hand.
- Run `npm run build` when done. Report any type errors before signalling completion.

When frontend implementation is complete and the build passes, end your output with: "Frontend complete — ready for review."