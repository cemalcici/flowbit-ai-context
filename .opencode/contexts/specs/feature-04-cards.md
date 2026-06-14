# Feature 04 — Cards

## Status

Ready

## Purpose

Represent and move work items with DoD and card metadata.

## Serves Practices

Practice 1, Practice 4; foundational support for Practice 3 and Practice 6.

## Dependencies

Feature 03 — Columns.

## Non-Goals

- DoD templates (Feature 06).
- Tags (Feature 05).
- Card notes rich-text editor (Feature 07).
- Card archiving.
- Card duplication.
- Card activity log or history.

## Context

Cards are the atomic unit of work in Flowbit. A card represents a single
task, responsibility, or intention. Beyond a title and description, each
card carries a type (which encodes priority and urgency), a Definition of
Done checklist, and optional metadata. The card face is designed for fast
scanning; the card detail panel is designed for deep editing.

This feature is the core implementation of Kanban Practice 1 (Visualise
the workflow) and Practice 4 (Make process policies explicit) at the card
level. The DoD checklist is the user's personal commitment to what "done"
means for each piece of work.

This feature depends on Feature 03 (Columns). Cards belong to a column,
which belongs to a board, scoped to the authenticated user.

## Scope

### In scope

- Create a card via an inline quick-add form (title only, required).
- Edit all card fields via the card detail panel.
- Delete a card with confirmation.
- Card face: title, card type accent, tag chips, DoD progress bar.
- Card detail panel: all fields editable inline.
- Card types: Expedite, Fixed-date, Standard, Intangible.
- DoD checklist: two-level depth (items and sub-items).
- Drag-and-drop card movement between columns and within a column.
- Optimistic updates for drag-and-drop.

## Data Model

```prisma
model Card {
  id          String      @id @default(cuid())
  title       String
  description String?
  cardType    CardType    @default(STANDARD)
  order       Int
  estimatedDuration String?
  deadline    DateTime?
  dod         Json?       // DodItem[]
  createdAt   DateTime    @default(now())
  updatedAt   DateTime    @updatedAt
  enteredColumnAt DateTime @default(now())

  columnId    String
  column      Column      @relation(fields: [columnId], references: [id])

  tags        CardTag[]
  noteFile    NoteFile?
}

enum CardType {
  EXPEDITE
  FIXED_DATE
  STANDARD
  INTANGIBLE
}
```

### DoD JSON structure

```typescript
type DodItem = {
  id: string
  text: string
  done: boolean
  subItems: {
    id: string
    text: string
    done: boolean
  }[]
}
```

Maximum two levels of depth. Sub-items cannot have their own sub-items.

`enteredColumnAt` records when the card last moved into its current
column. Used for future flow metrics (Feature — Flow Analytics).

`order` is a zero-based integer within the column. When cards are
reordered or moved between columns, all affected `order` values are
updated in a single transaction.

## API Routes

| Method | Path                        | Body                                                                 | Response           |
| ------ | --------------------------- | -------------------------------------------------------------------- | ------------------ |
| POST   | `/api/cards`                | `{ columnId, title }`                                                | `201` card object  |
| GET    | `/api/cards/:id`            | —                                                                    | `200` card object  |
| PATCH  | `/api/cards/:id`            | `{ title?, description?, cardType?, estimatedDuration?, deadline?, dod? }` | `200` card object |
| PATCH  | `/api/cards/:id/move`       | `{ columnId, order }`                                                | `200` card object  |
| PATCH  | `/api/cards/reorder`        | `{ columnId, orderedIds: string[] }`                                 | `200` card list    |
| DELETE | `/api/cards/:id`            | —                                                                    | `204`              |

- All routes verify session and board ownership before any operation.
- `PATCH /api/cards/:id/move` updates `columnId`, `order`, and
  `enteredColumnAt` in a single transaction.
- `PATCH /api/cards/reorder` updates all `order` values within a column
  in a single transaction.
- Input is validated with Zod before any database call.

## UI

### Card face

Displayed inside its column. Fixed width (fills column). Contains:

- Left-edge accent bar (3px, card type colour — see `ui-context.md`).
- Card title (13px, weight 500, `--text-primary`).
- Tag chips row (shown in Feature 05; placeholder space reserved).
- DoD progress bar: 2px height, `--accent-primary` fill, full width,
  shows percentage of completed DoD items. Hidden if no DoD items exist.
- DoD label: `X / Y DoD` in micro text (`--text-muted`).

Clicking anywhere on the card face opens the card detail panel.

### Inline quick-add form

- Triggered by the "+ Add card" affordance at the bottom of each column.
- Renders as a card-shaped input field inside the column, below existing
  cards.
- Single text input: card title (required, placeholder: "Card title…").
- "Add" button (or Enter key): creates the card with `cardType: STANDARD`
  and appends it at the bottom of the column.
- "Cancel" (or Escape key): dismisses the form without creating a card.
- After creation, the new card appears immediately (optimistic update).
  The quick-add form remains open for rapid successive card creation.

### Card detail panel

Slides in from the right (`480px` wide). All fields editable inline.
Opened by clicking a card face or after card creation when the user
clicks the card.

**Header**
- Card type selector: four pill buttons (Expedite, Fixed-date, Standard,
  Intangible), each with its colour accent. Selecting one updates
  `cardType` immediately.
- Current column name displayed as read-only context (muted label).

**Body fields (in order)**
- Title (large text input, weight 500).
- Description (textarea, optional, placeholder: "Add a description…").
- Estimated duration (text input, optional, placeholder: "e.g. 2h").
- Deadline (date picker, optional).

**Definition of Done section**
- Section label: "Definition of done".
- Checklist rendered as a two-level tree:
  - Top-level items: checkbox + text input + "Add sub-item" link +
    drag handle + delete icon.
  - Sub-items (indented): checkbox + text input + drag handle +
    delete icon.
- "Add item" button at the bottom of the list.
- Checking/unchecking any item updates the DoD progress bar on the
  card face in real time.
- Items and sub-items can be reordered by drag-and-drop within their
  level.
- Maximum two levels — "Add sub-item" is hidden on sub-items.
- All changes are auto-saved on blur or checkbox toggle.

**Footer**
- "Delete card" link (destructive, bottom of panel).
- Clicking triggers a confirmation dialog: "Delete this card? This
  cannot be undone." Two buttons: "Delete" and "Cancel".

### Card drag-and-drop

- Implemented with `dnd-kit`.
- Cards can be dragged vertically within a column to reorder.
- Cards can be dragged horizontally to a different column.
- While dragging, the dragged card is rendered at reduced opacity.
- A drop indicator line shows the target position within the destination
  column.
- On drop: `PATCH /api/cards/:id/move` is called. Optimistic update is
  applied immediately; reverted on error.
- WIP counter on the destination column updates immediately on drop.

### Card type colour accents

| Card type  | Accent colour | Value     |
| ---------- | ------------- | --------- |
| Expedite   | Red           | `#EF4444` |
| Fixed-date | Amber         | `#EAB308` |
| Standard   | Indigo        | `#6366F1` |
| Intangible | Green         | `#22C55E` |

These values are fixed and do not invert in dark mode (see
`ui-context.md`).

## Acceptance Criteria

1. A user can create a card by typing a title in the quick-add form
   and pressing Enter or clicking "Add". The card appears at the bottom
   of the column immediately.
2. A user can open the card detail panel by clicking a card face and
   edit all fields. All changes persist on blur.
3. Changing the card type updates the left-edge accent colour on the
   card face immediately.
4. A user can add DoD items and sub-items (max two levels). Checking
   an item updates the progress bar on the card face in real time.
5. A user can drag a card to a different position within the same column.
   The new order persists after a page reload.
6. A user can drag a card to a different column. The card appears in
   the destination column, the WIP counters on both columns update
   immediately, and the change persists after a page reload.
7. A user can delete a card from the card detail panel after confirming
   the deletion dialog. The card is removed from the board immediately.
8. All card data is scoped to the authenticated user's board — no other
   user can read or modify it.
9. `npm run build` passes with no type errors.