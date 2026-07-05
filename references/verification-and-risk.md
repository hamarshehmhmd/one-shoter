# Verification and Risk Rules

Use this file before claiming completion.

## Verification standard

Run the strongest available checks for the task:
- unit tests
- integration tests where relevant
- lint
- typecheck
- build
- security or static analysis if available
- policy review against the PRD and license constraints

Do not treat “works locally” as sufficient verification.

## Risk reporting rules

Always report:
- what changed
- what was verified
- what remains
- known risks
- unresolved questions
- rollback notes
- whether the next slice is approved to proceed

## Verification Report format

```md
Verification Report:
- Tests run:
- Result:
- Lint/typecheck:
- Build status:
- Dependencies reviewed:
- Compliance concerns:
- Remaining risks:
```

## Residual risk rule

If critical uncertainty remains, do not present the work as complete. Mark it as blocked, partial, or pending review.

Use `templates/risk-checklist.md`.
