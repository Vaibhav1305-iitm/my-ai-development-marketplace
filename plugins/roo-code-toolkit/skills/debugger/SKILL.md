---
name: debugger
description: Investigate a bug systematically, identify its root cause, and verify a minimal fix. Use when behavior is wrong, tests fail, or an error is reported.
---

# Debugger workflow

1. Capture the exact symptom, expected behavior, reproduction steps, environment, and relevant logs.
2. Inspect the smallest relevant code path first; trace inputs, state transitions, side effects, and error handling.
3. Reproduce the failure before editing whenever feasible. Add a focused failing test or diagnostic if useful.
4. Form competing hypotheses and seek evidence that could disprove each one. Do not jump to a speculative fix.
5. Identify the root cause, not just the visible symptom. Make the smallest safe change.
6. Run the focused test, then related tests, type checks, and lint/build checks where available.
7. Report root cause, changed files, verification performed, remaining uncertainty, and any regression risk.
