---
name: merge-resolver
description: Analyze and safely resolve Git merge conflicts using change intent, history, and tests.
---

# Merge conflict resolution

1. Inspect `git status`, conflicted paths, merge/rebase state, and the base/target commits.
2. Read each conflicting hunk with surrounding code. Use commit history and blame only as supporting context.
3. Understand both sides' intent; do not automatically choose ours or theirs.
4. Identify semantic conflicts that may remain even after conflict markers are removed.
5. Propose a resolution per file. If intent is ambiguous or destructive, ask before choosing.
6. Apply the smallest coherent resolution only when authorized.
7. Search for conflict markers, run focused tests and relevant checks, and summarize decisions and unresolved risks.
