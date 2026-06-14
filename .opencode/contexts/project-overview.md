# Flowbit

## Overview

Flowbit is a personal Kanban board application for individuals who want to learn
Kanban methodology and build their own workflow system. Unlike conventional task
managers, Flowbit treats the act of setting up a board as an act of self-definition:
every column a user creates, every card type they name, and every policy they write
is a step toward articulating their personal working philosophy. The application
implements Kanban's first core practice — visualising work — as its foundational
layer, with subsequent practices introduced incrementally in later versions.

Target user: an individual who is learning Kanban methodology and wants to organise
their personal and professional life within a single, self-defined system.

## Goals

1. Enable the user to create and manage a single master Kanban board that captures
   all tasks across every area of their life.
2. Make the board setup process an act of intentional self-definition: columns,
   card types, WIP limits, and policies are all user-authored with explicit meaning,
   not preset defaults.
3. Deliver a system the user continues to use — sustainability of habit is the
   primary success metric, not feature count.

## Core User Flow

1. User registers an account and signs in.
2. User creates a new board and gives it a name.
3. User is prompted to define the board's meta information: what each card type
   (colour class) means in their own words, and what the board's purpose is.
4. User creates columns in order, each with a name, a short purpose description,
   and an optional WIP limit.
5. User creates cards and places them in the appropriate column. Each card carries
   a title, card type, one or more tags, a rich-text notes field, and a Definition
   of Done checklist.
6. User moves cards across columns as work progresses.
7. User opens a card to update its DoD checklist, add notes, or adjust tags.
8. User filters the board by one or more tags to focus on a specific context
   (e.g. only work-hours tasks). Cards without the selected tags are hidden.
9. User moves a fully completed card to the Done column.

## Features

### Authentication

- Email and password registration and sign-in.
- Session persistence: user remains signed in across browser sessions.
- Self-hostable: the application can be deployed and exposed publicly so the
  user can access their board from any device.

### Board management

- Create a single master board with a user-defined name.
- Board-level meta information: purpose statement, card type definitions (user
  writes what Expedite, Fixed-date, Standard, and Intangible mean to them).
- Board-level policy notes: user-authored rules (e.g. "I never move a card to
  In Progress unless all DoD items are written").

### Column management

- Create, rename, reorder, and delete columns.
- Each column has: a name, an order number, a short purpose description, an
  optional WIP limit, and a transition policy (plain text: what must be true
  before a card enters this column).
- WIP limit is displayed as a current/limit counter on the column header.
  Visual states: within limit (neutral), at limit (warning), over limit (alert).
- Default column set provided as a starting template (Backlog → Bu Hafta →
  Bugün → Devam Eden → Beklemede → Bitti); user may modify freely.

### Card management

- Create, edit, and delete cards.
- Each card carries: title, card type (Expedite / Fixed-date / Standard /
  Intangible), tags, estimated duration (optional), deadline (optional).
- Card type is rendered as a left-edge colour accent on the card face.
- Tags are displayed as compact chips on the card face.
- Definition of Done: a two-level checklist (items and sub-items, max two
  levels). User may define the DoD inline or apply a saved DoD template.
- DoD completion progress is shown as a compact progress bar on the card face.
- Cards are moved between columns by drag-and-drop.

### Tag system

- Tags follow a two-level hierarchical format: `#namespace/value`
  (e.g. `#areas/work`, `#time-block/8-17`, `#project/kanban-app`).
- Tags are created inline while editing a card — no separate tag management
  screen. Previously used tags appear as autocomplete suggestions.
- A tag that is no longer referenced by any card is automatically removed from
  the suggestion list.
- Board-level tag filter: user selects one or more tags; only cards carrying
  all selected tags are shown (AND logic). Cards without all selected tags are
  hidden entirely. Clearing the filter restores all cards.

### Card notes

- Each card has a rich-text notes field (Markdown or rich editor) for capturing
  quick thoughts, links, and observations related to that task.
- A dedicated Notes view aggregates all card notes across the board in a single
  searchable panel, allowing the user to find any note by keyword without
  opening individual cards.

### Card detail view

- Full-screen or side-panel view of a single card.
- All card fields are editable inline: title, card type, tags, estimated
  duration, deadline, notes, DoD checklist.
- DoD checklist items and sub-items are individually checkable.
- Card shows its current column and card type as read-only context.

### DoD template management

- User can save any card's DoD checklist as a named template.
- Templates can be applied to any new or existing card.
- Templates are listed and can be renamed or deleted.

## Scope

### In Scope

- Single-user, single-board application (one board per user, no multi-board
  switching in this version).
- Email/password authentication with session persistence; self-hostable deployment.
- Full implementation of Kanban Practice 1: visualising work (board, columns,
  cards, card types, WIP counter display).
- Hierarchical tag system (two levels) with inline creation, autocomplete,
  AND-logic board filter, and automatic cleanup of unused tags.
- Rich-text card notes with a board-wide aggregated and searchable Notes view.
- Board, column, and card-level meta information authored by the user.
- DoD checklist with two-level depth and template system.
- Drag-and-drop card movement between columns.
- Server-side data persistence tied to the authenticated user.

### Out of Scope

- Multiple boards per user.
- Kanban Practices 2–6 (WIP limit enforcement, flow metrics, analytics,
  retrospective screens, self-evaluation dashboards) — these are separate
  feature specs to be implemented in subsequent iterations.
- Collaboration or multi-user features.
- Calendar integration or external service connections.
- Mobile-specific layout (desktop-first for this version; PWA and mobile
  layout are planned for a future iteration).
- Push notifications and reminders (planned for a future iteration).
- OAuth or third-party sign-in providers.
- Custom tag filter logic beyond AND (custom saved filters are planned for
  a future iteration).

## Success Criteria

1. A user can register, sign in, create a board, define its meta information,
   and create at least one column with a purpose description and WIP limit —
   all without consulting any external documentation.
2. A user can create a card with a title, card type, at least one tag, a notes
   entry, and a DoD checklist, then move that card from one column to another.
3. A user can filter the board by a tag and see only the relevant cards; all
   other cards are hidden.
4. A user can open the Notes view, search by keyword, and locate a note written
   on any card.
5. A user can save a DoD checklist as a template and apply it to a new card.
6. All board data persists across browser sessions and remains accessible after
   signing in from a different device on the same self-hosted instance.
7. After two weeks of personal use, the user has not abandoned the system —
   they have at least one active card in a non-Backlog column.