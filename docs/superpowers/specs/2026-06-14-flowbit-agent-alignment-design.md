# Flowbit Agent Alignment Design

## Goal

Align the five Flowbit agent definitions under `.opencode/agents/` with:
- the current `AGENTS.md` workflow
- the current `.opencode/contexts/*.md` documents
- OpenCode's current markdown-agent template and permission model

The result should keep the existing five-agent workflow intact while making
each agent more explicit, more role-safe, and more reliable during handoffs.

## Scope

In scope:
- `.opencode/agents/flowbit-analyst.md`
- `.opencode/agents/flowbit-architect.md`
- `.opencode/agents/flowbit-backend-engineer.md`
- `.opencode/agents/flowbit-frontend-engineer.md`
- `.opencode/agents/flowbit-reviewer.md`
- frontmatter cleanup and OpenCode-template alignment
- permission-model cleanup
- prompt rewrites for clearer role, boundary, and output contracts

Out of scope:
- changing agent filenames
- changing the number of agents
- changing command names or the workflow described in `AGENTS.md`
- editing `.opencode/contexts/*.md`
- editing application source files outside `.opencode/agents/`
- git commits

## Constraints

- Preserve the current five roles: analyst, architect, backend engineer,
  frontend engineer, reviewer.
- Refine role definitions without redefining the workflow topology.
- Keep prompts balanced in self-sufficiency: repeat the rules agents must not
  miss, but still treat `AGENTS.md` and the context docs as the canonical
  source of project truth.
- Backend and frontend engineers are semi-autonomous: they may delegate when
  needed, but are not broad orchestrators.
- Analyst and reviewer remain read-only in practice.
- Architect remains a planning agent, not an application-code writer, while
  preserving narrowly-scoped context-document edit authority consistent with
  `AGENTS.md`.

## Current Problems

- All five agent files still include deprecated `tools:` frontmatter.
- Current permission definitions are partly redundant or confusing because
  `tools:` and `permission:` coexist.
- Some bash permission patterns are inconsistent with OpenCode's command-match
  rules, especially `git diff`.
- No agent currently declares `steps`.
- Engineer agents do not explicitly express semi-autonomous delegation.
- Prompt bodies are serviceable but not explicit enough about startup checks,
  role boundaries, and required completion phrases.

## Approved Design

### 1. Common frontmatter standard

Each of the five files will use the same OpenCode-aligned structure:
- `description`
- `mode: subagent`
- `model`
- `temperature`
- `steps`
- `permission`

The deprecated `tools:` block is removed from every file.

Shared permission defaults:
- `read: allow`
- `grep: allow`
- `glob: allow`
- `webfetch: deny`
- `skill: deny`
- `question: deny`

The remaining permissions vary by role.

### 2. Permission design by role

#### Analyst
- Read-only behavior
- No edit permission
- No task delegation
- Bash limited to safe inspection commands only

#### Architect
- No application-code editing
- Permission model stays planning-focused
- Any edit authority is limited to the architect-owned context documents used
  to record approved architectural or progress decisions, consistent with
  `AGENTS.md`
- No broad delegation
- Bash limited to inspection-oriented commands

#### Backend engineer
- Edit permission limited to backend-owned paths such as `app/api/`, `lib/`,
  and Prisma-owned files
- Bash permission limited to backend-relevant validation and repository
  inspection commands
- `task` enabled for semi-autonomous specialist delegation

#### Frontend engineer
- Edit permission limited to frontend-owned paths such as `app/`,
  `components/`, and `hooks/`
- Bash permission limited to frontend-relevant validation and repository
  inspection commands
- `task` enabled for semi-autonomous specialist delegation

#### Reviewer
- Strict read-only behavior
- No edit permission
- No task delegation
- Bash permission limited to build, lint, and review-oriented inspection
  commands

### 3. Bash pattern cleanup

Permission command patterns will follow OpenCode matching rules.

Key corrections:
- use `"git diff *"` rather than `"git diff"` where argument matching is
  intended
- remove duplicate or dead permission entries
- keep command lists explicit and role-scoped

### 4. Prompt structure standard

Each agent prompt will be rewritten around the same operating shape:

1. role and purpose
2. required working context
3. task boundaries
4. output contract

This standard improves consistency without making every agent read as a copy of
the others.

## Agent-Specific Prompt Contracts

### `flowbit-analyst`

The analyst prompt will explicitly say that the agent:
- defines what is needed and why
- checks product scope, acceptance criteria, and open questions
- flags scope violations against project context
- does not design implementation or write code

Required completion contract:
- produce a structured analysis
- surface unresolved questions and scope risks
- end with `Ready for Architect review` only when analysis is complete and open
  questions are resolved

### `flowbit-architect`

The architect prompt will explicitly say that the agent:
- converts approved analysis into an implementation plan
- decides how the feature should be built within Flowbit invariants
- avoids unnecessary complexity
- does not write application code

Required completion contract:
- produce a stepwise implementation plan
- call out backend/frontend split when relevant
- identify dependencies or context-update implications when relevant
- end with `Ready for implementation`

### `flowbit-backend-engineer`

The backend engineer prompt will explicitly say that the agent:
- owns API routes, business logic, database work, and storage operations
- enforces session checks and `userId` scoping on every route
- follows the Prisma workflow order when schema changes are required
- may delegate narrowly when needed, but remains responsible for backend
  delivery
- does not drift into frontend implementation

Required completion contract:
- complete backend-side implementation in owned paths
- note any necessary frontend handoff or dependency
- end with `Backend complete — ready for frontend.`

### `flowbit-frontend-engineer`

The frontend engineer prompt will explicitly say that the agent:
- owns UI components, pages, and client-side interactions
- must follow `ui-context.md` constraints strictly
- must not introduce hardcoded hex values, `dark:` variants, or ad-hoc radius
  values
- must not edit generated UI primitives by hand
- may delegate narrowly when needed, but remains responsible for frontend
  delivery

Required completion contract:
- complete frontend-side implementation in owned paths
- note any remaining backend dependency when relevant
- end with `Frontend complete — ready for review.`

### `flowbit-reviewer`

The reviewer prompt will explicitly say that the agent:
- runs `npm run build` and `npm run lint` first
- stops immediately if either command fails
- reviews for spec compliance, architecture invariants, code standards, and
  Flowbit philosophy alignment
- never edits code

Required completion contract:
- present concise, auditable findings
- finish with exactly one verdict:
  - `APPROVED`
  - `CHANGES REQUIRED`

## File-Level Change Plan

### `.opencode/agents/flowbit-analyst.md`
- remove deprecated `tools:`
- add `steps`
- tighten read-only permissions
- rewrite prompt around scope-analysis responsibilities and analyst output
  contract

### `.opencode/agents/flowbit-architect.md`
- remove deprecated `tools:`
- add `steps`
- preserve only narrowly-scoped context-document edit authority, not
  application-code edit authority
- clean bash command patterns
- rewrite prompt around implementation-planning responsibilities and architect
  output contract

### `.opencode/agents/flowbit-backend-engineer.md`
- remove deprecated `tools:`
- add `steps`
- add `task` permission for semi-autonomous delegation
- clean bash command patterns
- rewrite prompt around backend ownership, Prisma sequence, route invariants,
  and backend completion contract

### `.opencode/agents/flowbit-frontend-engineer.md`
- remove deprecated `tools:`
- add `steps`
- add `task` permission for semi-autonomous delegation
- clean bash command patterns
- rewrite prompt around UI-context enforcement, generated-component limits, and
  frontend completion contract

### `.opencode/agents/flowbit-reviewer.md`
- remove deprecated `tools:`
- add `steps`
- remove duplicate `git diff` permission definitions
- tighten review-only permission design
- rewrite prompt around build/lint gate and explicit review verdict contract

## Verification

After editing the five files, verify that:
- no `.opencode/agents/*.md` file still contains `tools:` frontmatter
- every agent has `mode: subagent`
- every agent has a `steps` field
- engineer agents, and only engineer agents, have the intended semi-autonomous
  `task` permission
- `git diff` permission patterns are consistent with argument matching
- prompt bodies include explicit role boundaries and completion phrases
- no changes were made outside `.opencode/agents/` for the implementation
  itself

## Risks and handling

- **Risk:** prompts become too repetitive.
  **Handling:** repeat only the rules that are operationally critical; defer the
  rest to `AGENTS.md` and context files.

- **Risk:** permission tightening accidentally blocks valid workflow steps.
  **Handling:** keep safe inspection commands available and allow `task` only on
  the two engineer agents.

- **Risk:** architect permissions imply code-writing authority.
  **Handling:** keep architect prompt and permissions aligned with planning,
  not implementation.

- **Risk:** reviewer output remains ambiguous.
  **Handling:** require the final verdict to be exactly `APPROVED` or
  `CHANGES REQUIRED`.
