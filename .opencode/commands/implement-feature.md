---
description: Hand analyst output to the architect — produces an implementation plan before any code is written
agent: flowbit-architect
model: opencode-go/glm-5.1
---

The analyst has completed the feature analysis above (marked "Ready for Architect review"). Read the analysis and the following context files:

1. `.opencode/contexts/architecture.md`
2. `.opencode/contexts/code-standards.md`
3. `.opencode/contexts/progress-tracker.md`

Produce a structured implementation plan using your output format. Verify all architecture invariants before proposing any change.

If the analyst output contains unresolved open questions, return it to the analyst — do not proceed with planning.

When the plan is complete, end your output with: "Ready for implementation."