# Feature 03 — Columns

## Status

Ready

## Purpose

Define workflow stages, WIP visibility, and column policies.

## Serves Practices

Practice 1, Practice 2, Practice 4.

## Dependencies

Feature 02 — Board.

## Non-Goals

- WIP limit enforcement (blocking card movement when limit is exceeded) — visual indicator only in this version.
- Column archiving.
- Column-level analytics or metrics.

## Context

Columns are the structural backbone of the Kanban board. Each column
represents a stage in the user's personal workflow. In Flowbit, a column
is not just a visual container — it carries meta information that the
user authors: a purpose description, a transition policy, and an optional
WIP limit. This is the direct implementation of Kanban Practice 1
(Visualise the workflow) and lays the groundwork for Practice 4 (Make
process policies explicit).

This feature depends on Feature 02 (Board). Columns belong to a board
and are scoped to the authenticated user via the board's `userId`.

## Scope

### In scope

- Create, rename, reorder (drag-and-drop), and delete columns.
- Each column carries: name, order, purpose description, transition
  policy (plain text), and optional WIP limit.
- WIP counter displayed on column header: current card count / limit.
- Three WIP visual states: within limit, at limit, over limit.
- Column meta panel: editable side panel for purpose, policy, and WIP
  limit.
- Columns with cards cannot be deleted without confirmation.

## Data Model

```prisma
model Column {
  id             String   @id @default(cuid())
  name           String
  order          Int
  purpose        String?
  transitionPolicy String?
  wipLimit       Int?
  createdAt      DateTime @default(now())
  updatedAt      DateTime @updatedAt

  boardId        String
  board          Board    @relation(fields: [boardId], references: [id])

  cards          Card[]
}
```

`order` is a zero-based integer. When columns are reordered, all affected
`order` values are updated in a single transaction.

## API Routes

| Method | Path                        | Body                                                     | Response             |
| ------ | --------------------------- | -------------------------------------------------------- | -------------------- |
| POST   | `/api/columns`              | `{ name, purpose?, transitionPolicy?, wipLimit? }`       | `201` column object  |
| PATCH  | `/api/columns/:id`          | `{ name?, purpose?, transitionPolicy?, wipLimit? }`      | `200` column object  |
| PATCH  | `/api/columns/reorder`      | `{ orderedIds: string[] }`                               | `200` column list    |
| DELETE | `/api/columns/:id`          | —                                                        | `204`                |

- All routes verify session and board ownership before any operation.
- `PATCH /api/columns/reorder` receives the full ordered array of column
  IDs and updates all `order` values in a single Prisma transaction.
- `DELETE /api/columns/:id` returns `400` if the column contains cards,
  unless the request includes `{ force: true }` — which triggers a
  confirmation dialog on the client before the request is sent.
- Input is validated with Zod before any database call.

## UI

### Board view — column layout

- Columns are laid out horizontally with a fixed width of `240px` each
  and a `12px` gap.
- The column area scrolls horizontally if the total width exceeds the
  viewport.
- Each column scrolls independently if its card count exceeds the
  viewport height.
- An "Add column" button sits at the end of the column row, styled as
  a dashed outlined card (`240px` wide).

### Column header

- Displays: order number (muted, small), column name, WIP badge.
- WIP badge format: `current / limit` (e.g. `2 / 3`). If no limit is
  set, displays only the current count (e.g. `2`).
- WIP badge visual states (using tokens from `ui-context.md`):
  - Within limit (`current < limit`): `--state-success-subtle` bg,
    `--state-success-text` text.
  - At limit (`current === limit`): `--state-warning-subtle` bg,
    `--state-warning-text` text.
  - Over limit (`current > limit`): `--state-error-subtle` bg,
    `--state-error-text` text.
  - No limit set: `--bg-surface-raised` bg, `--text-muted` text.
- Clicking the column header opens the column meta panel.
- Column header is the drag handle for reordering. A drag-grab cursor
  is shown on hover.

### Column meta panel

- Slides in from the right as a side panel (`480px` wide), replacing
  the board meta panel if it is open.
- Contains all column-level fields, all editable inline:
  - Column name (text input).
  - Purpose description (textarea) — "What does this stage mean in
    your workflow?"
  - Transition policy (textarea) — "What must be true before a card
    enters this column?"
  - WIP limit (number input, min 1, optional) — "How many cards can
    be active here at once?"
- Changes are saved on blur.
- A "Delete column" button sits at the bottom of the panel, styled
  as a destructive action. Clicking it opens a confirmation dialog
  if the column contains cards.
- Panel is closed with an × button or by clicking outside.

### Add column

- Clicking "Add column" opens an inline form inside the dashed
  placeholder card.
- Fields: column name (required), purpose (optional).
- "Add" button creates the column and appends it at the end of the
  row. "Cancel" dismisses the form.
- After creation, the column meta panel opens automatically so the
  user can complete the transition policy and WIP limit.

### Column reorder

- Drag-and-drop is implemented with `dnd-kit`.
- Columns can be dragged horizontally by their header.
- While dragging, the dragged column is rendered at reduced opacity
  and a drop indicator shows the target position.
- On drop, `PATCH /api/columns/reorder` is called with the new order.
  Optimistic update is applied immediately; reverted on error.

### Delete confirmation dialog

- Shown when the user attempts to delete a column that contains cards.
- Message: "This column contains [n] card(s). Deleting it will also
  delete all cards inside. This cannot be undone."
- Two buttons: "Delete column and cards" (destructive) and "Cancel".
- Deletion is only sent to the API after explicit confirmation.

## Acceptance Criteria

1. A user can create a new column with a name and optional purpose,
   and it appears at the end of the board.
2. A user can rename a column, update its purpose, transition policy,
   and WIP limit from the column meta panel. All changes persist on blur.
3. A user can reorder columns by dragging. The new order is reflected
   immediately and persists after a page reload.
4. The WIP badge displays the correct count and updates immediately
   when cards are added or moved.
5. The WIP badge shows the correct visual state (within limit, at
   limit, over limit) based on the column's WIP limit setting.
6. A user can delete an empty column without a confirmation dialog.
7. A user attempting to delete a column with cards sees a confirmation
   dialog and the column is deleted only after explicit confirmation.
8. All column data is scoped to the authenticated user's board — no
   other user can read or modify it.
9. `npm run build` passes with no type errors.