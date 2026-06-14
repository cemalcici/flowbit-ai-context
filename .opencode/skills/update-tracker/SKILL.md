---
name: update-tracker
description: Update progress-tracker.md after completing a feature unit — use after reviewer approval and before running /done
---

## What I do

I update `.opencode/contexts/progress-tracker.md` to reflect the current
state of the project after a feature unit is completed. I move the
completed feature from "In Progress" to "Completed", set the next feature
as the current goal, and record session notes for future sessions.

## When to use me

- After the reviewer returns APPROVED for the current feature.
- Before running `/done`.
- After any significant architectural decision that changes the project
  state but does not complete a full feature unit.

## Steps

1. Read `.opencode/contexts/progress-tracker.md` to understand the
   current state.

2. Identify the completed feature from the "In Progress" section.

3. Update the following sections in order:

   **Current Phase**
   Update if the phase has changed (e.g. from "In progress" to
   "Ready for next feature").

   **Current Goal**
   Set to the next feature in the "Next Up" list.

   **Completed**
   Add an entry for the completed feature:
   ```
   - `feature-XX-name.md` — [one-sentence summary of what was
     implemented]. Completed: [today's date].
   ```

   **In Progress**
   Replace with the next feature from "Next Up":
   ```
   - `feature-XX-name.md` — [feature description]
   ```

   **Next Up**
   Remove the feature that has moved to "In Progress".

   **Session Notes**
   Append a new entry (do not delete previous entries):
   ```
   ### Session — [today's date]
   - Completed: [feature name]
   - Architectural decisions: [any decisions made, or "None"]
   - Deviations from spec: [any deviations and reasons, or "None"]
   - Open questions for future features: [any new questions, or "None"]
   ```

4. If any architectural decision was made during this feature that is
   not yet reflected in `.opencode/contexts/architecture.md`, flag it
   explicitly in the output — do not silently skip it.

## Output

```
## Tracker updated

- Moved to Completed: [feature name]
- Current goal: [next feature name]
- In Progress: [next feature name]

## Architecture updates required
[List any architecture.md sections that need updating, or "None"]

## Ready for /done
[Yes — all sections updated correctly]
[No — list what is missing]
```