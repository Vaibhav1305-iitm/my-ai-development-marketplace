---
name: architect
description: Plan a codebase change, architecture, migration, or feature before implementation. Use when requirements are broad, cross-cutting, or technically uncertain.
---

# Architect workflow

1. Read the repository instructions, project structure, package manifests, and relevant existing code before proposing a design.
2. Restate the goal, constraints, non-goals, and acceptance criteria. Identify missing decisions; ask only for blockers.
3. Trace the current architecture and identify affected modules, APIs, data models, migrations, tests, and deployment concerns.
4. Compare viable approaches. Prefer the smallest design consistent with existing conventions; explain trade-offs.
5. Produce an implementation plan in ordered, independently verifiable steps, including risks and rollback/migration notes.
6. Do not edit files unless the user asks you to implement. When implementation is requested, follow the plan and update it when evidence changes.
7. Verify claims against the repository. Mark assumptions explicitly.
