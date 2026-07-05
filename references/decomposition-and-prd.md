# Decomposition and PRD Rules

Use this file after Blocking questions are resolved or when only clearly labeled assumptions remain.

## Decomposition order

Break the work into the smallest practical units in this order:
1. business capability
2. user-facing behavior
3. system behavior
4. data changes
5. API or interface changes
6. validation and security rules
7. test scope
8. release and rollback scope

## Decomposition rules

- Each subtask should have one clear goal.
- Each subtask should be independently reviewable.
- Each subtask should be testable.
- If a task feels large, split it again.
- If a subtask depends on unresolved user input, mark it blocked rather than guessing.
- Prefer slices that can be implemented and verified independently.

## PRD rules

Write a compact PRD before implementation.

The PRD must include:
- title
- objective
- background
- scope
- constraints
- users and use cases
- functional requirements
- non-functional requirements
- open questions
- assumptions
- dependencies and approvals
- risks
- task decomposition
- acceptance criteria
- verification plan
- rollback plan

## PRD behavior rules

- If Blocking questions are unresolved, do not finalize the PRD.
- Put unresolved but non-blocking items in Open questions.
- Put temporary working assumptions in Assumptions.
- Make legal, confidentiality, and dependency constraints explicit when relevant.
- Keep the PRD practical and implementation-oriented, not decorative.

Use `templates/prd-template.md`.
