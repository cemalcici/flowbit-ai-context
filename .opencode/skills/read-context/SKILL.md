---
name: read-context
description: Load and summarise all Flowbit context files — use at the start of every new session or before any task that requires full project awareness
---

## What I do

I read all Flowbit context files in the correct order and produce a
structured summary of the current project state, active feature, and
any open questions that must be resolved before work continues.

## When to use me

- At the start of every new OpenCode session.
- Before beginning any implementation task.
- When you are unsure what the current project state or active feature is.
- When an agent needs full project context before making a decision.

## Steps

Read the following files in this exact order:

1. `.opencode/context/project-overview.md`
2. `.opencode/context/architecture.md`
3. `.opencode/context/ui-context.md`
4. `.opencode/context/code-standards.md`
5. `.opencode/context/ai-workflow-rules.md`
6. `.opencode/context/kanban-6-practices-for-personal.md`
7. `.opencode/context/progress-tracker.md`

## Output

Produce a summary with the following sections:

```
## Project
[One sentence: what Flowbit is and who it is for]

## Current phase
[Phase name and current goal from progress-tracker.md]

## Active feature
[Feature name, spec file, and one-sentence description]

## Completed features
[Bullet list of completed feature names]

## Open questions
[Bullet list from progress-tracker.md, or "None"]

## Architecture reminders
[The 7 invariants from architecture.md, listed briefly]

## Ready to proceed
[Yes — state the next recommended action]
[No — list what must be resolved first]
```