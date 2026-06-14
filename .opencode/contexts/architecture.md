# Architecture Context

## Stack

| Layer       | Technology                   | Role                                                                 |
| ----------- | ---------------------------- | -------------------------------------------------------------------- |
| Framework   | Next.js 16 + TypeScript      | Full-stack application framework; App Router for routing and layouts |
| UI          | Tailwind CSS + shadcn/ui     | Utility-first styling and accessible, unstyled component primitives  |
| Auth        | NextAuth.js (Auth.js v5)     | Email/password authentication; session management via JWT            |
| ORM         | Prisma                       | Type-safe database client; schema definition and migrations          |
| Database    | PostgreSQL                   | Primary data store for all application data                          |
| Rich text   | Tiptap                       | Headless rich-text editor for card notes; serialises to Markdown     |
| Drag & drop | dnd-kit                      | Accessible drag-and-drop for card movement between columns           |
| Storage     | Local filesystem / S3-compat | Card notes and embedded assets; abstracted behind a unified interface |
| Deployment  | Docker + Docker Compose      | Self-contained deployment; PostgreSQL and app run as sibling services |

## Project Structure

Flowbit uses the App Router directly under `app/`. The optional `src/`
folder is intentionally not used in this project so that routing,
configuration, and shared code locations stay explicit and consistent with
the chosen Next.js file conventions.

```
flowbit/
├── AGENTS.md                  # Agent entry point
├── CLAUDE.md                  # Claude Code context
├── app/                       # Next.js App Router — pages, layouts, API routes
│   ├── api/                   # API route handlers (`route.ts`)
│   ├── (auth)/                # Route groups for URL-neutral organisation
│   ├── (app)/                 # Main authenticated application routes
│   ├── _components/           # Non-routable app-only UI via private folders
│   ├── favicon.ico
│   ├── globals.css
│   ├── layout.tsx
│   ├── loading.tsx            # Root loading UI when needed
│   ├── error.tsx              # Root segment error boundary when needed
│   └── page.tsx
├── components/                # Shared React components (domain-subdivided)
│   ├── board/
│   ├── card/
│   ├── column/
│   ├── notes/
│   ├── auth/
│   └── ui/                    # shadcn/ui generated primitives — do not edit by hand
├── lib/                       # Server-side business logic, DB queries, storage
│   └── storage.ts             # Storage abstraction layer (local or S3-compatible)
├── hooks/                     # Client-side React hooks
├── types/                     # Shared TypeScript types and Zod schemas
├── prisma/                    # Prisma schema and migrations
│   └── schema.prisma
├── public/                    # Static assets (favicon only)
├── .opencode/                 # OpenCode agent system
│   ├── agents/
│   ├── commands/
│   ├── skills/
│   └── contexts/
│       └── specs/             # Feature spec documents
├── eslint.config.mjs
├── next.config.ts
├── postcss.config.mjs
└── tsconfig.json
```

## System Boundaries

- `prisma/` — Database schema (`schema.prisma`) and all migration files.
  This is the single source of truth for the data model. No raw SQL is
  written anywhere else in the codebase.

- `app/` — Next.js App Router pages and layouts. Public routes exist only
  when a segment defines `page.tsx` or `route.ts`. Route segments own
  their own `loading.tsx`, `error.tsx`, and `not-found.tsx` states when
  they fetch data. Route groups (`(group)`) are used to organise routes
  without affecting the URL, and private folders (`_folder`) are used for
  non-routable colocated implementation files. API routes live under
  `app/api/`.

- `components/` — Shared React components. Subdivided by domain:
  `board/`, `card/`, `column/`, `notes/`, `auth/`. Components in this
  folder are presentational and do not fetch data directly — they receive
  data via props. The `ui/` subdirectory contains shadcn/ui generated
  primitives only — never edited by hand.

- `lib/` — Server-side business logic, database queries, and utility
  functions. All Prisma client calls are made from this folder, never from
  components or pages directly. The storage abstraction layer
  (`lib/storage.ts`) also lives here and is the sole interface for
  reading and writing note files and assets.

- `hooks/` — Client-side React hooks. Responsible for local UI state,
  optimistic updates, and interactions with API routes.

- `types/` — Shared TypeScript type definitions and Zod validation
  schemas. Types derived from the Prisma schema are re-exported from here
  so the rest of the application does not import directly from
  `@prisma/client`.

## Storage Model

- **PostgreSQL (via Prisma)**: All relational data — users, boards,
  columns, cards, tags, DoD templates, and session records. Every entity
  is owned by a user and carries a `userId` foreign key. The database
  stores a reference to each card's note file path but does not store
  note content or assets directly.

- **File storage (notes and assets)**: Each card's notes are stored as a
  Markdown file on disk, alongside any image assets embedded in that note.
  The directory structure is:

  ```
  /notes/{userId}/{cardId}/note.md
  /notes/{userId}/{cardId}/assets/{filename}
  ```

  Images embedded in a note are referenced with relative paths
  (e.g. `![description](assets/image.png)`).

  Two storage backends are supported:

  - **Local filesystem (default)**: The `/notes` directory is mounted
    inside the Docker container via a volume. Suitable for single-server
    self-hosted deployments.
  - **S3-compatible object storage (optional)**: MinIO, RustFS, or any
    S3-compatible store. Configured via environment variables
    (`STORAGE_BACKEND=s3`, `S3_ENDPOINT`, `S3_BUCKET`, `S3_ACCESS_KEY`,
    `S3_SECRET_KEY`). When enabled, all file reads and writes are routed
    through the object storage client instead of the local filesystem.

  The application accesses storage exclusively through a single storage
  abstraction layer (`lib/storage.ts`) that exposes a unified interface
  regardless of the active backend.

## Auth and Access Model

- Every user registers with an email address and password. Passwords are
  hashed server-side before storage. NextAuth.js manages the session
  lifecycle via a JWT stored in an HTTP-only cookie.

- Every board, column, card, tag, DoD template, and note record carries a
  `userId` foreign key that references the owning user.

- All API routes and server actions verify the session before executing.
  Any request without a valid session is rejected with 401.

- A user may only read or mutate resources that carry their own `userId`.
  Cross-user data access is never permitted. There are no roles, sharing,
  or collaboration features in this version.

- This application is single-user per account. There is no concept of
  teams, organisations, or shared boards.

## Invariants

1. **All database access goes through `lib/`.**
   Components, pages, and API route handlers never import or call the
   Prisma client directly. They call functions exported from `lib/`.

2. **Every API route and server action checks the session first.**
   No database query runs before the authenticated user's identity is
   confirmed. Session checks are never skipped, even for read operations.

3. **Every database query is scoped to the authenticated user's `userId`.**
   No query returns or mutates a record without filtering by `userId`.
   There are no admin queries that bypass ownership in this version.

4. **The Prisma schema is the single source of truth for the data model.**
   No raw SQL, no hand-written migration files, no runtime schema changes.
   All structural changes to the database go through `prisma migrate dev`.

5. **Components do not own data-fetching logic.**
   React components are passed data via props or consumed from hooks.
   Direct `fetch()` calls or Prisma queries inside a component body are
   not permitted.

6. **All file storage access goes through `lib/storage.ts`.**
   No component, API route, or library function reads from or writes to
   the filesystem or object storage directly. The storage abstraction
   layer is the only entry point, and it routes operations to the
   configured backend (local or S3-compatible) transparently.

7. **Tag cleanup is database-driven, not application-driven.**
   Unused tags (tags referenced by zero cards) are deleted at the database
   level when the last card referencing them is updated or deleted. The
   application never maintains a separate tag list in memory or local state.
