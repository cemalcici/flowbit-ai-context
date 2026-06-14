---
description: Run the backend engineer — implements API routes, business logic, and database changes from the architect's plan
agent: flowbit-backend-engineer
model: minimax-coding-plan/MiniMax-M2.7
---

The architect has produced an implementation plan above (marked "Ready for implementation"). Read the plan and the following context files:

1. `.opencode/contexts/architecture.md`
2. `.opencode/contexts/code-standards.md`

Implement the backend changes defined in the plan:

- If the plan requires a schema change, run the migration workflow first (`prisma validate` → `prisma migrate dev` → `prisma generate`) before writing any business logic.
- Implement all `src/lib/` functions and `src/app/api/` route handlers.
- Validate all input with Zod. Enforce session and ownership checks on every route.
- Run `npm run build` when done. Report any type errors before signalling completion.

When backend implementation is complete and the build passes, end your output with: "Backend complete — ready for frontend."