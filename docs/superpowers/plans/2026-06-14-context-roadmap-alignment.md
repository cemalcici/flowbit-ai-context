# Context and Roadmap Alignment Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Align the Flowbit context docs and feature spec set around a 6-practice product vision with feature-first execution and a phase/practice/spec roadmap model.

**Architecture:** This is a documentation-only change set. Update the product-level narrative first, then the Kanban philosophy map, then the execution tracker, then the workflow/technical wording, and finally standardize the feature-spec filenames and metadata so every layer tells the same story.

**Tech Stack:** Markdown docs, OpenCode context files, git, ripgrep, bash verification commands

---

## File map

- `docs/superpowers/specs/2026-06-14-context-roadmap-alignment-design.md` — approved design source; use this as the execution contract.
- `.opencode/contexts/project-overview.md` — product-level vision, feature map, scope boundaries, and success criteria.
- `.opencode/contexts/kanban-6-practices-for-personal-use.md` — philosophy and practice-to-feature/spec mapping.
- `.opencode/contexts/progress-tracker.md` — active phase/spec tracker and roadmap artifact.
- `.opencode/contexts/ai-workflow-rules.md` — workflow contract for feature-first execution against context docs and specs.
- `.opencode/contexts/architecture.md` — durable architecture rules; may need wording cleanup only if release-language is misleading.
- `.opencode/contexts/ui-context.md` — durable UI rules; may need wording cleanup only if release-language is misleading.
- `.opencode/contexts/code-standards.md` — durable coding rules; may need wording cleanup only if release-language is misleading.
- `.opencode/contexts/specs/feature-01-auth.md` — auth spec; add shared metadata header.
- `.opencode/contexts/specs/feature-02.board.md` → `.opencode/contexts/specs/feature-02-board.md` — rename to canonical feature filename.
- `.opencode/contexts/specs/feature-03.columns.md` → `.opencode/contexts/specs/feature-03-columns.md` — rename to canonical feature filename.
- `.opencode/contexts/specs/feature-04.cards.md` → `.opencode/contexts/specs/feature-04-cards.md` — rename to canonical feature filename.
- `.opencode/contexts/specs/feature-05-tags.md` — tags spec; add shared metadata header.
- `.opencode/contexts/specs/feature-06-dod-templates.md` — DoD template spec; add shared metadata header.
- `.opencode/contexts/specs/feature-07-notes.md` — notes spec; add shared metadata header.

## Task 1: Reframe `project-overview.md` around vision vs current release

**Files:**
- Modify: `.opencode/contexts/project-overview.md`

- [ ] **Step 1: Capture the current Practice-1 framing before editing**

Run: `rg -n "Practice 1|Practice 2|Practice 3|Practice 4|Practice 5|Practice 6|In Scope|Out of Scope" "/home/deploy/projects/flowbit-ai-context/.opencode/contexts/project-overview.md"`
Expected: matches show the current wording is centered on Practice 1 and a single mixed scope section.

- [ ] **Step 2: Replace the overview/scope framing with a two-layer scope model**

Edit `.opencode/contexts/project-overview.md` so the top-level structure includes these exact headings:

```md
## Product Vision
## Goals
## Core User Flow
## Features
## Practice Coverage Overview
## Product Vision Scope
## Current Release Scope
## Not in Current Release
## Out of Product Scope
## Success Criteria
```

Make the product-vision prose state these points explicitly:

```md
Flowbit is a personal Kanban system for individuals who want to learn and apply all six Kanban practices in a way that fits their own life and work. The product is delivered incrementally, feature by feature, but its long-term product vision spans the full six-practice model rather than only the first practice.
```

- [ ] **Step 3: Add a practice-coverage summary to the feature map**

Insert a compact section that maps the current feature set to practices using wording like this:

```md
## Practice Coverage Overview

- **Practice 1 — Visualise the workflow:** primarily served by board, column, card, tag, and notes features.
- **Practice 2 — Limit work in progress:** currently introduced through WIP visibility and user-authored WIP limits; stricter enforcement can arrive in later specs.
- **Practice 3 — Manage flow:** introduced incrementally through flow-related data foundations now, with dedicated analysis features scheduled later.
- **Practice 4 — Make process policies explicit:** served by board policies, column transition policies, card-level DoD, and DoD templates.
- **Practice 5 — Implement feedback loops:** planned as a later feature wave with review/retrospective capabilities.
- **Practice 6 — Improve collaboratively, evolve experimentally:** supported by editable board/policy structures now and expanded later through self-evaluation and system-evolution features.
```

- [ ] **Step 4: Split scope boundaries cleanly**

Rewrite the scope sections so they distinguish between the whole product and the current delivery wave. Make the headings and bullets follow this shape:

```md
## Product Vision Scope
- All six Kanban practices are part of the product vision.
- Delivery remains feature-first and spec-by-spec.

## Current Release Scope
- Authentication
- Single-board setup and management
- Columns, cards, tags, DoD templates, and notes
- Foundations for later practice coverage where already described in approved specs

## Not in Current Release
- Dedicated flow analytics screens
- Weekly review / retrospective interfaces
- Self-evaluation dashboards

## Out of Product Scope
- Multi-user collaboration in this version line
- External calendar/service integrations unless added by later product decisions
```

- [ ] **Step 5: Verify the new section model is present**

Run: `rg -n "## Product Vision|## Practice Coverage Overview|## Product Vision Scope|## Current Release Scope|## Not in Current Release|## Out of Product Scope" "/home/deploy/projects/flowbit-ai-context/.opencode/contexts/project-overview.md"`
Expected: all six headings are present exactly once.

- [ ] **Step 6: Commit the project overview rewrite**

```bash
git add .opencode/contexts/project-overview.md
git commit -m "docs: reframe project overview scope"
```

## Task 2: Map all 6 practices to roadmap-aware capability language

**Files:**
- Modify: `.opencode/contexts/kanban-6-practices-for-personal-use.md`

- [ ] **Step 1: Find every "this version" statement that must become timeline-aware**

Run: `rg -n "this version|planned for a future version|Fully covered|Partially covered|Not present" "/home/deploy/projects/flowbit-ai-context/.opencode/contexts/kanban-6-practices-for-personal-use.md"`
Expected: matches identify the sections that currently flatten roadmap state into a single-version statement.

- [ ] **Step 2: Standardize the structure of each practice section**

Rewrite each of the 6 practice sections so they each contain these four labeled sub-parts in this order:

```md
**In team Kanban:**
**In personal use:**
**In Flowbit:**
**Related specs:**
```

Under `**In Flowbit:**`, use timeline-aware language such as `foundational now`, `progressively realized`, `planned for a later phase`, or `supported by current specs` instead of `this version`.

- [ ] **Step 3: Add explicit related-spec mapping for every practice**

Use these spec relationships directly in the document:

```md
Practice 1 → feature-02-board, feature-03-columns, feature-04-cards, feature-05-tags, feature-07-notes
Practice 2 → feature-03-columns, plus later WIP-enforcement / flow-discipline specs
Practice 3 → feature-04-cards as data foundation (`enteredColumnAt`), plus later flow-analysis specs
Practice 4 → feature-02-board, feature-03-columns, feature-04-cards, feature-06-dod-templates
Practice 5 → later review / retrospective specs
Practice 6 → feature-02-board, feature-06-dod-templates, plus later self-evaluation / system-evolution specs
```

- [ ] **Step 4: Verify that no practice section still uses the old version-bound wording**

Run: `rg -n "this version|Fully covered|Partially covered|Not present" "/home/deploy/projects/flowbit-ai-context/.opencode/contexts/kanban-6-practices-for-personal-use.md"`
Expected: no matches.

- [ ] **Step 5: Commit the practice-map rewrite**

```bash
git add .opencode/contexts/kanban-6-practices-for-personal-use.md
git commit -m "docs: align kanban practice roadmap"
```

## Task 3: Restructure `progress-tracker.md` into a roadmap + execution tracker

**Files:**
- Modify: `.opencode/contexts/progress-tracker.md`

- [ ] **Step 1: Capture the current tracker sections before editing**

Run: `rg -n "## Current Phase|## Current Goal|## Completed|## In Progress|## Next Up|## Open Questions|## Architecture Decisions|## Session Notes" "/home/deploy/projects/flowbit-ai-context/.opencode/contexts/progress-tracker.md"`
Expected: matches show a queue-oriented tracker without the full phase/practice/spec roadmap structure.

- [ ] **Step 2: Replace the tracker headings with the new roadmap model**

Edit `.opencode/contexts/progress-tracker.md` so it contains these exact headings:

```md
## Current Phase
## Current Active Spec
## Roadmap Overview
## Completed Specs
## In Progress
## Next Up
## Open Questions
## Recent Context Decisions
```

Remove `## Current Goal`, `## Completed`, `## Architecture Decisions`, and `## Session Notes` after migrating their content into the new sections.

- [ ] **Step 3: Write the roadmap hierarchy explicitly**

In `## Roadmap Overview`, add a phase/practice/spec structure like this:

```md
- **Phase 1 — Core system foundation**
  - Focus: enabling access and core board behavior
  - Practices advanced: foundational support for P1, P4, and later P2/P3/P6 work
  - Specs:
    1. `feature-01-auth.md`
    2. `feature-02-board.md`
    3. `feature-03-columns.md`
    4. `feature-04-cards.md`
    5. `feature-05-tags.md`
    6. `feature-06-dod-templates.md`
    7. `feature-07-notes.md`
- **Phase 2 — Flow discipline and analysis**
  - Focus: deeper Practice 2 and Practice 3 capabilities
- **Phase 3 — Feedback loops and self-evolution**
  - Focus: Practice 5 and fuller Practice 6 support
```

- [ ] **Step 4: Make the active execution state concrete**

Set the active work fields so they read in substance like this:

```md
## Current Phase
Phase 1 — Core system foundation

## Current Active Spec
`specs/feature-01-auth.md` — registration, sign-in, session persistence, protected routes
```

Keep `Open Questions` as `None` unless the rewrite itself surfaces a real ambiguity.

- [ ] **Step 5: Verify the tracker now exposes the new roadmap headings and canonical feature filenames**

Run: `rg -n "## Current Active Spec|## Roadmap Overview|feature-02-board|feature-03-columns|feature-04-cards" "/home/deploy/projects/flowbit-ai-context/.opencode/contexts/progress-tracker.md"`
Expected: the new headings and hyphenated filenames are present.

- [ ] **Step 6: Commit the tracker restructure**

```bash
git add .opencode/contexts/progress-tracker.md
git commit -m "docs: restructure progress tracker roadmap"
```

## Task 4: Align workflow and technical context wording with the new product narrative

**Files:**
- Modify: `.opencode/contexts/ai-workflow-rules.md`
- Modify if needed: `.opencode/contexts/architecture.md`
- Modify if needed: `.opencode/contexts/ui-context.md`
- Modify if needed: `.opencode/contexts/code-standards.md`

- [ ] **Step 1: Rewrite the workflow source-of-truth language**

Edit `.opencode/contexts/ai-workflow-rules.md` so the opening approach section states these points explicitly:

```md
- Context docs define product vision, system boundaries, standards, and roadmap structure.
- Feature specs define behavior and acceptance criteria for one execution unit at a time.
- Practice coverage may span multiple feature specs.
- Implementation still proceeds one active feature unit at a time, following `progress-tracker.md`.
```

- [ ] **Step 2: Add a feature-first / practice-aware sentence to the scoping rules**

Insert wording like this into the scoping section:

```md
Flowbit is delivered feature-first, but the roadmap is evaluated against all six Kanban practices. A single spec may advance more than one practice, and a single practice may require multiple specs across multiple phases.
```

- [ ] **Step 3: Scan the technical context docs for misleading release-bound wording**

Run: `rg -n "this version|future version|planned for a future version|covered in this version" "/home/deploy/projects/flowbit-ai-context/.opencode/contexts/architecture.md" "/home/deploy/projects/flowbit-ai-context/.opencode/contexts/ui-context.md" "/home/deploy/projects/flowbit-ai-context/.opencode/contexts/code-standards.md"`
Expected: either no matches or a short list of wording that should be cleaned up for consistency.

- [ ] **Step 4: Clean only wording that confuses durable standards with release scope**

If Step 3 finds matches, edit only those sentences. Preserve every technical rule and invariant. The acceptable transformation is:

```md
bad: "X is not part of this version"
good: "X is not part of the current delivery wave" or "X is scheduled for a later feature phase"
```

Do not introduce new technical decisions in these files.

- [ ] **Step 5: Verify workflow docs now mention both context-doc authority and multi-spec practice coverage**

Run: `rg -n "product vision|practice coverage may span multiple feature specs|one active feature unit at a time" "/home/deploy/projects/flowbit-ai-context/.opencode/contexts/ai-workflow-rules.md"`
Expected: all three concepts are present.

- [ ] **Step 6: Commit the workflow-context alignment**

```bash
git add .opencode/contexts/ai-workflow-rules.md .opencode/contexts/architecture.md .opencode/contexts/ui-context.md .opencode/contexts/code-standards.md
git commit -m "docs: align workflow context narrative"
```

## Task 5: Standardize feature-spec filenames and metadata headers

**Files:**
- Modify: `.opencode/contexts/specs/feature-01-auth.md`
- Rename: `.opencode/contexts/specs/feature-02.board.md` → `.opencode/contexts/specs/feature-02-board.md`
- Rename: `.opencode/contexts/specs/feature-03.columns.md` → `.opencode/contexts/specs/feature-03-columns.md`
- Rename: `.opencode/contexts/specs/feature-04.cards.md` → `.opencode/contexts/specs/feature-04-cards.md`
- Modify: `.opencode/contexts/specs/feature-05-tags.md`
- Modify: `.opencode/contexts/specs/feature-06-dod-templates.md`
- Modify: `.opencode/contexts/specs/feature-07-notes.md`

- [ ] **Step 1: Rename the three non-canonical spec filenames**

Run:

```bash
mv "/home/deploy/projects/flowbit-ai-context/.opencode/contexts/specs/feature-02.board.md" "/home/deploy/projects/flowbit-ai-context/.opencode/contexts/specs/feature-02-board.md"
mv "/home/deploy/projects/flowbit-ai-context/.opencode/contexts/specs/feature-03.columns.md" "/home/deploy/projects/flowbit-ai-context/.opencode/contexts/specs/feature-03-columns.md"
mv "/home/deploy/projects/flowbit-ai-context/.opencode/contexts/specs/feature-04.cards.md" "/home/deploy/projects/flowbit-ai-context/.opencode/contexts/specs/feature-04-cards.md"
```

Expected: commands exit with no output.

- [ ] **Step 2: Add the shared metadata block to every feature spec**

At the top of each feature file, immediately below the `# Feature XX — ...` title, insert this section structure:

```md
## Status

## Purpose

## Serves Practices

## Dependencies

## Non-Goals
```

Then populate each file with these concrete values:

```md
feature-01-auth.md
- Status: Active
- Purpose: Establish account access, session persistence, and route protection for all later features.
- Serves Practices: Enabling capability; no direct Kanban practice implementation.
- Dependencies: None.

feature-02-board.md
- Status: Ready
- Purpose: Create the user's single board and board-level definitions.
- Serves Practices: Practice 1, Practice 4, Practice 6.
- Dependencies: Feature 01 — Auth.

feature-03-columns.md
- Status: Ready
- Purpose: Define workflow stages, WIP visibility, and column policies.
- Serves Practices: Practice 1, Practice 2, Practice 4.
- Dependencies: Feature 02 — Board.

feature-04-cards.md
- Status: Ready
- Purpose: Represent and move work items with DoD and card metadata.
- Serves Practices: Practice 1, Practice 4; foundational support for Practice 3 and Practice 6.
- Dependencies: Feature 03 — Columns.

feature-05-tags.md
- Status: Ready
- Purpose: Filter the board by context-specific tags.
- Serves Practices: Practice 1.
- Dependencies: Feature 04 — Cards.

feature-06-dod-templates.md
- Status: Ready
- Purpose: Reuse personal definitions of done across similar tasks.
- Serves Practices: Practice 4, Practice 6.
- Dependencies: Feature 04 — Cards.

feature-07-notes.md
- Status: Ready
- Purpose: Keep task-linked notes and searchable knowledge inside the same system.
- Serves Practices: Practice 1; foundational support for later flow understanding.
- Dependencies: Feature 04 — Cards.
```

Move existing out-of-scope bullets under `## Non-Goals` or keep a `## Scope` section only if the wording stays consistent with the new header model.

- [ ] **Step 3: Verify the spec directory and references now use only canonical filenames**

Run: `rg -n "feature-02\.board|feature-03\.columns|feature-04\.cards" "/home/deploy/projects/flowbit-ai-context/.opencode/contexts"`
Expected: no matches.

- [ ] **Step 4: Verify every feature spec exposes the shared metadata headings**

Run: `rg -n "## Status|## Purpose|## Serves Practices|## Dependencies|## Non-Goals" "/home/deploy/projects/flowbit-ai-context/.opencode/contexts/specs"`
Expected: each of the seven spec files contains all five headings.

- [ ] **Step 5: Commit the spec standardization pass**

```bash
git add .opencode/contexts/specs
git commit -m "docs: standardize feature spec metadata"
```

## Task 6: Run final verification across the context set

**Files:**
- Verify: `.opencode/contexts/*.md`
- Verify: `.opencode/contexts/specs/*.md`

- [ ] **Step 1: Prove the main context docs now describe all 6 practices and phased delivery**

Run: `rg -n "all 6|all six|Current Release Scope|Roadmap Overview|Related specs|Practice Coverage Overview" "/home/deploy/projects/flowbit-ai-context/.opencode/contexts"`
Expected: matches show the new vision/release/practice/roadmap vocabulary across the context set.

- [ ] **Step 2: Prove no old spec filenames remain in the live context set**

Run: `rg -n "feature-02\.board|feature-03\.columns|feature-04\.cards" "/home/deploy/projects/flowbit-ai-context/.opencode/contexts"`
Expected: no matches.

- [ ] **Step 3: Prove the old Practice-1-only phrasing is gone from the product docs**

Run: `rg -n "foundational layer|Fully covered|This feature implements the primary surface of Flowbit and is the direct expression of Kanban Practice 1" "/home/deploy/projects/flowbit-ai-context/.opencode/contexts/project-overview.md" "/home/deploy/projects/flowbit-ai-context/.opencode/contexts/kanban-6-practices-for-personal-use.md"`
Expected: no matches.

- [ ] **Step 4: Inspect the final doc-only change set**

Run: `git diff -- .opencode/contexts docs/superpowers/specs/2026-06-14-context-roadmap-alignment-design.md`
Expected: diff shows only approved documentation edits and no application-source changes.

- [ ] **Step 5: Commit the final verification checkpoint if any unstaged doc edits remain**

```bash
git status --short
```

Expected: no unstaged documentation edits remain. If there are edits left, stage them and create a final commit:

```bash
git add .opencode/contexts docs/superpowers/specs/2026-06-14-context-roadmap-alignment-design.md
git commit -m "docs: finalize context roadmap alignment"
```

## Self-review checklist

- Confirm every accepted design point from `docs/superpowers/specs/2026-06-14-context-roadmap-alignment-design.md` maps to at least one task above.
- Search this plan for unresolved placeholders, catch-all phrases, and markup stubs before execution.
- Confirm the canonical filenames in Task 5 match the filenames referenced in Task 3 and Task 6.

## Execution handoff

Plan complete and saved to `docs/superpowers/plans/2026-06-14-context-roadmap-alignment.md`. Two execution options:

**1. Subagent-Driven (recommended)** - I dispatch a fresh subagent per task, review between tasks, fast iteration

**2. Inline Execution** - Execute tasks in this session using executing-plans, batch execution with checkpoints

Which approach?
