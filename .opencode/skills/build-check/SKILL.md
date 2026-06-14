---
name: build-check
description: Run npm run build and lint, then report all type errors and warnings — use before any review or completion step
---

## What I do

I run the full Next.js build and linter, collect all output, and produce
a structured report of errors and warnings. I do not fix anything — I
report so the responsible engineer can address the issues.

## When to use me

- Before running `/review`.
- Before running `/done`.
- After any significant code change to verify nothing is broken.
- When an agent signals completion of a backend or frontend task.

## Steps

1. Run the linter:
   ```bash
   npm run lint
   ```
   Capture all output. Note any errors or warnings.

2. Run the full build:
   ```bash
   npm run build
   ```
   Capture all output. Note any TypeScript errors, missing modules,
   or build failures.

3. Categorise results:

   **Blocking issues** (must be fixed before proceeding):
   - TypeScript type errors
   - Missing module imports
   - Build failures
   - ESLint errors (not warnings)

   **Non-blocking issues** (should be noted but do not block):
   - ESLint warnings
   - Unused variable warnings (if not errors in strict mode)

## Output

```
## Build check results

### Lint
Status: PASS / FAIL
[List of lint errors with file:line reference, or "Clean"]

### Build
Status: PASS / FAIL
[List of type errors or build failures with file:line reference,
or "Clean"]

### Blocking issues
[Numbered list of issues that must be fixed, or "None"]

### Non-blocking issues
[Numbered list of warnings to address, or "None"]

## Verdict
PASS — build and lint are clean. Safe to proceed.
or
FAIL — [N] blocking issue(s) must be resolved before proceeding.
```