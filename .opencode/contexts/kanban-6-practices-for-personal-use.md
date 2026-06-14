# Kanban's 6 Practices for Personal Use

This document defines the philosophical foundation of Flowbit. It
describes how each of Kanban's six core practices is interpreted and
applied in the context of a single individual managing their own life and
work — not a team. Every feature in Flowbit exists to serve one or more
of these practices.

When implementing any feature, refer to this document to verify that the
implementation serves the intended practice and does not contradict its
personal-use interpretation.

**Timeline labels used in this document:**

- **Foundational now** — the practice is directly served by the current feature set.
- **Supported by current specs** — some aspects are implemented; others await later phases.
- **Progressively realized** — the data or structural foundation exists now; full capability unfolds in future specs.
- **Planned for a later phase** — not yet started; scheduled for a future feature wave.

---

## Practice 1 — Visualise the workflow

**In team Kanban:** Make the team's shared work visible so everyone
understands what is happening, where work is stuck, and what is next.

**In personal use:** Externalise everything that lives in the user's head.
No task, responsibility, or idea should be stored mentally — it belongs
on the board. Every column is not a generic status label but a real step
in the user's personal workflow, defined by the user in their own words.
Creating a column is not a technical action; it is the user answering the
question: "What does this stage of work mean to me?" The board setup
process — naming columns, writing purpose descriptions, defining card
types — is deliberately designed as an act of self-definition, not just
configuration.

**In Flowbit:** Foundational now. Board, column, card, tag, and note
features provide the direct implementation of this practice, making the
user's personal workflow fully visible and externally stored.

**Related specs:** feature-02-board, feature-03-columns, feature-04-cards,
feature-05-tags, feature-07-notes

---

## Practice 2 — Limit work in progress (WIP)

**In team Kanban:** Restrict the number of items in progress at once to
expose bottlenecks and maintain team focus.

**In personal use:** Context-switching is the primary enemy of individual
flow. A WIP limit is not a rule imposed from outside — it is a personal
commitment the user makes to themselves. When a user sets a WIP limit on
a column, they are documenting how much parallel work they believe they
can handle without losing focus. The limit is written alongside the
reason for it in the column's meta information.

**In Flowbit:** Supported by current specs. The WIP counter
(current / limit) is displayed visually on each column header with three
states: within limit, at limit, and over limit. The visual indicator
provides awareness, but automatic enforcement is planned for a later phase
as part of deeper flow-discipline capabilities.

**Related specs:** feature-03-columns (WIP counter display). Future
WIP enforcement and deeper flow-discipline capabilities belong to later
specs.

---

## Practice 3 — Manage flow

**In team Kanban:** Measure and optimise how work moves through the
system. Track cycle time and lead time. Identify and remove blockers.

**In personal use:** "Where do I slow down?" is the central question.
Flow management for an individual means understanding which kinds of work
get stuck, how long tasks actually take versus how long they were expected
to take, and what patterns emerge over time. This practice transforms
anecdotal self-knowledge into observable data.

**In Flowbit:** Progressively realized. Card timestamps (when a card
enters and leaves each column) are recorded as the data foundation for
future flow analysis. The raw data exists now; dedicated analytics
screens for cycle time and lead time visualisation are planned for a later
phase.

**Related specs:** feature-04-cards (timestamped card movement as the
flow-data foundation), feature-07-notes (searchable task-linked notes as
supporting context for later flow understanding). Dedicated flow-analysis
specs are planned for a later phase.

---

## Practice 4 — Make process policies explicit

**In team Kanban:** Write down the rules everyone follows. When is a
task done? What must be true before a card moves to the next column?
Shared, visible policies eliminate ambiguity.

**In personal use:** This practice is about the user clarifying their own
standards — to themselves. What does "done" mean for this type of task?
What must be true before I start something? Writing these answers down
forces precision and prevents the gradual lowering of personal standards
that happens when rules live only in one's head.

**In Flowbit:** Supported by current specs. Three layers of explicit
policy exist: (1) each column has a user-authored transition policy
defining what must be true before a card enters it; (2) each card has a
Definition of Done checklist that the user writes before starting work;
(3) card types (Expedite, Fixed-date, Standard, and Intangible) are defined
by the user in their own words in the board's meta information. These
three layers together constitute Flowbit's implementation of this
practice.

**Related specs:** feature-02-board, feature-03-columns, feature-04-cards,
feature-06-dod-templates

---

## Practice 5 — Implement feedback loops

**In team Kanban:** Run regular retrospectives and review meetings.
Use metrics to inspect the system and adapt it. Feedback is structured
and recurring, not ad hoc.

**In personal use:** This practice is the user's regular confrontation
with their own data. A weekly review — what was completed, what got
stuck, what sat in the Blocked column — is the feedback loop. The goal
is not to produce a report but to ask: "Is this system working for me,
and what would make it better?"

**In Flowbit:** Planned for a later phase as part of the feedback-loop
feature wave.

**Related specs:** later review / retrospective specs

---

## Practice 6 — Improve collaboratively, evolve experimentally

**In team Kanban:** The team collectively evolves the system over time,
using shared observation and agreement to make changes.

**In personal use:** "Collaboratively" becomes a dialogue between the
user's present self and their past self. The user looks at how their
board has evolved, what policies they have changed, and what the data
reveals about their working patterns. The system is never a fixed
template — it is a living structure that matures as the user's
self-knowledge deepens. Every update to a column policy, every revised
card type definition, and every adjusted WIP limit is an act of
collaborative improvement with one's past self.

**In Flowbit:** Supported by current specs. The board meta information,
column purpose descriptions, and policy fields create the conditions for
the user to revisit and refine their system over time. A dedicated
self-evaluation dashboard and historical comparison view are planned for
a later phase as the system evolves.

**Related specs:** feature-02-board (board meta and policy fields as
self-evaluation substrate), feature-04-cards (editable card metadata and
DoD structures as part of the evolving system surface),
feature-06-dod-templates (reusable DoD patterns as evolutionary building
blocks). Later self-evaluation and system-evolution specs complete this
practice.
