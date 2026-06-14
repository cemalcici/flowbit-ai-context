# OpenCode Consistency Update Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Make `AGENTS.md` and the full `.opencode/` tree internally consistent with the approved `app/`-root project structure and real file names.

**Architecture:** This is a documentation-and-metadata consistency pass only. The change set is split by responsibility: first rename the mistyped frontend agent file, then align top-level instructions, then align command/skill/agent references, then run repository-wide verification searches to prove no stale broken references remain.

**Tech Stack:** Markdown docs, OpenCode agent metadata, Next.js App Router path conventions, bash search commands

---

## File map

- `AGENTS.md` — top-level agent system contract; must reference real `.opencode` files and the chosen `app/` root.
- `.opencode/agents/flowbit-forntend-engineer.md` → `.opencode/agents/flowbit-frontend-engineer.md` — filename typo fix.
- `.opencode/agents/flowbit-frontend-engineer.md` — frontend agent rules; update `src/...` references.
- `.opencode/agents/flowbit-architect.md` — architecture lane doc; update Kanban filename and path ownership examples.
- `.opencode/agents/flowbit-analyst.md` — analyst lane doc; update Kanban filename.
- `.opencode/agents/flowbit-reviewer.md` — review lane doc; fix Kanban filename, spec path, invariant wording.
- `.opencode/commands/build-backend.md` — backend command; update `src/...` references.
- `.opencode/commands/build-frontend.md` — frontend command; point to corrected agent filename and UI path.
- `.opencode/commands/review.md` — review command; fix Kanban filename.
- `.opencode/skills/check-invariants/SKILL.md` — invariant skill; replace singular `context/`, replace `src/...` paths, align invariant labels.
- `.opencode/skills/read-context/SKILL.md` — startup skill; replace all `.opencode/context/...` paths and Kanban filename.
- `.opencode/skills/update-tracker/SKILL.md` — tracker skill; replace `.opencode/context/...` paths.

## Task 1: Rename the mistyped frontend agent file

**Files:**
- Modify: `.opencode/agents/`
- Rename: `.opencode/agents/flowbit-forntend-engineer.md` → `.opencode/agents/flowbit-frontend-engineer.md`

- [ ] **Step 1: Confirm the old filename exists**

Run: `ls "/home/deploy/projects/flowbit-ai-context/.opencode/agents"`
Expected: output includes `flowbit-forntend-engineer.md`

- [ ] **Step 2: Rename the file**

Run: `mv "/home/deploy/projects/flowbit-ai-context/.opencode/agents/flowbit-forntend-engineer.md" "/home/deploy/projects/flowbit-ai-context/.opencode/agents/flowbit-frontend-engineer.md"`
Expected: command exits with no output

- [ ] **Step 3: Confirm the new filename exists**

Run: `ls "/home/deploy/projects/flowbit-ai-context/.opencode/agents"`
Expected: output includes `flowbit-frontend-engineer.md` and no longer includes `flowbit-forntend-engineer.md`

## Task 2: Align `AGENTS.md` with real files and the `app/` root

**Files:**
- Modify: `AGENTS.md:27-155`

- [ ] **Step 1: Replace stale file references and path roots in `AGENTS.md`**

Edit the file so these sections match exactly:

```md
6. `.opencode/contexts/kanban-6-practices-for-personal-use.md` — the philosophical foundation of Flowbit; how each of Kanban's six practices is interpreted for individual use and which practices are covered in this version
```

```md
.opencode/
  agents/     # Specialized agent definitions (one .md per agent)
  commands/   # Slash commands for development workflow steps
  skills/     # Reusable skills available across agents
  contexts/   # Project context and feature spec documents
AGENTS.md     # This file — agent entry point
...           # Application source files
```

```md
### `.opencode/agents/flowbit-analyst.md`
```

```md
### `.opencode/agents/flowbit-architect.md`
```

```md
### `.opencode/agents/flowbit-frontend-engineer.md`
```

```md
- Full write and edit permissions for `app/`, `components/`, `hooks/`.
- Adds shadcn/ui components via `npx shadcn-ui add` only — never edits `components/ui/` by hand.
```

```md
### `.opencode/agents/flowbit-backend-engineer.md`
```

```md
- Full write and edit permissions for `app/api/`, `lib/`, `prisma/`.
```

```md
### `.opencode/agents/flowbit-reviewer.md`
```

```md
4. `.opencode/contexts/progress-tracker.md` has been updated — run the `update-tracker` skill.
```

- [ ] **Step 2: Verify stale AGENTS references are gone**

Run: `rg -n "kanban-6-practices-for-personal\.md|\.opencode/context/|src/app/|src/components/|src/hooks/|src/lib/|forntend|Application's source codes" "/home/deploy/projects/flowbit-ai-context/AGENTS.md"`
Expected: no matches

## Task 3: Align `.opencode/commands/*.md`

**Files:**
- Modify: `.opencode/commands/build-backend.md:14-17`
- Modify: `.opencode/commands/build-frontend.md:2-18`
- Modify: `.opencode/commands/review.md:7-13`

- [ ] **Step 1: Fix backend command paths**

Edit `.opencode/commands/build-backend.md` so this line reads exactly:

```md
- Implement all `lib/` functions and `app/api/` route handlers.
```

- [ ] **Step 2: Fix frontend command metadata and UI path**

Edit `.opencode/commands/build-frontend.md` so these lines read exactly:

```md
agent: flowbit-frontend-engineer
```

```md
- Add shadcn/ui components via `npx shadcn-ui add` only — never edit `components/ui/` by hand.
```

- [ ] **Step 3: Fix review command Kanban path**

Edit `.opencode/commands/review.md` so this line reads exactly:

```md
4. `.opencode/contexts/kanban-6-practices-for-personal-use.md`
```

- [ ] **Step 4: Verify command docs no longer contain stale command references**

Run: `rg -n "src/app/|src/components/|src/lib/|kanban-6-practices-for-personal\.md|flowbit-forntend-engineer|src/components/ui/" "/home/deploy/projects/flowbit-ai-context/.opencode/commands"`
Expected: no matches

## Task 4: Align `.opencode/skills/*.md`

**Files:**
- Modify: `.opencode/skills/check-invariants/SKILL.md:8-85`
- Modify: `.opencode/skills/read-context/SKILL.md:21-29`
- Modify: `.opencode/skills/update-tracker/SKILL.md:8-64`

- [ ] **Step 1: Fix `read-context` startup file list**

Edit `.opencode/skills/read-context/SKILL.md` so the ordered file list reads exactly:

```md
1. `.opencode/contexts/project-overview.md`
2. `.opencode/contexts/architecture.md`
3. `.opencode/contexts/ui-context.md`
4. `.opencode/contexts/code-standards.md`
5. `.opencode/contexts/ai-workflow-rules.md`
6. `.opencode/contexts/kanban-6-practices-for-personal-use.md`
7. `.opencode/contexts/progress-tracker.md`
```

- [ ] **Step 2: Fix `update-tracker` context path references**

Edit `.opencode/skills/update-tracker/SKILL.md` so these lines read exactly:

```md
I update `.opencode/contexts/progress-tracker.md` to reflect the current
```

```md
1. Read `.opencode/contexts/progress-tracker.md` to understand the
```

```md
not yet reflected in `.opencode/contexts/architecture.md`, flag it
```

- [ ] **Step 3: Fix `check-invariants` paths and invariant wording**

Edit `.opencode/skills/check-invariants/SKILL.md` so the key search instructions read exactly:

```md
I scan the current implementation against the 7 invariants defined in
`.opencode/contexts/architecture.md` and report any violations with the
```

```md
1. Read `.opencode/contexts/architecture.md` and load all 7 invariants.
```

```md
   **Invariant 1 — All DB access via `lib/`**
   Search for Prisma client imports outside `lib/`:
   `grep -r "from '@prisma/client'" app components hooks`
```

```md
   **Invariant 2 — Session checked before queries**
   Search API route handlers in `app/api/` and verify each one
   calls `getServerSession` or equivalent before any `lib/` call.
   `grep -rn "getServerSession\|auth()" app/api/`
```

```md
   **Invariant 3 — Queries scoped to `userId`**
   Search for Prisma `findMany`, `findFirst`, `findUnique`, `update`,
   `delete` calls in `lib/` and verify each includes a `userId`
   filter in the `where` clause.
   `grep -rn "findMany\|findFirst\|findUnique\|\.update\|\.delete" lib/`
```

```md
   **Invariant 4 — No raw SQL**
   Search for `$queryRaw`, `$executeRaw`, or `$queryRawUnsafe`:
   `grep -rn "\$queryRaw\|\$executeRaw" .`
```

```md
   **Invariant 5 — Storage via `lib/storage.ts`**
   Search for direct `fs`, `path`, or S3 client imports outside
   `lib/storage.ts`:
   `grep -rn "require('fs')\|from 'fs'\|from 'path'\|S3Client" app components hooks`
```

```md
   **Invariant 6 — Components do not own data-fetching logic**
   Search for `fetch(` or Prisma imports inside `components/`:
   `grep -rn "fetch(\|from '@prisma" components/`
```

```md
   **Invariant 7 — Tag cleanup is database-driven**
   Verify that `lib/tags.ts` (or equivalent) runs a cleanup query
```

```md
| 1 | DB access via lib/ | PASS/FAIL | [file:line if fail] |
```

- [ ] **Step 4: Verify no singular `context/` or stale `src/...` paths remain in skills**

Run: `rg -n "\.opencode/context/|src/app/|src/components/|src/hooks/|src/lib/|src/types/|kanban-6-practices-for-personal\.md|src/components/ui/" "/home/deploy/projects/flowbit-ai-context/.opencode/skills"`
Expected: no matches

## Task 5: Align `.opencode/agents/*.md`

**Files:**
- Modify: `.opencode/agents/flowbit-frontend-engineer.md:25-70`
- Modify: `.opencode/agents/flowbit-architect.md:22-39`
- Modify: `.opencode/agents/flowbit-analyst.md:20-24`
- Modify: `.opencode/agents/flowbit-reviewer.md:26-94`

- [ ] **Step 1: Fix frontend agent role paths**

Edit `.opencode/agents/flowbit-frontend-engineer.md` so these lines read exactly:

```md
- Next.js pages and layouts (`app/`)
- React components (`components/`)
- Client-side hooks (`hooks/`)
```

```md
- shadcn/ui components are added via `npx shadcn-ui add <component>`. Never edit files in `components/ui/` by hand.
```

- [ ] **Step 2: Fix architect agent Kanban path and boundary examples**

Edit `.opencode/agents/flowbit-architect.md` so these lines read exactly:

```md
4. `.opencode/contexts/kanban-6-practices-for-personal-use.md`
```

```md
- **System boundary decisions** — which layer owns what logic (`lib/`, `app/api/`, `components/`).
```

- [ ] **Step 3: Fix analyst agent Kanban path**

Edit `.opencode/agents/flowbit-analyst.md` so this line reads exactly:

```md
2. `.opencode/contexts/kanban-6-practices-for-personal-use.md`
```

- [ ] **Step 4: Fix reviewer agent spec path, Kanban path, and invariant wording**

Edit `.opencode/agents/flowbit-reviewer.md` so these lines read exactly:

```md
4. `.opencode/contexts/kanban-6-practices-for-personal-use.md`
5. The active feature spec from `.opencode/contexts/specs/feature-XX-*.md`
```

```md
4. **Flowbit philosophy** — does the implementation serve the Kanban practice and personal-use interpretation defined in `kanban-6-practices-for-personal-use.md`?
```

```md
| All DB access via lib/ | PASS/FAIL | |
```

```md
- Hardcoded hex values, `dark:` Tailwind variants, or direct Prisma imports outside `lib/` are always blocking violations.
```

- [ ] **Step 5: Verify no stale agent references remain**

Run: `rg -n "kanban-6-practices-for-personal\.md|\.opencode/contexts/feature-|src/app/|src/components/|src/hooks/|src/lib/|src/components/ui/|flowbit-forntend-engineer" "/home/deploy/projects/flowbit-ai-context/.opencode/agents"`
Expected: no matches

## Task 6: Run repository-wide verification searches

**Files:**
- Verify: `AGENTS.md`
- Verify: `.opencode/**`

- [ ] **Step 1: Check for stale singular context paths**

Run: `rg -n "\.opencode/context/" "/home/deploy/projects/flowbit-ai-context/AGENTS.md" "/home/deploy/projects/flowbit-ai-context/.opencode"`
Expected: no matches

- [ ] **Step 2: Check for stale `src/...` project-root references**

Run: `rg -n "src/app/|src/components/|src/hooks/|src/lib/|src/types/|src/components/ui/" "/home/deploy/projects/flowbit-ai-context/AGENTS.md" "/home/deploy/projects/flowbit-ai-context/.opencode"`
Expected: no matches, except intentional prose if any file explicitly says the optional `src/` root is not used

- [ ] **Step 3: Check for stale Kanban filename and typoed frontend agent name**

Run: `rg -n "kanban-6-practices-for-personal\.md|flowbit-forntend-engineer|\.opencode/contexts/feature-" "/home/deploy/projects/flowbit-ai-context/AGENTS.md" "/home/deploy/projects/flowbit-ai-context/.opencode"`
Expected: no matches

- [ ] **Step 4: Confirm the renamed frontend agent file is the only frontend agent doc**

Run: `ls "/home/deploy/projects/flowbit-ai-context/.opencode/agents"`
Expected: includes `flowbit-frontend-engineer.md` and does not include `flowbit-forntend-engineer.md`

- [ ] **Step 5: Inspect final working tree status**

Run: `git status --short -- "AGENTS.md" ".opencode"`
Expected: modified entries for the intended files only; because the repository has no initial commit yet, untracked-path output is acceptable if it is limited to the intended documentation tree

## Self-review checklist

- Spec coverage: this plan covers the approved rename, `AGENTS.md`, agents, commands, skills, and repo-wide verification.
- Placeholder scan: no placeholder markers or unresolved references remain in the plan.
- Type/name consistency: the canonical frontend filename is `flowbit-frontend-engineer.md`, the canonical Kanban file is `kanban-6-practices-for-personal-use.md`, and the canonical context directory is `.opencode/contexts/` throughout.
