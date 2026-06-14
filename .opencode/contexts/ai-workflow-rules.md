# AI Workflow Rules

## Approach

Build this project incrementally using a spec-driven workflow. The context
files (`project-overview.md`, `architecture.md`, `ui-context.md`,
`code-standards.md`, `ai-workflow-rules.md`, `kanban-6-practices-for-personal-use.md`,
`progress-tracker.md`) define product vision, system boundaries,
standards, roadmap structure, and current implementation state.
Feature specs (`feature-*.md`) define the behaviour and acceptance
criteria of one execution unit at a time. Always implement against these
specs — do not infer or invent behaviour that is not explicitly defined
in them.

Practice coverage may span multiple feature specs. Implementation,
however, proceeds one active feature unit at a time, following
`progress-tracker.md`. Do not begin a new feature unit until the
current one passes its acceptance criteria and `progress-tracker.md` has
been updated.

## Scoping Rules

- Work on one feature unit at a time, as defined by the active feature spec.
- Prefer small, verifiable increments over large speculative changes.
- Do not combine unrelated system boundaries in a single implementation step.
- Every increment must be testable end to end before moving on.
- Flowbit is delivered feature-first, but the roadmap is evaluated against
  all six Kanban practices. A single spec may advance more than one
  practice, and a single practice may require multiple specs across
  multiple phases.

## When to Split Work

Split an implementation step if it combines any of the following:

- A UI change and an API route change at the same time — implement the
  API first, verify it, then build the UI against it.
- Two or more independent feature specs — complete and verify one before
  touching the next.
- A storage layer change (Prisma schema, storage abstraction) and a
  business logic change in the same step — migrate the schema first,
  verify it, then implement the logic that depends on it.
- Any behaviour not clearly defined in the context files — stop, add an
  open question to `progress-tracker.md`, and resolve it before continuing.

If a change cannot be verified end to end quickly, the scope is too
broad — split it.

## Handling Missing Requirements

- Do not invent product behaviour not defined in the context files.
- If a requirement is ambiguous, add it as an open question in
  `progress-tracker.md` and resolve it in the relevant context file
  before implementing.
- If a context file and a feature spec contradict each other, the context
  file takes precedence. Flag the contradiction as an open question.
- Do not silently skip an acceptance criterion. If a criterion cannot be
  met, surface it as a blocker in `progress-tracker.md`.

## Protected Files

Do not modify the following unless explicitly instructed:

- `components/ui/*` — shadcn/ui generated components. Add new
  primitives via the shadcn CLI, do not edit generated files by hand.
- `prisma/migrations/*` — generated migration files. Never edit a
  migration file after it has been applied.
- All files in `public/` unless the task explicitly involves static assets.
- All context files (`project-overview.md`, `architecture.md`,
  `ui-context.md`, `code-standards.md`, `ai-workflow-rules.md`,
  `kanban-6-practices-for-personal-use.md`, `progress-tracker.md`) —
  these are updated only when a deliberate architectural or product
  decision is made, not as a side effect of implementation.

## Next.js Structure Rules

- The project uses the App Router directly under `app/`. Do not introduce
  an additional `src/` root unless the architecture context is updated
  first.
- A route becomes public only when a segment defines `page.tsx` or
  `route.ts`. Colocated implementation files may live inside the `app/`
  tree when they are kept in private folders such as `_components/` or
  `_lib/`.
- Use route groups (`(group)`) to organise related routes or scope layouts,
  loading states, and error boundaries without changing the URL path.

## Keeping Docs in Sync

Update `progress-tracker.md` after every meaningful implementation change.
Update the relevant context file when any of the following occur:

- A system architecture or boundary decision is made or changed.
- A storage model decision is made (e.g. what lives in the database vs
  file storage).
- A new code convention or standard is adopted.
- A feature's scope is expanded or reduced.

## Before Moving to the Next Feature Unit

All of the following must be true before marking a unit complete and
moving on:

1. The feature works end to end within the scope defined in its spec.
2. All acceptance criteria in the feature spec are met.
3. No invariant defined in `architecture.md` has been violated.
4. `progress-tracker.md` has been updated: the unit is marked complete,
   session notes are current, and any new open questions are recorded.
5. `npm run build` passes with no type errors or build warnings.
6. No hardcoded values, temporary hacks, or TODO comments remain in the
   code submitted for this unit.
