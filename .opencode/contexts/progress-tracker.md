# Progress Tracker

Update this file after every meaningful implementation change.

## Current Phase

Ready to implement — all context files and feature specs are complete.

## Current Goal

Begin Feature 01 (Auth): registration, sign-in, session persistence,
and protected routes.

## Completed

- `project-overview.md` — product scope, goals, core user flow, and
  success criteria defined.
- `architecture.md` — stack, system boundaries, storage model, auth
  model, and invariants defined.
- `ui-context.md` — theme, color tokens (light + dark), typography,
  border radius scale, layout patterns, and icon rules defined.
- `code-standards.md` — TypeScript, Next.js, error handling, styling,
  API route, data/storage, and file organisation rules defined.
- `ai-workflow-rules.md` — agent protocol, scoping rules, split
  criteria, and completion checklist defined.
- `kanban-6-practices-for-personal-use.md` — Kanban's six practices
  interpreted for individual use; philosophical foundation of Flowbit
  and version coverage map defined.
- `specs/feature-01-auth.md` — auth spec: registration, sign-in, session,
  protected routes.
- `specs/feature-02-board.md` — board spec: onboarding wizard (3 steps,
  skippable), board creation, board meta panel.
- `specs/feature-03-columns.md` — column spec: create, rename, reorder
  (drag-and-drop), delete, WIP counter, column meta panel.
- `specs/feature-04-cards.md` — card spec: inline quick-add, card detail
  panel, card types, DoD checklist, drag-and-drop movement.
- `specs/feature-05-tags.md` — tag spec: inline creation, autocomplete,
  AND-logic board filter, automatic cleanup.
- `specs/feature-06-dod-templates.md` — DoD template spec: save from card,
  apply to card, template management screen.
- `specs/feature-07-notes.md` — notes spec: Tiptap rich-text editor, file
  storage, image assets, Notes view with full-text search.

## In Progress

- None.

## Next Up

- Begin implementation, in order:
  1. `specs/feature-01-auth.md` — registration, sign-in, session persistence.
  2. `specs/feature-02-board.md` — board creation, onboarding wizard, board meta panel.
  3. `specs/feature-03-columns.md` — column management, WIP counter display, drag-and-drop reorder.
  4. `specs/feature-04-cards.md` — card creation, card types, DoD checklist, drag-and-drop movement.
  5. `specs/feature-05-tags.md` — tag system, autocomplete, board filter.
  6. `specs/feature-06-dod-templates.md` — DoD template save, apply, and management screen.
  7. `specs/feature-07-notes.md` — rich-text notes, file storage, notes view and search.

## Open Questions

- None at this stage.

## Architecture Decisions

- **Single master board per user**: Each user has exactly one board in
  this version. Multiple boards are out of scope.
- **File storage for notes**: Card note content and embedded image assets
  are stored as Markdown files on disk (or S3-compatible object storage),
  not in the database. The database holds only the file path reference.
  Directory structure: `/notes/{userId}/{cardId}/note.md` and
  `/notes/{userId}/{cardId}/assets/{filename}`.
- **Storage abstraction layer**: All file reads and writes go through
  `lib/storage.ts`. The active backend (local filesystem or
  S3-compatible) is selected via environment variables.
- **Tag system**: Tags follow `#namespace/value` format, max two levels.
  Created inline on cards, autocompleted from existing tags. Tags with
  zero card references are deleted automatically at the database level.
  Board filter uses AND logic across selected tags.
- **Auth**: NextAuth.js (Auth.js v5) with email/password credentials.
  Self-hostable — no third-party auth service dependency.
- **Dark mode**: Implemented via `[data-theme="dark"]` on `<html>` and
  CSS custom properties. Tailwind `dark:` variant is not used.
- **Error handling**: Try/catch on the server side. Route handlers return
  structured `{ error: { code, message } }` JSON. Next.js `error.tsx`
  boundaries handle unexpected rendering errors.
- **Project structure**: Next.js App Router lives directly under `app/`.
  The optional `src/` root is intentionally not used. Route groups
  (`(group)`) organise routes without changing URLs, and private folders
  (`_folder`) hold non-routable colocated implementation files.

## Session Notes

- Context docs were aligned with the Next.js project-structure guidance:
  Flowbit standardises on `app/` as the source root, removes `src/`
  references from context rules, and documents route groups/private
  folders as the approved App Router organisation pattern.
