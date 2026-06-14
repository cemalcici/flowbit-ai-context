# Feature 06 — DoD Templates

## Status

Ready

## Purpose

Reuse personal definitions of done across similar tasks.

## Serves Practices

Practice 4, Practice 6.

## Dependencies

Feature 04 — Cards.

## Non-Goals

- Template sharing between users.
- Template versioning or history.
- Default templates applied automatically on card creation.
- Template categories or folders.

## Context

Definition of Done templates allow the user to save a reusable checklist
and apply it to any card. This eliminates repetitive DoD entry for tasks
that share the same completion criteria — for example, every research
task might have the same three-item checklist.

Template creation happens in context: the user saves a card's existing
DoD as a template from the card detail panel. Template management
(renaming, editing, deleting) happens from a dedicated template management
screen, keeping the card detail panel focused on the task at hand.

This feature supports Kanban Practice 4 (Make process policies explicit)
by making the user's personal definition of "done" reusable and
consistent across similar tasks.

This feature depends on Feature 04 (Cards). Templates are scoped to the
authenticated user's board.

## Scope

### In scope

- Save a card's current DoD checklist as a named template from the card
  detail panel.
- Apply a saved template to any card from the card detail panel.
- Template management screen: list, rename, edit, and delete templates.
- Applying a template replaces the card's current DoD (with confirmation
  if the card already has DoD items).

## Data Model

```prisma
model DodTemplate {
  id        String   @id @default(cuid())
  name      String
  items     Json     // DodItem[] — same structure as Card.dod
  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt

  boardId   String
  board     Board    @relation(fields: [boardId], references: [id])
}
```

`items` uses the same `DodItem[]` JSON structure as `Card.dod` (defined
in Feature 04). When a template is applied to a card, the items are deep-
copied and each item and sub-item receives a new `id` — the template
itself is never mutated by card-level changes.

## API Routes

| Method | Path                          | Body                          | Response               |
| ------ | ----------------------------- | ----------------------------- | ---------------------- |
| POST   | `/api/dod-templates`          | `{ name, items }`             | `201` template object  |
| GET    | `/api/dod-templates`          | —                             | `200` template list    |
| GET    | `/api/dod-templates/:id`      | —                             | `200` template object  |
| PATCH  | `/api/dod-templates/:id`      | `{ name?, items? }`           | `200` template object  |
| DELETE | `/api/dod-templates/:id`      | —                             | `204`                  |

- All routes verify session and board ownership before any operation.
- `POST /api/dod-templates` validates that `items` conforms to the
  `DodItem[]` structure and that `name` is non-empty.
- Deleting a template does not affect any card that previously had the
  template applied — card DoD data is a copy, not a reference.
- Input is validated with Zod before any database call.

## UI

### Card detail panel — save as template

- A "Save as template" link appears below the DoD section, visible only
  when the card has at least one DoD item.
- Clicking opens a small inline popover with a single text input:
  "Template name" (placeholder: "e.g. Research task").
- "Save" button creates the template from the card's current DoD items.
  The popover closes on success and a brief confirmation message appears
  ("Template saved").
- "Cancel" dismisses the popover without saving.
- If the card has no DoD items, the "Save as template" link is hidden.

### Card detail panel — apply template

- An "Apply template" link appears below the DoD section label, always
  visible (even if no DoD items exist yet).
- Clicking opens a dropdown listing all saved templates, sorted
  alphabetically. Each entry shows the template name and the number of
  items (e.g. "Research task · 3 items").
- Selecting a template:
  - If the card has no existing DoD items: applies the template
    immediately, no confirmation needed.
  - If the card already has DoD items: shows a confirmation dialog —
    "Applying this template will replace your current DoD items. Continue?"
    Two buttons: "Apply template" and "Cancel".
- After applying, the DoD checklist on the card detail panel updates
  immediately. All applied items start as unchecked regardless of their
  state in the template.
- If no templates exist yet, the dropdown shows an empty state:
  "No templates yet. Save a card's DoD as a template to get started."

### Template management screen — `/templates`

Accessible from the top bar via a "Templates" link (or icon button).
Full-page view, not a side panel.

**Layout**
- Page heading: "DoD templates".
- A list of all saved templates. Each row shows:
  - Template name (editable inline on click).
  - Item count (muted label, e.g. "3 items").
  - "Edit" button — opens the template editor below the row (inline
    expand, not a separate page).
  - "Delete" button (destructive icon button) — opens a confirmation
    dialog before deletion.

**Inline template editor**
- Expands below the template row when "Edit" is clicked.
- Shows the full DoD checklist in the same two-level tree format as
  the card detail panel.
- All items and sub-items are editable inline.
- Items can be reordered by drag-and-drop within their level.
- Items and sub-items can be added or deleted.
- A "Rename template" text input at the top of the editor allows
  renaming.
- Changes are saved on blur or on clicking a "Save changes" button
  at the bottom of the editor.
- "Discard changes" link cancels any unsaved edits and collapses the
  editor.

**Delete confirmation dialog**
- Message: "Delete '[template name]'? Cards that already use this
  template will not be affected."
- Two buttons: "Delete template" and "Cancel".

**Empty state**
- If no templates exist: centred message — "No templates yet. Open a
  card, write a DoD, and save it as a template."

## Acceptance Criteria

1. A user can save a card's DoD as a named template from the card detail
   panel. The template appears in the template list immediately.
2. A user can apply a saved template to a card with no existing DoD
   items — the DoD is populated immediately without a confirmation dialog.
3. A user can apply a saved template to a card that already has DoD
   items — a confirmation dialog is shown and the DoD is replaced only
   after explicit confirmation.
4. Applied template items all start as unchecked, regardless of their
   state in the template definition.
5. Deleting a template does not affect any card that previously had
   the template applied.
6. A user can rename a template from the template management screen.
   The new name is reflected immediately in the card detail panel's
   "Apply template" dropdown.
7. A user can edit a template's items from the template management
   screen. Changes do not affect cards that previously had the template
   applied.
8. A user can delete a template from the template management screen
   after confirming the deletion dialog.
9. All template data is scoped to the authenticated user's board.
10. `npm run build` passes with no type errors.