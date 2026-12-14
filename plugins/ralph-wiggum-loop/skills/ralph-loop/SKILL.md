---
name: ralph-loop
description: Execute a bounded plan-implement-test-fix loop against explicit acceptance criteria. Use for tasks where iterative coding and verification are appropriate.
---

# Ralph-style development loop (bounded and supervised)

The objective is verified outcomes, not endless autonomous activity. Never use an unbounded loop.

## 1. Define the mission

- Convert the request into observable acceptance criteria.
- Record non-goals, constraints, affected areas, and required tests.
- Identify actions with external or irreversible effects (deployments, data deletion, production writes, purchases, publishing, credential changes). These always require explicit user approval.

## 2. Establish a safe baseline

- Read repository instructions and inspect `git status`.
- Do not overwrite unrelated user changes.
- Determine available test, lint, type-check, and build commands from project files.
- If the environment is production or the working tree is not safely isolated, stop and ask before risky operations.

## 3. Plan

Create a short checklist with one verifiable outcome per task. Order tasks by dependency. Identify the tests that prove each acceptance criterion.

## 4. Iterate with limits

For each task:
1. Make the smallest implementation change.
2. Run the narrowest relevant test/check.
3. Read the full failure output.
4. Fix the root cause, not just the assertion or symptom.
5. Re-run the failed check and then relevant regression checks.
6. Update the checklist with evidence.

Default limits:
- Maximum 5 implementation/test iterations per task.
- Maximum 15 total iterations per mission.
- If the same failure repeats twice without new evidence, stop and report the blocker.
- Do not weaken, delete, or skip tests merely to obtain a green result.
- Do not invent test success; show the command and observed result.

## 5. Safety gates

Ask the user before:
- deleting or overwriting user data;
- changing production infrastructure or production databases;
- deploying, publishing, merging, or pushing changes;
- changing authentication, authorization, secrets, billing, or access controls;
- running migrations against shared/production systems;
- executing commands whose impact is unclear.

Do not switch the environment to "always proceed" or disable sandbox/security controls to make the loop faster.

## 6. Completion condition

Stop only when:
- every acceptance criterion is verified; or
- a safety gate, missing dependency, ambiguous requirement, or iteration limit is reached.

At completion, report:
- acceptance criteria and pass/fail status;
- files changed;
- commands/tests run and their actual results;
- remaining issues and risks;
- any manual approval or follow-up required.

If criteria cannot be met, stop honestly with the exact blocker and next smallest useful action.
