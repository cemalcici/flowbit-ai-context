# Feature 02 — Board

## Status

Ready

## Purpose

Create the user's single board and board-level definitions.

## Serves Practices

Practice 1, Practice 4, Practice 6.

## Dependencies

Feature 01 — Auth.

## Non-Goals

- Multiple boards per user.
- Board deletion.
- Board duplication or templates beyond the onboarding defaults.
- Sharing or exporting the board.

## Context

This feature implements the primary surface of Flowbit and is the direct expression of Kanban Practice 1 (Visualise the workflow). The board is not just a container for tasks — it is the user's personal workflow system. Setting it up is an act of self-definition.

Each user has exactly one board. The board is created during onboarding, immediately after registration. The onboarding flow is guided but light: three steps, all skippable, with defaults provided at every step.

This feature depends on Feature 01 (Auth). The board belongs to the authenticated user and is scoped to their `userId`.

## Scope

### In scope

- Onboarding flow: three-step wizard shown once, on first sign-in.
- Board creation: name, purpose statement, card type definitions.
- Board meta panel: editable after creation from the board view.
- Board-level policy notes: free-text field for the user's own rules.
- Persistent board: the board is loaded on every subsequent sign-in.

## Data Model

```prisma
model Board {
  id            String   @id @default(cuid())
  name          String
  purpose       String?
  policyNotes   String?
  cardTypeDefs  Json?    // { expedite: string, fixedDate: string, standard: string, intangible: string }
  createdAt     DateTime @default(now())
  updatedAt     DateTime @updatedAt

  userId        String   @unique
  user          User     @relation(fields: [userId], references: [id])

  columns       Column[]
}
```

`cardTypeDefs` stores the user's own written definitions for each card type as a JSON object. All fields are optional — the user may skip definitions during onboarding and fill them in later via the board meta panel.

## API Routes

| Method | Path          | Body                                        | Response          |
| ------ | ------------- | ------------------------------------------- | ----------------- |
| POST   | `/api/board`  | `{ name, purpose?, policyNotes?, cardTypeDefs? }` | `201` board object |
| GET    | `/api/board`  | —                                           | `200` board object |
| PATCH  | `/api/board`  | `{ name?, purpose?, policyNotes?, cardTypeDefs? }` | `200` board object |

- `GET /api/board` returns the authenticated user's board. Returns `404` if no board exists yet (user is in onboarding).
- All routes verify session and ownership before any operation.
- Input is validated with Zod before any database call.

## UI

### `/setup` — Onboarding wizard

Shown once, immediately after registration. A centred, single-column step-by-step flow. Progress is indicated by a simple step counter (e.g. "1 / 3") at the top. Each step has a "Continue" button and a "Skip" link. Skipping a step saves no data for that step and advances to the next.

**Step 1 — Name your board**

- Heading: "What would you like to call your board?"
- Subtext: "This is your master board — the single place where all your work lives."
- Input: board name (placeholder: "My Board").
- Continue saves the board name and advances to Step 2.
- Skip uses "My Board" as the default name.

**Step 2 — Define your card types**

- Heading: "What do these card types mean to you?"
- Subtext: "Flowbit uses four card types to help you prioritise. Write what each one means in your own words — you can always change these later."
- Four labelled text areas, one per card type. Each has a colour accent matching its type and a short hint:
  - Expedite (red) — hint: "e.g. A crisis that needs immediate attention, no matter what."
  - Fixed-date (amber) — hint: "e.g. A deadline I cannot miss."
  - Standard (indigo) — hint: "e.g. Everyday work that flows at its own pace."
  - Intangible (green) — hint: "e.g. Investment in the future — no immediate return."
- All four fields are optional.
- Continue saves any filled definitions and advances to Step 3.
- Skip advances without saving.

**Step 3 — Set up your first columns**

- Heading: "Set up your workflow columns."
- Subtext: "We've suggested a starting point based on Kanban principles. Feel free to rename or remove any column — this is your system."
- Displays the six default columns as editable name chips, in order: Backlog, Bu Hafta, Bugün, Devam Eden, Beklemede, Bitti.
- User can rename any column inline.
- User can remove a column by clicking an × icon next to it.
- User cannot add columns here — that is done from the board view.
- Continue creates the board's columns with the current names and redirects to `/board`.
- Skip creates all six default columns as-is and redirects to `/board`.

### `/board` — Board view (top bar and board meta panel)

The board view itself (columns and cards) is built in Feature 03 and
Feature 04. This feature delivers:

**Top bar**

- Fixed, 48px height, `--bg-surface` background, bottom border.
- Left: board name (editable inline on click).
- Right: "Board settings" button (opens board meta panel).

**Board meta panel**

- Slides in from the right as a side panel (480px wide).
- Contains all board-level fields, all editable inline:
  - Board name
  - Purpose statement (textarea)
  - Card type definitions (four labelled textareas, same as onboarding Step 2)
  - Policy notes (textarea — user's own rules, e.g. "I never start a new card without writing the DoD first.")
- Changes are saved on blur (no explicit save button).
- Panel is closed with an × button or by clicking outside.

## Acceptance Criteria

1. After registration, the user is redirected to `/setup` and sees the three-step onboarding wizard.
2. The user can complete all three steps and land on `/board` with their board name, card type definitions, and columns saved correctly.
3. The user can skip any individual step; skipped steps use defaults and do not block progress.
4. On subsequent sign-ins, the user is redirected directly to `/board` — the onboarding wizard is never shown again.
5. The user can open the board meta panel from the top bar and edit the board name, purpose, card type definitions, and policy notes.
6. All edits in the board meta panel are persisted on blur.
7. The board is scoped to the authenticated user — no other user can read or modify it.
8. `npm run build` passes with no type errors.