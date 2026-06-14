# Code Standards

## General

- Keep modules small and single-purpose. A file that does two unrelated
  things should be two files.
- Fix root causes, do not layer workarounds. If a behaviour is wrong,
  fix the source — do not add a conditional patch on top.
- Do not mix unrelated concerns in one component or route. A component
  that fetches data, transforms it, and renders it is three responsibilities.
- Delete dead code immediately. Commented-out blocks, unused imports, and
  unreachable branches are not kept "just in case".
- Prefer explicit over clever. Code that reads plainly is preferred over
  compact code that requires context to understand.

## TypeScript

- Strict mode is required throughout the project (`"strict": true` in
  `tsconfig.json`). No exceptions.
- Avoid `any`. Use explicit interfaces, narrowly scoped generics, or
  `unknown` with a type guard instead.
- Validate all external input at system boundaries using Zod before
  trusting it. This includes API route request bodies, query parameters,
  and environment variables.
- Derive types from Prisma-generated types or Zod schemas rather than
  writing duplicate manual interfaces. Re-export shared types from
  `types/`.
- Do not use type assertions (`as SomeType`) unless the assertion is
  accompanied by a comment explaining why it is safe.

## Next.js

- Default to React Server Components. Add `"use client"` only when the
  component requires browser-only APIs, event handlers, or client-side
  state.
- Keep route handlers (`app/api/`) focused on a single responsibility:
  parse input → check auth → call a `lib/` function → return response.
  No business logic lives inside a route handler.
- Use Server Actions for form submissions and simple mutations where a
  dedicated API route would add no value.
- Do not fetch data inside a Client Component directly. Pass data down as
  props from a Server Component, or use a custom hook that calls an API
  route.
- Use `loading.tsx` and `error.tsx` at every route segment that performs
  data fetching. Use route groups (`(group)`) when a subset of routes
  needs a distinct layout or loading boundary without changing the URL.

## Error Handling

- Use `try/catch` on the server side. Throw errors from `lib/`
  functions when something is genuinely exceptional (e.g. a record not
  found, an ownership violation, a storage write failure).
- Route handlers catch thrown errors and return a structured JSON error
  response: `{ error: { code: string, message: string } }` with an
  appropriate HTTP status code.
- Client components display user-facing error states via the response
  body — they do not rely on catching thrown errors across the network.
- Next.js `error.tsx` boundaries handle unexpected rendering errors.
  They show a minimal recovery UI, not a raw error message.
- Never expose internal error details (stack traces, database messages,
  file paths) in API responses or client-visible error states.

## Styling

- Use CSS custom property tokens defined in `ui-context.md` exclusively.
  No hardcoded hex values, RGB literals, or Tailwind arbitrary values
  (`text-[#fff]`) anywhere in the codebase.
- Follow the border radius scale defined in `ui-context.md`. Do not
  introduce new radius values.
- Tailwind utility classes are preferred for layout, spacing, and
  typography. Component-specific visual states (hover, focus, active) use
  Tailwind variants, not inline styles.
- Dark mode is handled by the `[data-theme="dark"]` attribute on the
  `<html>` element. Do not use Tailwind's `dark:` variant — use CSS
  custom properties instead so that the token layer handles theming.

## API Routes

- Parse and validate all request input with Zod before any logic runs.
  Return `400` immediately if validation fails.
- Check session and ownership before any read or mutation. Return `401`
  for missing session, `403` for ownership violations.
- Every route returns a consistent response shape:
  - Success: `{ data: <payload> }` with `200` or `201`.
  - Error: `{ error: { code: string, message: string } }` with the
    appropriate `4xx` or `5xx` status.
- Route handlers do not run long-lived or background work. All operations
  must complete within the request lifecycle.

## Data and Storage

- Relational metadata (users, boards, columns, cards, tags, DoD templates,
  sessions) belongs in PostgreSQL via Prisma.
- Card note content and embedded image assets belong in file storage.
  They are never written to the database. The database stores only the
  file path reference.
- All file storage operations go through `lib/storage.ts`. No
  component or route handler imports `fs`, `path`, or an S3 client directly.
- Do not store large binary content (images, files) in the database under
  any circumstances.
- Run `prisma migrate dev` for all schema changes. Do not modify the
  database schema manually or with raw SQL.

## File Organisation

- `app/` — Next.js App Router pages, layouts, route groups, private
  folders, and API route handlers. No business logic here — only request
  handling and rendering.
- `components/` — React components, organised by domain subdirectory:
  `board/`, `card/`, `column/`, `notes/`, `auth/`, `ui/`. The `ui/`
  subdirectory contains shadcn primitives only.
- `lib/` — All server-side business logic, Prisma queries, storage
  operations, and utility functions. This is the only place that imports
  the Prisma client or the storage abstraction.
- `hooks/` — Client-side React hooks. Responsible for local UI state,
  optimistic updates, and `fetch` calls to API routes.
- `types/` — Shared TypeScript interfaces and Zod schemas. Types
  derived from Prisma are re-exported from here.
- `prisma/` — `schema.prisma` and all migration files. The single source
  of truth for the database schema.
- `public/` — Static assets only (favicon, og image). No application
  logic here.
