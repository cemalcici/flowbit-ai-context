<!-- BEGIN:nextjs-agent-rules -->
# This is NOT the Next.js you know

This version has breaking changes — APIs, conventions, and file structure may all differ from your training data. Read the relevant guide in `node_modules/next/dist/docs/` before writing any code. Heed deprecation notices.
<!-- END:nextjs-agent-rules -->

# Flowbit — Agent Context

This is a spec-driven project. Every implementation decision is governed by the context documents listed below. Read them in order before writing any code or making any architectural decision.

---

## Startup Checklist

Every session begins with the following steps, in order:

1. Run the `read-context` skill to load all context files and confirm the current project state.
2. Confirm the active feature unit from `progress-tracker.md`.
3. If any open question in `progress-tracker.md` is unresolved, do not begin implementation — resolve the question first.

---

## Context Files

Read in this order:

1. `.opencode/contexts/project-overview.md` — product definition, goals, features, and scope
2. `.opencode/contexts/architecture.md` — system structure, boundaries, storage model, and invariants
3. `.opencode/contexts/ui-context.md` — theme, color tokens, typography, layout patterns, and component conventions
4. `.opencode/contexts/code-standards.md` — TypeScript, Next.js, error handling, styling, API, and file organisation rules
5. `.opencode/contexts/ai-workflow-rules.md` — development workflow, scoping rules, split criteria, and delivery checklist
6. `.opencode/contexts/kanban-6-practices-for-personal-use.md` — the philosophical foundation of Flowbit; how each of Kanban's six practices is interpreted for individual use and which practices are covered in this version
7. `.opencode/contexts/progress-tracker.md` — current phase, completed work, open questions, and next steps

Update `.opencode/contexts/progress-tracker.md` after every meaningful implementation change. If implementation changes the architecture, scope, or standards documented in a context file, update the relevant file before continuing.

---

## Directory Structure

```
.opencode/
  agents/     # Specialized agent definitions (one .md per agent)
  commands/   # Slash commands for development workflow steps
  skills/     # Reusable skills available across agents
  contexts/   # Project context and feature spec documents
AGENTS.md     # This file — agent entry point
...           # Application source files
```

---

## Agents

All agents are `mode: subagent`. They are invoked via commands or `@mention` — none starts a session autonomously.

### `.opencode/agents/flowbit-analyst.md`

Analyses incoming feature requests and defines business requirements. Answers "what is needed and why" — never "how to build it".

- Read permissions only. No file writes or edits.
- Produces a structured analysis ending with "Ready for Architect review" when all open questions are resolved.
- If a request contradicts `project-overview.md`, flags it as out of scope.

### `.opencode/agents/flowbit-architect.md`

Makes implementation decisions after analyst approval. Answers "how to build it" — never writes application code.

- May edit context files (`architecture.md`, `progress-tracker.md`) when a decision changes the documented architecture.
- Produces a structured implementation plan ending with "Ready for implementation" when the plan is complete.
- Blocks implementation if any unresolved open question remains.

### `.opencode/agents/flowbit-frontend-engineer.md`

Implements UI components, pages, and client-side interactions.

- Full write and edit permissions for `app/`, `components/`, `hooks/`.
- Strict guardian of `ui-context.md`: no hardcoded hex values, no `dark:` Tailwind variants, no new radius values.
- Adds shadcn/ui components via `npx shadcn-ui add` only — never edits `components/ui/` by hand.
- Signals completion with "Frontend complete — ready for review."

### `.opencode/agents/flowbit-backend-engineer.md`

Implements API routes, business logic, database queries, and storage
operations.

- Full write and edit permissions for `app/api/`, `lib/`, `prisma/`.
- Responsible for Prisma schema changes and migrations. Migration workflow: `prisma validate` → `prisma migrate dev` → `prisma generate` — always before writing business logic that depends on the new schema.
- Enforces session check and `userId` scoping on every API route.
- Signals completion with "Backend complete — ready for frontend."

### `.opencode/agents/flowbit-reviewer.md`

Reviews completed feature implementations before they are marked done. Read-only — never writes or edits code.

- Checks spec compliance (all acceptance criteria), architecture invariants, code standards, and Flowbit philosophy alignment.
- Runs `npm run build` and `npm run lint` first — stops immediately if either fails.
- Ends every review with APPROVED or CHANGES REQUIRED. Never ambiguous.

---

## Commands

Invoke with `/command-name` in the OpenCode session. Commands that reference a feature spec accept the spec filename as `$ARGUMENTS` (e.g. `/new-feature feature-01-auth.md`).

### Development workflow (in order)

| Command | Agent | What it does |
|---|---|---|
| `/new-feature $ARGUMENTS` | analyst | Analyses the feature spec — clarifies requirements and open questions |
| `/implement-feature` | architect | Turns analyst output into an implementation plan |
| `/build-backend` | backend-engineer | Implements API, business logic, and schema changes |
| `/build-frontend` | frontend-engineer | Implements UI, components, and client-side interactions |
| `/review $ARGUMENTS` | reviewer | Reviews implementation against spec and context files |
| `/done` | architect | Updates `progress-tracker.md` and advances to the next feature |

---

## Skills

Skills are invoked by agents or directly in the session. Each skill lives in `.opencode/skills/<skill-name>/SKILL.md`.

| Skill | When to use |
|---|---|
| `read-context` | Start of every session — loads and summarises all context files |
| `check-invariants` | Before any review or completion — verifies all 7 architecture invariants |
| `update-tracker` | After reviewer approval — updates `progress-tracker.md` |
| `build-check` | Before review or done — runs `npm run build` and `npm run lint` |

---

## Documentation Search

When library documentation or API references are needed, use `context7` tools. Prefer `context7` over web search for library-specific questions (Next.js, Prisma, NextAuth.js, Tiptap, dnd-kit, shadcn/ui).

---

## Protected Files

Do not modify the following unless explicitly instructed:

- `.opencode/contexts/*.md` — updated only when an explicit architectural or product decision is made.
- `app/components/ui/*` — shadcn/ui generated components; add new primitives via the CLI only.
- `prisma/migrations/*` — never edit a migration file after it has been applied.
- `AGENTS.md` — updated only when the agent system itself changes.

---

## Before Marking Any Unit Complete

1. All acceptance criteria in the feature spec are met.
2. No invariant defined in `.opencode/contexts/architecture.md` has been violated — run the `check-invariants` skill.
3. `npm run build` passes with no type errors or warnings — run the `build-check` skill.
4. `.opencode/contexts/progress-tracker.md` has been updated — run the `update-tracker` skill.
5. No hardcoded values, temporary hacks, or TODO comments remain in the submitted code.
