# UI Context

## Theme

Light and dark mode, user-toggled. The design language is soft and modern —
rounded corners, generous whitespace, and low-contrast surfaces that keep
the focus on content. The visual reference is Notion: clean, document-like,
and uncluttered. No gradients, no heavy shadows, no decorative effects.

The theme is implemented via CSS custom properties on `:root` and
`[data-theme="dark"]`. All components consume tokens exclusively — no
hardcoded hex values anywhere in the codebase.

## Colors

### Light mode tokens (`:root`)

| Role                  | CSS Variable            | Value     |
| --------------------- | ----------------------- | --------- |
| Page background       | `--bg-base`             | `#F7F7F5` |
| Surface (cards, cols) | `--bg-surface`          | `#FFFFFF` |
| Surface raised        | `--bg-surface-raised`   | `#F0F0EE` |
| Primary text          | `--text-primary`        | `#1A1A18` |
| Secondary text        | `--text-secondary`      | `#52524E` |
| Muted text            | `--text-muted`          | `#A8A8A3` |
| Primary accent        | `--accent-primary`      | `#6366F1` |
| Accent hover          | `--accent-primary-hover`| `#4F46E5` |
| Accent subtle         | `--accent-subtle`       | `#F0F0FD` |
| Accent text           | `--accent-text`         | `#4338CA` |
| Border default        | `--border-default`      | `#E9E9E7` |
| Border strong         | `--border-strong`       | `#D1D1CE` |
| State: error          | `--state-error`         | `#EF4444` |
| State: error subtle   | `--state-error-subtle`  | `#FEE2E2` |
| State: error text     | `--state-error-text`    | `#991B1B` |
| State: warning        | `--state-warning`       | `#EAB308` |
| State: warning subtle | `--state-warning-subtle`| `#FEF9C3` |
| State: warning text   | `--state-warning-text`  | `#854D0E` |
| State: success        | `--state-success`       | `#22C55E` |
| State: success subtle | `--state-success-subtle`| `#F0FDF4` |
| State: success text   | `--state-success-text`  | `#166534` |

### Dark mode tokens (`[data-theme="dark"]`)

| Role                  | CSS Variable            | Value     |
| --------------------- | ----------------------- | --------- |
| Page background       | `--bg-base`             | `#111110` |
| Surface (cards, cols) | `--bg-surface`          | `#191919` |
| Surface raised        | `--bg-surface-raised`   | `#242424` |
| Primary text          | `--text-primary`        | `#EFEFED` |
| Secondary text        | `--text-secondary`      | `#A8A8A3` |
| Muted text            | `--text-muted`          | `#52524E` |
| Primary accent        | `--accent-primary`      | `#818CF8` |
| Accent hover          | `--accent-primary-hover`| `#6366F1` |
| Accent subtle         | `--accent-subtle`       | `#1E1B4B` |
| Accent text           | `--accent-text`         | `#A5B4FC` |
| Border default        | `--border-default`      | `#2E2E2C` |
| Border strong         | `--border-strong`       | `#3D3D3A` |
| State: error          | `--state-error`         | `#EF4444` |
| State: error subtle   | `--state-error-subtle`  | `#2D1515` |
| State: error text     | `--state-error-text`    | `#FCA5A5` |
| State: warning        | `--state-warning`       | `#EAB308` |
| State: warning subtle | `--state-warning-subtle`| `#2D2200` |
| State: warning text   | `--state-warning-text`  | `#FCD34D` |
| State: success        | `--state-success`       | `#22C55E` |
| State: success subtle | `--state-success-subtle`| `#052E16` |
| State: success text   | `--state-success-text`  | `#86EFAC` |

### Card type accent colors

Card types use a semantic left-edge accent (3px vertical bar) on the card
face. These values are fixed across both themes — the bar color does not
invert.

| Card type   | Accent color | Value     |
| ----------- | ------------ | --------- |
| Expedite    | Red          | `#EF4444` |
| Fixed-date  | Amber        | `#EAB308` |
| Standard    | Indigo       | `#6366F1` |
| Intangible  | Green        | `#22C55E` |

## Typography

| Role        | Font           | CSS Variable    | Notes                        |
| ----------- | -------------- | --------------- | ---------------------------- |
| UI text     | Inter          | `--font-sans`   | Loaded via Google Fonts      |
| Code / mono | JetBrains Mono | `--font-mono`   | Used for tags, code snippets |

### Type scale

| Role             | Size  | Weight | Usage                              |
| ---------------- | ----- | ------ | ---------------------------------- |
| Board title      | 20px  | 600    | Board name in the top bar          |
| Section heading  | 15px  | 600    | Column headers                     |
| Body             | 13px  | 400    | Card titles, descriptions, notes   |
| Label / metadata | 12px  | 400    | Deadline, duration, muted metadata |
| Tag / chip       | 11px  | 500    | Tag chips, WIP badges              |
| Micro            | 10px  | 400    | DoD progress label, counters       |

Tags and tag autocomplete suggestions are always rendered in `--font-mono`
to visually distinguish them from prose content.

## Border Radius

| Context              | Tailwind class  | Value  |
| -------------------- | --------------- | ------ |
| Inline / badges      | `rounded`       | 4px    |
| Inputs / buttons     | `rounded-md`    | 6px    |
| Cards / columns      | `rounded-lg`    | 8px    |
| Panels / modals      | `rounded-xl`    | 12px   |
| Avatars / toggles    | `rounded-full`  | 9999px |

## Component Library

shadcn/ui on top of Tailwind CSS. Components live in `components/ui/`.
Use the shadcn CLI to add new primitives rather than writing from scratch:

```bash
npx shadcn-ui@latest add <component>
```

All shadcn components are re-themed to consume the CSS custom properties
defined above. The Tailwind config maps the token names so that Tailwind
utility classes (e.g. `bg-surface`, `text-primary`) resolve to the correct
CSS variable for the active theme.

## Layout Patterns

- **Board view**: full-viewport horizontal scroll area. Top bar (fixed,
  48px) contains the board name, tag filter bar, and theme toggle. Below
  the top bar, columns are laid out horizontally with a fixed width of
  `240px` each and a `12px` gap. Each column scrolls independently if its
  card count exceeds the viewport height.

- **Column**: fixed `240px` wide. Header (column name + WIP badge) is
  sticky within its scroll container. Cards stack vertically with an `8px`
  gap. A dashed "Add card" affordance sits at the bottom of the card list.

- **Card**: full-width within its column. Left-edge accent bar (3px,
  card-type colour). Card face shows title, tag chips, and DoD progress
  bar. Clicking a card opens the Card Detail panel.

- **Card Detail panel**: slides in from the right as a side panel
  (`480px` wide) over the board. The board remains visible and interactive
  behind the panel. The panel contains all editable card fields, the
  rich-text notes editor, and the DoD checklist.

- **Notes view**: full-screen overlay. Left column lists all cards with
  notes (sorted by last-edited). Right column shows the selected card's
  note with a search bar at the top. Search filters across all card notes
  by keyword.

- **Modals** (confirm delete, save DoD template): centered overlay with a
  semi-transparent backdrop. `max-width: 440px`. No blur effect on the
  backdrop.

- **Top bar**: fixed, `48px` height, `--bg-surface` background, bottom
  border `1px solid var(--border-default)`. Contains: board name (left),
  tag filter chips (centre), notes view button + theme toggle (right).

## Icons

Lucide React. Stroke-based icons only. Stroke width: `1.5`.

| Context              | Size class  |
| -------------------- | ----------- |
| Inline / metadata    | `h-3.5 w-3.5` |
| Buttons / actions    | `h-4 w-4`   |
| Empty states         | `h-5 w-5`   |

Icons are never used decoratively without an accompanying label or
`aria-label`. Icon-only buttons always carry an `aria-label`.

## WIP Badge States

The WIP counter on each column header follows three visual states using
semantic color tokens:

| State        | Condition          | Background token         | Text token              |
| ------------ | ------------------ | ------------------------ | ----------------------- |
| Within limit | current < limit    | `--state-success-subtle` | `--state-success-text`  |
| At limit     | current === limit  | `--state-warning-subtle` | `--state-warning-text`  |
| Over limit   | current > limit    | `--state-error-subtle`   | `--state-error-text`    |
| No limit set | limit undefined    | `--bg-surface-raised`    | `--text-muted`          |
