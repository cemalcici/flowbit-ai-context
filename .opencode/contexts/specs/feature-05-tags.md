# Feature 05 — Tags

## Status

Ready

## Purpose

Filter the board by context-specific tags.

## Serves Practices

Practice 1.

## Dependencies

Feature 04 — Cards.

## Non-Goals

- Tag renaming or bulk editing across cards.
- Custom filter logic beyond AND (saved filters planned for a future version).
- Tag colours chosen by the user.
- Nested tags beyond two levels.
- Tag management screen.

## Context

Tags are the primary context-switching mechanism in Flowbit. Because the
user manages all areas of their life on a single master board, tags allow
them to filter the board to a specific context — for example, showing
only work-hours tasks, or only cards belonging to a specific project.

Tags follow a two-level hierarchical format (`#namespace/value`) and are
created inline while editing a card. There is no separate tag management
screen. Tags with zero card references are deleted automatically at the
database level.

This feature supports Kanban Practice 1 (Visualise the workflow) by
letting the user see only the work relevant to their current context.

This feature depends on Feature 04 (Cards). Tags are attached to cards
and filtered at the board level.

## Scope

### In scope

- Inline tag creation and editing on the card detail panel.
- Two-level hierarchical tag format: `#namespace/value`.
- Autocomplete suggestions from existing tags while typing.
- Multiple tags per card.
- Board-level tag filter: dropdown in the top bar, AND logic.
- Cards without all selected tags are hidden when a filter is active.
- Automatic cleanup: tags with zero card references are deleted from
  the database.
- Tag chips displayed on the card face.

## Data Model

```prisma
model Tag {
  id        String    @id @default(cuid())
  name      String    // full tag string, e.g. "#areas/work"
  boardId   String
  board     Board     @relation(fields: [boardId], references: [id])

  cards     CardTag[]

  @@unique([name, boardId])
}

model CardTag {
  cardId    String
  tagId     String
  card      Card      @relation(fields: [cardId], references: [id], onDelete: Cascade)
  tag       Tag       @relation(fields: [tagId], references: [id])

  @@id([cardId, tagId])
}
```

Tag names are stored as the full string including the `#` prefix and
the `/` separator (e.g. `#areas/work`, `#time-block/8-17`). This makes
querying and display straightforward without requiring reconstruction.

**Automatic tag cleanup:** When a `CardTag` record is deleted (because
a tag is removed from a card or the card itself is deleted), a database-
level check removes any `Tag` record that has zero remaining `CardTag`
references. This is enforced in `lib/tags.ts`, not at the database
trigger level, by running a cleanup query after every card update or
deletion that removes tags.

## API Routes

| Method | Path                      | Body                        | Response              |
| ------ | ------------------------- | --------------------------- | --------------------- |
| GET    | `/api/tags`               | —                           | `200` tag list        |
| PATCH  | `/api/cards/:id/tags`     | `{ tagNames: string[] }`    | `200` card object     |

- `GET /api/tags` returns all tags for the authenticated user's board,
  sorted alphabetically. Used to populate autocomplete suggestions.
- `PATCH /api/cards/:id/tags` receives the full desired tag list for the
  card. It creates new `Tag` records for any tag names not yet in the
  database, creates or deletes `CardTag` join records to match the new
  list, and runs tag cleanup for any tags that may now have zero
  references.
- All routes verify session and board ownership before any operation.
- Tag name format is validated with Zod: must match
  `^#[a-z0-9-]+\/[a-z0-9-]+$`. Invalid tag names are rejected with
  `400`.

## UI

### Tag input — card detail panel

Located below the description field in the card detail panel.

- Displays existing tags on the card as removable chips. Each chip shows
  the full tag name in `--font-mono` and has an × icon to remove it.
- A text input sits after the chips (placeholder: "Add tag…").
- As the user types, a dropdown appears below the input showing matching
  existing tags from the board (filtered by the typed string, case-
  insensitive). Up to 8 suggestions shown.
- Pressing Enter or clicking a suggestion adds the tag to the card.
- If the typed string matches the format `#namespace/value` exactly and
  does not exist yet, it appears as a "Create #namespace/value" option
  at the top of the dropdown.
- Pressing Backspace on an empty input removes the last chip.
- Tags are saved immediately on addition or removal (no blur required).
- Invalid format: if the user presses Enter with a string that does not
  match `#namespace/value`, the input shakes briefly and shows a hint:
  "Use format #namespace/value, e.g. #areas/work".

### Tag chips — card face

- Displayed below the card title on the card face.
- Each chip shows the full tag name in `--font-mono`, 11px, with
  `--accent-subtle` background and `--accent-text` text colour.
- If more than three tags exist on a card, show the first two chips and
  a `+N` overflow chip (e.g. `+2`). Hovering the overflow chip shows
  a tooltip with the remaining tag names.
- Chips are not interactive on the card face (clicking the card opens
  the detail panel).

### Tag filter — top bar

- A "Filter" button sits in the top bar, right of centre.
- Clicking the button opens a dropdown panel below it.
- The dropdown lists all tags on the board, grouped by namespace
  (e.g. all `#areas/*` tags together, all `#time-block/*` tags together).
- Each tag has a checkbox. Selecting multiple tags applies AND logic.
- While a filter is active, the "Filter" button shows a filled indicator
  and the count of active filters (e.g. "Filter · 2").
- Cards that do not carry all selected tags are hidden entirely (not
  faded — removed from the DOM flow so the column height adjusts).
- WIP counters on column headers reflect only the visible (unfiltered)
  card count while a filter is active.
- A "Clear filter" link appears at the top of the dropdown when any
  tag is selected. Clicking it deselects all tags and restores the full
  board.
- Closing the dropdown (clicking outside or pressing Escape) does not
  clear the active filter.
- The active filter is stored in client-side state only — it does not
  persist across page reloads.

## Acceptance Criteria

1. A user can type a tag in the format `#namespace/value` in the card
   detail panel and add it to the card. The tag appears as a chip on
   the card face immediately.
2. Existing tags appear as autocomplete suggestions while the user types.
   Selecting a suggestion adds the tag without requiring Enter.
3. A user can remove a tag from a card by clicking the × on the chip.
   The tag is removed immediately.
4. A tag that is removed from its last card is no longer returned by
   `GET /api/tags` and no longer appears in autocomplete suggestions.
5. A user can open the filter dropdown from the top bar and select one
   or more tags. Only cards carrying all selected tags remain visible.
   All other cards are hidden.
6. The WIP counter on each column reflects the count of visible cards
   only while a filter is active.
7. Clearing the filter restores all cards to the board.
8. A tag name that does not match `#namespace/value` is rejected with
   an inline error — it is never saved to the database.
9. All tag data is scoped to the authenticated user's board.
10. `npm run build` passes with no type errors.
