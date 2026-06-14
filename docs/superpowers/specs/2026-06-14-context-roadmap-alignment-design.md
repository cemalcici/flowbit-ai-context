# Context and Roadmap Alignment Design

## Goal

Align the Flowbit context documents and feature spec set around a single
product narrative:

- Flowbit's product vision covers all 6 Kanban practices.
- Delivery remains incremental and feature-first.
- Context docs describe vision, boundaries, and roadmap structure.
- Feature specs describe concrete behavior and acceptance criteria.

This update is a documentation-alignment change, not a product-expansion
change.

## Problem Summary

The current context set mixes three different scopes in ways that create
confusion:

1. Some documents describe Flowbit as if the product is primarily or only
   about Kanban Practice 1.
2. Some documents already include capabilities that support Practices 2–6
   or future phases.
3. `progress-tracker.md` is optimized for the current implementation queue,
   but not for the full roadmap hierarchy the project now needs.

There is also spec-set inconsistency:

- spec files are feature-first, but their practice coverage is not exposed
  consistently
- filenames under `.opencode/contexts/specs/` are not fully standardized
  (`feature-02.board.md`, `feature-03.columns.md`, `feature-04.cards.md`)
- spec headers do not follow a shared metadata pattern

## Approved Direction

The approved direction is **vision-first, feature-driven documentation**.

That means:

- the product vision explicitly includes all 6 Kanban practices
- execution remains feature-by-feature
- future practices are documented at a high level in context docs
- detailed behavior remains in individual feature specs
- roadmap tracking is organized as phase → practice → spec → active spec

## Scope

### In scope

- `project-overview.md`
- `kanban-6-practices-for-personal-use.md`
- `progress-tracker.md`
- `ai-workflow-rules.md`
- light language cleanup in `architecture.md`, `ui-context.md`, and
  `code-standards.md` if wording implies the wrong release boundary or
  product scope
- `.opencode/contexts/specs/` filename consistency
- shared spec metadata structure for all feature specs

### Out of scope

- changing product behavior beyond what is already intended
- adding new features that do not already belong to the 6-practice roadmap
- rewriting technical architecture unless a wording fix is required for
  consistency
- implementation planning for application code
- application code changes
- git commits unless explicitly requested

## Information Architecture

The documentation set will use one clear hierarchy:

1. **Product vision**
   - Flowbit is a personal Kanban system intended to realize all 6 Kanban
     practices over time.

2. **Practice map**
   - Each Kanban practice is interpreted for personal use and mapped to one
     or more product capabilities and feature specs.

3. **Release / phase map**
   - The docs distinguish long-term product scope from the currently active
     delivery wave.

4. **Feature specs**
   - Specs remain feature-first and define behavior, dependencies, non-goals,
     and acceptance criteria.

5. **Execution state**
   - The tracker identifies which phase is active, which spec is active, what
     is complete, and what questions remain open.

## Canonical Vocabulary

The following terms will be standardized across context docs:

- **Product Vision** — the full long-term Flowbit scope across all 6
  Kanban practices
- **Current Release Scope** or **Current Delivery Wave** — the subset of
  capabilities currently targeted for implementation
- **Practice Coverage** — which practices a capability or spec supports
- **Feature Spec** — the behavior-level document for one implementation unit
- **Active Spec** — the single feature spec currently being executed
- **Phase** — a roadmap grouping of related specs and practice progress

## File-by-File Design

### 1. `project-overview.md`

This file becomes the main product-level narrative.

It will be revised to:

- clearly state that Flowbit's product vision spans all 6 Kanban practices
- separate **Product Vision Scope** from **Current Release Scope**
- keep the feature map feature-first
- add or clarify a practice-coverage view so features can be related back to
  the Kanban model without making the document implementation-heavy
- split today's mixed out-of-scope language into:
  - not in current release
  - out of product scope

#### Expected effect

Readers can understand both the full destination and the current delivery
boundary without confusing one for the other.

### 2. `kanban-6-practices-for-personal-use.md`

This file remains the philosophical center, but becomes more explicitly tied
to the roadmap.

Each practice section will include:

- the personal-use interpretation
- the high-level Flowbit capability it drives
- which current or planned specs contribute to it
- whether the practice is currently foundational, partially delivered, or
  scheduled for a later phase

The phrase "this version" will be replaced with timeline-aware language that
does not collapse product vision into a single release boundary.

#### Expected effect

The practice document becomes a roadmap-aware philosophy document instead of a
static coverage snapshot.

### 3. `progress-tracker.md`

This file will move from a narrow next-steps list to a structured roadmap and
execution tracker.

Proposed sections:

- Current Phase
- Current Active Spec
- Roadmap Overview
  - phase
  - related practices
  - specs in delivery order
- Completed Specs
- In Progress
- Next Up
- Open Questions
- Recent Context Decisions

#### Roadmap model

The tracker will not imply that practices are implemented one-by-one in a
strict sequence. Instead, it will show that practices are progressively
realized across multiple feature specs.

Examples:

- Auth is an enabling capability, not a direct Kanban-practice feature.
- Board, Columns, and Cards strongly serve Practice 1 while also laying
  groundwork for Practices 2, 4, and 6.
- DoD templates primarily serve Practice 4 and secondarily support Practice 6.
- Future flow-analysis features will primarily serve Practice 3.
- Future retrospective/review features will primarily serve Practice 5.

#### Expected effect

The tracker becomes useful both as a roadmap artifact and as an execution
artifact.

### 4. `ai-workflow-rules.md`

This file will preserve the one-feature-at-a-time implementation rule, but it
will clarify how that rule relates to the broader product vision.

It will explicitly state that:

- implementation proceeds feature-first
- practice coverage can span multiple specs
- context docs are the source of truth for vision, scope, and boundaries
- specs are the source of truth for detailed behavior within a given unit

#### Expected effect

The workflow rules stop sounding narrower than the actual product vision.

### 5. `architecture.md`, `ui-context.md`, `code-standards.md`

These files do not need structural rewrites unless contradictions are found.

They may receive small wording fixes when needed to distinguish:

- durable architecture standards
- current-release statements
- future-roadmap references

#### Expected effect

Technical context remains stable while release-language confusion is removed.

### 6. `.opencode/contexts/specs/`

The spec set remains feature-first.

Two changes are required:

#### A. Filename standardization

Rename inconsistent files so all feature specs follow one naming convention.

Target pattern:

- `feature-01-auth.md`
- `feature-02-board.md`
- `feature-03-columns.md`
- `feature-04-cards.md`
- `feature-05-tags.md`
- `feature-06-dod-templates.md`
- `feature-07-notes.md`

#### B. Shared spec header structure

Every feature spec will use a common top-level metadata pattern:

- Title
- Status
- Purpose
- Serves Practices
- Dependencies
- Non-Goals
- Acceptance Criteria
- Notes / Open Questions

The body can still include additional sections such as Context, Scope, Data
Model, API Routes, and UI where relevant.

#### Expected effect

Specs remain practical for implementation, while practice alignment and
dependency tracking become explicit.

## Alternatives Considered

### Option A — Minimal contradiction cleanup

Only fix the most obvious conflicts.

Rejected because it would leave the relationship between vision, practices,
roadmap, and specs underspecified.

### Option B — Vision-first, feature-driven documentation

Adopt a full product-vision layer while keeping delivery feature-first.

Approved because it preserves implementation clarity while making the roadmap
and philosophy coherent.

### Option C — Practice-first documentation structure

Reorganize the entire docs set primarily around the 6 practices.

Rejected because it would make daily execution less direct and weaken the
feature-first workflow already established by the project.

## Constraints

- Future practices should be described at a high level in context docs, not as
  detailed behavior commitments.
- Behavior details belong in feature specs.
- No new product behavior should be invented during this alignment pass.
- Documentation must support a feature-first implementation workflow.
- The context set must remain understandable to agents starting from
  `AGENTS.md` and the startup checklist.

## Acceptance Criteria

This design is successful when all of the following are true:

1. `project-overview.md` separates product vision from current release scope.
2. No main context doc incorrectly frames Flowbit as a Practice-1-only
   product.
3. `kanban-6-practices-for-personal-use.md` maps each practice to relevant
   features/specs at a high level.
4. `progress-tracker.md` reads as a phase → practice → spec → active spec
   execution artifact.
5. The spec set remains feature-first while exposing practice coverage and
   dependencies explicitly.
6. Spec filenames and shared header structure are consistent.
7. Future-practice details stay high-level in context docs and concrete in
   specs.

## Implementation Order for the Documentation Update

If this design is approved for execution, the documentation changes should be
applied in this order:

1. Standardize the shared vocabulary.
2. Update `project-overview.md`.
3. Update `kanban-6-practices-for-personal-use.md`.
4. Update `progress-tracker.md`.
5. Update `ai-workflow-rules.md`.
6. Apply any necessary wording cleanup to `architecture.md`, `ui-context.md`,
   and `code-standards.md`.
7. Standardize the spec filenames and shared spec header structure.

## Risks and Handling

- **Risk:** Context docs become too detailed about future work.
  **Handling:** Keep future practice descriptions high-level and defer behavior
  detail to feature specs.

- **Risk:** The tracker becomes too abstract for daily execution.
  **Handling:** Keep a dedicated Active Spec field and preserve a concrete
  Next Up section.

- **Risk:** Practice mapping becomes misleading when one spec serves multiple
  practices.
  **Handling:** Treat practice coverage as a many-to-many relationship and
  avoid implying strict one-practice-at-a-time delivery.

- **Risk:** Renames in `specs/` break references.
  **Handling:** Update all references in the same documentation change set and
  verify with repository-wide searches.
