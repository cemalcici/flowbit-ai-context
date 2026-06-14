# Feature 01 — Auth

## Status

Active

## Purpose

Establish account access, session persistence, and route protection for all later features.

## Serves Practices

Enabling capability; no direct Kanban practice implementation.

## Dependencies

None.

## Non-Goals

- OAuth or third-party sign-in providers.
- Email verification.
- Password reset or forgot-password flow.
- Two-factor authentication.
- Account deletion.
- Multiple accounts per instance.

## Context

This is the foundational feature. No other feature can be built or accessed without a verified user session. Flowbit is self-hosted and single-user per account — there are no teams, organisations, or shared resources. Authentication is intentionally minimal: email and password only, no OAuth providers.

This feature does not implement Kanban Practice 1 directly but is the prerequisite for all features that do.

## Scope

### In scope

- User registration with email and password.
- User sign-in with email and password.
- Session management via JWT stored in an HTTP-only cookie (NextAuth.js).
- Session persistence across browser sessions (stay signed in).
- Sign-out: session is invalidated and cookie is cleared.
- After registration, the user is redirected to the board setup flow (handled in Feature 02 — Board).
- After sign-in, the user is redirected to their board.
- Protected routes: all routes except `/login` and `/register` require an active session. Unauthenticated requests are redirected to `/login`.

## Data Model

```prisma
model User {
  id        String   @id @default(cuid())
  email     String   @unique
  password  String   // bcrypt hash
  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt

  board     Board?
}
```

Password is hashed with bcrypt (minimum 12 rounds) before storage. Plain-text passwords are never stored or logged.

## API Routes

All auth routes are handled by NextAuth.js. No custom API routes are needed for this feature.

| Method | Path                        | Description                        |
| ------ | --------------------------- | ---------------------------------- |
| POST   | `/api/auth/callback/credentials` | NextAuth credentials handler  |
| GET    | `/api/auth/session`         | Returns current session            |
| POST   | `/api/auth/signout`         | Invalidates session, clears cookie |

Custom registration endpoint (NextAuth does not handle registration):

| Method | Path               | Body                        | Response                  |
| ------ | ------------------ | --------------------------- | ------------------------- |
| POST   | `/api/auth/register` | `{ email, password }`     | `201` or `400` with error |

Registration validates: email format, password minimum 8 characters. Returns `400` with `{ error: { code, message } }` on validation failure or duplicate email. Returns `201` on success; client redirects to sign-in.

## UI

### `/register` — Registration page

- Centred single-column form. Full viewport height.
- Fields: email (type="email"), password (type="password").
- Submit button: "Create account".
- On success: redirect to `/login` with a success message.
- On error: inline field-level error messages.
- Link to `/login`: "Already have an account? Sign in."
- No navigation bar on this page.

### `/login` — Sign-in page

- Same layout as `/register`.
- Fields: email, password.
- Submit button: "Sign in".
- On success: redirect to `/board` (or `/setup` if no board exists yet).
- On error: single form-level error — "Invalid email or password." Do not indicate which field is wrong.
- Link to `/register`: "Don't have an account? Create one."
- No navigation bar on this page.

### Session guard

- All pages under `/board`, `/notes`, and any future protected routes check for an active session server-side.
- If no session: redirect to `/login`.
- Session check happens in Next.js middleware (`middleware.ts`), not in individual page components.

## Acceptance Criteria

1. A new user can register with a valid email and password and is redirected to the sign-in page on success.
2. A registered user can sign in and is redirected to `/board` (or `/setup` if no board has been created yet).
3. An unauthenticated request to any protected route is redirected to `/login`.
4. After signing out, the session cookie is cleared and the user cannot access protected routes without signing in again.
5. Registering with an already-used email returns a `400` error with a user-facing message. The existing account is not affected.
6. Passwords are stored as bcrypt hashes. No plain-text password appears in the database, logs, or API responses.
7. `npm run build` passes with no type errors.