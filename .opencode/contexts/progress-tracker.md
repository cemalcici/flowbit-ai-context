# Progress Tracker

Update this file after every meaningful implementation change.

## Current Phase

Phase 1 — Core system foundation

## Current Active Spec

`specs/feature-01-auth.md` — registration, sign-in, session persistence, protected routes.

## Roadmap Overview

- **Phase 1 — Core system foundation**
  - Focus: enabling access and core board behavior
  - Practices advanced: P1 is foundational in Phase 1; P4 is directly advanced in Phase 1; P2 has WIP visibility in Phase 1 with enforcement later; P3 has data foundations in Phase 1 with analysis later; P6 has editable structures in Phase 1 with self-evaluation later; P5 belongs to Phase 3.
  - Specs:
    1. `specs/feature-01-auth.md`
    2. `specs/feature-02-board.md`
    3. `specs/feature-03-columns.md`
    4. `specs/feature-04-cards.md`
    5. `specs/feature-05-tags.md`
    6. `specs/feature-06-dod-templates.md`
    7. `specs/feature-07-notes.md`
- **Phase 2 — Flow discipline and analysis**
  - Focus: deeper Practice 2 and Practice 3 capabilities
  - Specs to be defined when the phase opens.
- **Phase 3 — Feedback loops and self-evolution**
  - Focus: Practice 5 and fuller Practice 6 support
  - Specs to be defined when the phase opens.

## Completed Specs

- None yet. *(Feature spec implementation has not begun. All seven feature specs are listed in `## Roadmap Overview` below.)*

Context files completed:
- `project-overview.md` — product scope, goals, core user flow, and success criteria defined.
- `architecture.md` — stack, system boundaries, storage model, auth model, and invariants defined.
- `ui-context.md` — theme, color tokens (light + dark), typography, border radius scale, layout patterns, and icon rules defined.
- `code-standards.md` — TypeScript, Next.js, error handling, styling, API route, data/storage, and file organisation rules defined.
- `ai-workflow-rules.md` — agent protocol, scoping rules, split criteria, and completion checklist defined.
- `kanban-6-practices-for-personal-use.md` — Kanban's six practices interpreted for individual use; philosophical foundation of Flowbit and version coverage map defined.

## In Progress

- None.

## Next Up

- `specs/feature-02-board.md` — board creation, onboarding wizard, board meta panel.

## Open Questions

- None.

## Recent Context Decisions

- **Single master board per user**: Each user has exactly one board in this version. Multiple boards are out of scope.
- **File storage for notes**: Card note content and embedded image assets are stored as Markdown files on disk (or S3-compatible object storage), not in the database. The database holds only the file path reference. Directory structure: `/notes/{userId}/{cardId}/note.md` and `/notes/{userId}/{cardId}/assets/{filename}`.
- **Storage abstraction layer**: All file reads and writes go through `lib/storage.ts`. The active backend (local filesystem or S3-compatible) is selected via environment variables.
- **Tag system**: Tags follow `#namespace/value` format, max two levels. Created inline on cards, autocompleted from existing tags. Tags with zero card references are deleted automatically at the database level. Board filter uses AND logic across selected tags.
- **Auth**: NextAuth.js (Auth.js v5) with email/password credentials. Self-hostable — no third-party auth service dependency.
- **Dark mode**: Implemented via `[data-theme="dark"]` on `<html>` and CSS custom properties. Tailwind `dark:` variant is not used.
- **Error handling**: Try/catch on the server side. Route handlers return structured `{ error: { code, message } }` JSON. Next.js `error.tsx` boundaries handle unexpected rendering errors.
- **Project structure**: Next.js App Router lives directly under `app/`. The optional `src/` root is intentionally not used. Route groups (`(group)`) organise routes without changing URLs, and private folders (`_folder`) hold non-routable colocated implementation files.
- **Context docs aligned with App Router**: Flowbit standardises on `app/` as the source root, removes `src/` references from context rules, and documents route groups/private folders as the approved App Router organisation pattern.
