---
name: check-invariants
description: Verify the current implementation against all architecture invariants — use before marking any feature complete or after any significant code change
---

## What I do

I scan the current implementation against the 7 invariants defined in
`.opencode/context/architecture.md` and report any violations with the
file and line reference. I do not fix violations — I report them so the
responsible agent can address them.

## When to use me

- Before running `/review` or `/done`.
- After any backend implementation that touches `lib/`, `app/api/`,
  or `prisma/schema.prisma`.
- Whenever a new file is created in `./` to verify it follows the
  correct layer boundaries.

## Steps

1. Read `.opencode/context/architecture.md` and load all 7 invariants.

2. For each invariant, run the appropriate check:

   **Invariant 1 — All DB access via `src/lib/`**
   Search for Prisma client imports outside `src/lib/`:
   `grep -r "from '@prisma/client'" src/app src/components src/hooks`
   Any result is a violation.

   **Invariant 2 — Session checked before queries**
   Search API route handlers in `src/app/api/` and verify each one
   calls `getServerSession` or equivalent before any `src/lib/` call.
   `grep -rn "getServerSession\|auth()" src/app/api/`
   Cross-check with handler logic.

   **Invariant 3 — Queries scoped to `userId`**
   Search for Prisma `findMany`, `findFirst`, `findUnique`, `update`,
   `delete` calls in `src/lib/` and verify each includes a `userId`
   filter in the `where` clause.
   `grep -rn "findMany\|findFirst\|findUnique\|\.update\|\.delete" src/lib/`

   **Invariant 4 — No raw SQL**
   Search for `$queryRaw`, `$executeRaw`, or `$queryRawUnsafe`:
   `grep -rn "\$queryRaw\|\$executeRaw" src/`
   Any result is a violation.

   **Invariant 5 — Storage via `src/lib/storage.ts`**
   Search for direct `fs`, `path`, or S3 client imports outside
   `src/lib/storage.ts`:
   `grep -rn "require('fs')\|from 'fs'\|from 'path'\|S3Client" src/app src/components src/hooks`
   Any result is a violation.

   **Invariant 6 — Components do not own data-fetching logic**
   Search for `fetch(` or Prisma imports inside `src/components/`:
   `grep -rn "fetch(\|from '@prisma" src/components/`
   Any result is a violation.

   **Invariant 7 — Tag cleanup is database-driven**
   Verify that `src/lib/tags.ts` (or equivalent) runs a cleanup query
   after any card update or deletion that removes tags. Check for a
   delete query that targets `Tag` records with zero `CardTag` references.

3. Compile results.

## Output

```
## Invariant check results

| # | Invariant | Status | Details |
|---|-----------|--------|---------|
| 1 | DB access via src/lib/ | PASS/FAIL | [file:line if fail] |
| 2 | Session checked before queries | PASS/FAIL | [file:line if fail] |
| 3 | Queries scoped to userId | PASS/FAIL | [file:line if fail] |
| 4 | No raw SQL | PASS/FAIL | [file:line if fail] |
| 5 | Storage via storage.ts | PASS/FAIL | [file:line if fail] |
| 6 | Components do not fetch data | PASS/FAIL | [file:line if fail] |
| 7 | Tag cleanup database-driven | PASS/FAIL | [file:line if fail] |

## Verdict
All invariants satisfied — safe to proceed.
or
[N] violation(s) found — must be resolved before marking complete.
```