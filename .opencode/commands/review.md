---
description: Run the reviewer — checks spec compliance, architecture integrity, and code standards before marking a feature done
agent: flowbit-reviewer
model: minimax-coding-plan/MiniMax-M3
---

The frontend is complete (marked "Frontend complete — ready for review"). Read the active feature spec at `.opencode/contexts/specs/$ARGUMENTS` and the following context files:

1. `.opencode/contexts/architecture.md`
2. `.opencode/contexts/code-standards.md`
3. `.opencode/contexts/ui-context.md`
4. `.opencode/contexts/kanban-6-practices-for-personal-use.md`

Run the full review using your output format:

1. Run `npm run build` and `npm run lint` — report failures immediately as blockers.
2. Check every acceptance criterion in the feature spec.
3. Check every architecture invariant.
4. Flag any code standard violations with file and line reference.
5. Assess Flowbit philosophy alignment.

End your output with either APPROVED or CHANGES REQUIRED. Never leave the verdict ambiguous.