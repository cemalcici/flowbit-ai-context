# Feature 07 — Notes

## Status

Ready

## Purpose

Keep task-linked notes and searchable knowledge inside the same system.

## Serves Practices

Practice 1; foundational support for later flow understanding.

## Dependencies

Feature 04 — Cards.

## Non-Goals

- Note versioning or history.
- Note export.
- Searching card titles or metadata from the Notes view.
- Collaborative editing.
- Note-level tags or categories.

## Context

Each card in Flowbit can carry a rich-text note — a space for the user
to capture quick thoughts, links, observations, and reference material
related to that task. Notes live alongside the task, not in a separate
application.

The Notes view aggregates all card notes across the board in a single
searchable surface, sorted by last-edited date. Search matches on note
content — not card titles or metadata. This allows the user to find any
note by keyword without remembering which card it belongs to.

Notes are stored as Markdown files on disk (or S3-compatible object
storage), not in the database. The database holds only a file path
reference. Embedded images are stored as assets alongside the Markdown
file. All file access goes through `lib/storage.ts`.

This feature supports Kanban Practice 1 (Visualise the workflow) by
keeping task-related knowledge in the same system as the task itself,
eliminating the need for a separate note-taking tool.

This feature depends on Feature 04 (Cards) and the storage abstraction
layer defined in `architecture.md`.

## Scope

### In scope

- Rich-text note editor (Tiptap) in the card detail panel.
- Notes stored as Markdown files via the storage abstraction layer.
- Embedded image support: images are uploaded and stored as assets
  alongside the note file.
- Notes view (`/notes`): full-page, two-column layout.
- Left column: list of all cards with notes, sorted by last-edited
  descending.
- Right column: selected card's note, read-only preview with an "Edit"
  button to open the editor.
- Full-text search across note content (not card titles or metadata).
- Keyword match highlights in search results.

## Data Model

```prisma
model NoteFile {
  id           String   @id @default(cuid())
  cardId       String   @unique
  card         Card     @relation(fields: [cardId], references: [id],
                          onDelete: Cascade)
  filePath     String
  lastEditedAt DateTime @default(now()) @updatedAt
}
```

`filePath` stores the relative path to the note file within the storage
root, e.g. `{userId}/{cardId}/note.md`. The full path is resolved at
runtime by `lib/storage.ts` based on the active storage backend.

**File structure per card:**

```
{userId}/{cardId}/note.md
{userId}/{cardId}/assets/{filename}
```

Images embedded in a note reference assets with a relative path:
`![alt](assets/filename.ext)`.

**Note creation:** A `NoteFile` record and the corresponding
`note.md` file are created the first time the user opens the note
editor on a card. An empty card has no `NoteFile` record and no file
on disk.

**Note deletion:** When a card is deleted, its `NoteFile` record is
cascade-deleted by the database. The corresponding files and assets
directory are deleted from storage by `lib/storage.ts` as part of
the card deletion flow in `lib/cards.ts`.

## API Routes

| Method | Path                              | Body                  | Response              |
| ------ | --------------------------------- | --------------------- | --------------------- |
| GET    | `/api/cards/:id/note`             | —                     | `200` `{ content: string }` |
| PUT    | `/api/cards/:id/note`             | `{ content: string }` | `200` note object     |
| POST   | `/api/cards/:id/note/assets`      | `FormData` (file)     | `201` `{ url: string }` |
| GET    | `/api/notes`                      | `?q=keyword`          | `200` note list       |

- `GET /api/cards/:id/note` reads `note.md` from storage and returns its
  content as a Markdown string. Returns `404` if no note exists yet.
- `PUT /api/cards/:id/note` writes the Markdown string to `note.md` via
  `lib/storage.ts`. Creates the `NoteFile` record if it does not
  exist. Updates `lastEditedAt`.
- `POST /api/cards/:id/note/assets` accepts a single image file via
  multipart form data. Validates MIME type (image/jpeg, image/png,
  image/gif, image/webp) and file size (max 5MB). Stores the file under
  `{userId}/{cardId}/assets/{filename}` via `lib/storage.ts`. Returns
  the relative asset URL for embedding in the note.
- `GET /api/notes` returns all `NoteFile` records for the user's board,
  sorted by `lastEditedAt` descending. When `?q=keyword` is provided,
  each note file is read from storage and filtered to those whose content
  contains the keyword (case-insensitive). Returns card title, card id,
  `lastEditedAt`, and a short content excerpt with the keyword highlighted.
- All routes verify session and board ownership before any operation.

## UI

### Card detail panel — note editor

Located below the DoD section in the card detail panel. Separated by a
divider.

- Section label: "Notes".
- If no note exists: a placeholder area — "Click to add a note…" — that
  opens the editor on click.
- If a note exists: the note is rendered as a read-only Markdown preview
  by default. An "Edit" button (pencil icon) switches to the full editor.
- **Editor (Tiptap):** Rich-text editing with the following toolbar:
  Bold, Italic, Strikethrough, Inline code, Heading (H2, H3), Bullet
  list, Ordered list, Blockquote, Horizontal rule, Link, Image upload.
- Image upload: clicking the image toolbar button opens a file picker.
  The selected file is uploaded via `POST /api/cards/:id/note/assets`.
  On success, the returned URL is embedded in the note as a Markdown
  image. Supported formats: JPEG, PNG, GIF, WebP. Max 5MB.
- Auto-save: the note content is saved via `PUT /api/cards/:id/note`
  500ms after the user stops typing (debounced). A subtle "Saving…" /
  "Saved" indicator appears near the section label.
- "Done editing" button collapses the editor back to preview mode.

### Notes view — `/notes`

Full-page view. Accessible from the top bar via a "Notes" icon button.

**Layout: two-column split**

- Left column (320px fixed, scrollable): card list.
- Right column (remaining width): selected note content.
- On first load, the most recently edited note is selected automatically.

**Left column — card list**

- Each row shows:
  - Card title (13px, weight 500, `--text-primary`).
  - Last-edited timestamp (relative, e.g. "2 hours ago", `--text-muted`).
  - First line of note content as a preview snippet (12px,
    `--text-secondary`, truncated to one line).
- Rows are sorted by `lastEditedAt` descending — most recently edited
  at the top.
- The selected row has a `--accent-subtle` background.
- Clicking a row loads that card's note in the right column.
- Cards with no note are not shown in this list.

**Search bar**

- Positioned at the top of the left column, full width.
- Placeholder: "Search notes…"
- Search is triggered on input (debounced 300ms).
- Filters the left column list to cards whose note content contains the
  search keyword (case-insensitive).
- Matching rows show the keyword highlighted in the preview snippet
  (wrapped in a `<mark>` element styled with `--accent-subtle` background
  and `--accent-text` colour).
- If no results: empty state message — "No notes match '[keyword]'."
- Clearing the search input restores the full list.

**Right column — note content**

- Renders the selected card's note as a read-only Markdown preview.
- A header above the note shows the card title and a link: "Open card →"
  (opens the card detail panel on the board, navigating back to `/board`).
- An "Edit note" button (top-right of the column) navigates to `/board`
  and opens the card's detail panel with the note editor active.
- If the selected card has no note content: centred empty state —
  "No note for this card yet."

**Empty state (no notes on the board)**

- Centred message: "No notes yet. Open a card and add a note to get
  started."

## Acceptance Criteria

1. A user can open the note editor on any card from the card detail panel
   and write rich-text content. The note is auto-saved within 500ms of
   stopping typing.
2. A user can embed an image in a note by uploading it from the toolbar.
   The image appears inline in the note and is stored as an asset file.
3. After saving, the note is rendered as a read-only Markdown preview in
   the card detail panel. Switching to edit mode restores the full editor.
4. The Notes view lists all cards with notes, sorted by last-edited
   descending. The most recently edited note is selected on first load.
5. A user can search by keyword in the Notes view. Only cards whose note
   content contains the keyword are shown. The keyword is highlighted in
   the preview snippet.
6. Clearing the search input restores the full note list.
7. Clicking "Open card →" in the Notes view navigates to the board and
   opens the correct card's detail panel.
8. When a card is deleted, its note file and all associated assets are
   deleted from storage. The card no longer appears in the Notes view.
9. Note files and assets are stored under the correct path structure:
   `{userId}/{cardId}/note.md` and `{userId}/{cardId}/assets/`.
10. All note data is scoped to the authenticated user — no other user
    can read or modify it.
11. `npm run build` passes with no type errors.
