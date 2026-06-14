# OpenCode Consistency Update Design

## Goal

Align `AGENTS.md` and the full `.opencode/` tree with the approved project
structure conventions so that all internal references point to real files,
real directories, and the chosen Next.js `app/` source root.

## Scope

In scope:
- `AGENTS.md`
- `.opencode/agents/*.md`
- `.opencode/commands/*.md`
- `.opencode/skills/*/SKILL.md`
- `.opencode/contexts/*.md`
- `.opencode/contexts/specs/*.md` when they still contain outdated path
  references caused by the `src/` → `app/` standardisation
- Renaming `.opencode/agents/flowbit-forntend-engineer.md` to
  `.opencode/agents/flowbit-frontend-engineer.md`

Out of scope:
- Application source code generation
- Changing feature scope or product behaviour
- Altering agent responsibilities beyond reference/path correction
- Git commits

## Decisions

### 1. Canonical project structure

The canonical source-root decision is:
- routing and route handlers live under `app/`
- shared UI lives under `components/`
- business logic lives under `lib/`
- client hooks live under `hooks/`
- shared types live under `types/`

The optional `src/` root is intentionally not used.

### 2. Canonical OpenCode context path

All references must use `.opencode/contexts/` (plural), never
`.opencode/context/`.

### 3. Canonical spec location

Feature specs live under `.opencode/contexts/specs/`. Any reviewer, skill,
or command documentation that points to `.opencode/contexts/feature-*.md`
must be corrected to include the `specs/` subdirectory.

### 4. Canonical agent filenames

Agent references must match actual filenames exactly. The frontend agent file
is renamed to `flowbit-frontend-engineer.md`, and all references are updated
to that corrected name.

### 5. Canonical supporting filenames

The Kanban philosophy context file is referenced as
`kanban-6-practices-for-personal-use.md` everywhere.

## Update Strategy

### Option A — Full alignment (approved)

Update every inconsistent reference in `AGENTS.md` and `.opencode/`, rename
the mistyped frontend agent file, and keep all docs aligned with the chosen
`app/` root.

Why this is chosen:
- removes current contradictions instead of documenting around them
- prevents future agents from reading conflicting instructions
- leaves the repository in a self-consistent state

### Option B — Reference-only fixes

Adjust text references without renaming files. Rejected because it preserves a
known typo in the agent filename and keeps avoidable confusion.

### Option C — Minimal broken-link fixes

Fix only obviously broken paths. Rejected because it leaves structural
ambiguity in place.

## File-level plan

### `AGENTS.md`
- Fix `kanban-6-practices-for-personal.md` →
  `kanban-6-practices-for-personal-use.md`
- Fix directory diagram `context/` → `contexts/`
- Fix `src/app/`, `src/components/`, `src/hooks/`, `src/app/api/`,
  `src/lib/` references to `app/`, `components/`, `hooks/`, `app/api/`,
  `lib/`
- Fix protected/generated UI path references so they match the chosen root
- Fix `.opencode/context/progress-tracker.md` →
  `.opencode/contexts/progress-tracker.md`
- Update agent headings and references to match actual `flowbit-*` filenames

### `.opencode/agents/`
- Rename `flowbit-forntend-engineer.md` →
  `flowbit-frontend-engineer.md`
- Update any remaining `src/...` references to the chosen `app/` structure
- Update reviewer spec-path references to `.opencode/contexts/specs/`

### `.opencode/commands/`
- Align command metadata to the corrected frontend agent filename
- Replace outdated `src/...` paths
- Fix outdated Kanban context filename references

### `.opencode/skills/`
- Replace `.opencode/context/...` with `.opencode/contexts/...`
- Replace outdated `src/...` search paths and examples
- Keep invariant-check instructions aligned with the `app/` root and current
  file layout

### `.opencode/contexts/` and `.opencode/contexts/specs/`
- Preserve the earlier `app/`-root standardisation
- Fix any remaining outdated library/path references found during final grep

## Safety rules

- Only naming/path/reference consistency changes are allowed
- No application behaviour changes
- No speculative restructuring beyond the approved rename and text alignment
- If a reference cannot be made truthful because the target file does not yet
  exist, the doc must describe the intended future path consistently rather
  than mixing structures

## Verification

After edits, verify with repository-wide searches for:
- `.opencode/context/`
- `src/app/`, `src/components/`, `src/hooks/`, `src/lib/`, `src/types/`
- `kanban-6-practices-for-personal.md`
- `flowbit-forntend-engineer`
- `.opencode/contexts/feature-`

Expected result:
- no stale broken references remain
- any surviving `src/` mentions are only intentional prose explaining that
  the optional `src/` root is not used

## Risks and handling

- **Risk:** command metadata may reference the old frontend agent filename.
  **Handling:** rename the file and update every textual reference in the
  same change set.
- **Risk:** skill instructions may still search wrong paths.
  **Handling:** inspect and correct all path literals in `SKILL.md` files.
- **Risk:** AGENTS instructions may conflict with updated contexts.
  **Handling:** make `AGENTS.md` match the same canonical structure used by
  the context docs.
