---
description: Mark the current feature as complete — updates progress-tracker.md and advances to the next feature
agent: flowbit-architect
model: opencode-go/glm-5.1
---

The reviewer has approved the implementation (marked APPROVED).

Update `.opencode/contexts/progress-tracker.md` as follows:

1. Move the current feature from "In Progress" to "Completed". Include:
   - Feature name and spec file reference.
   - One-sentence summary of what was implemented.
   - Date completed (today's date).

2. Update "Current Goal" to the next feature in the "Next Up" list.

3. Move the next feature from "Next Up" to "In Progress".

4. Add a "Session Notes" entry summarising:
   - Any architectural decisions made during this feature.
   - Any deviations from the original spec (and why).
   - Any open questions discovered that affect future features.

5. If any architecture decision was made during implementation that is not yet reflected in `architecture.md`, update that file now.

End your output with: "[Feature name] marked complete. Next: [next feature name]."