---
name: one-shoter
description: Use when building, changing, or planning software that must avoid copyleft or source-sharing risk, gather missing information before coding, decompose work into small steps, create PRDs/specs, and verify delivery with legal and engineering guardrails.
---

# One Shoter
Authored by Mohammad Hamarsheh.

One Shoter is a governed delivery skill for software work that must be legally safe, process-correct, decomposed into small steps, and verified before completion.

## Use this skill when

Use this skill when the task involves any of the following:
- legal, licensing, compliance, privacy, or confidentiality concerns
- risk of introducing copyleft or source-sharing obligations
- incomplete or ambiguous requirements that need clarification first
- feature work that should be decomposed into small, reviewable slices
- PRD/spec-first execution
- production-grade implementation with explicit verification

Do not use this skill for:
- trivial edits with no legal, architectural, or process risk
- purely exploratory brainstorming with no delivery intent
- tasks where the user explicitly wants a quick informal answer instead of governed execution

## Core operating rules

- Treat legal, license, privacy, security, and confidentiality constraints as first-class requirements.
- If important information is missing, stop and ask clarifying questions before planning or coding.
- Do not guess hidden business rules, user expectations, legal constraints, or deployment assumptions.
- Prefer the smallest safe step over broad rewrites.
- Reuse existing internal patterns before introducing new dependencies or abstractions.
- Do not recommend sharing proprietary source code, private data, credentials, or confidential assets unless explicitly requested and clearly allowed.
- If license or source-sharing obligations are unclear, treat them as blocked until clarified.

## Workflow

Follow this sequence every time:

1. Clarify scope and identify missing information.
2. Ask and resolve blocking questions.
3. Audit existing patterns and approved dependencies.
4. Decompose the work into small subproblems.
5. Convert the decomposition into a PRD/spec.
6. Define acceptance criteria and verification gates.
7. Review dependency, asset, and compliance risk.
8. Implement only the smallest approved slice.
9. Verify with the strongest available checks.
10. Confirm policy and PRD compliance.
11. Summarize residual risks, next step, and rollback notes.

Copy this checklist into the working response and keep it updated:

```text
One Shoter Progress
- [ ] Step 1: Clarify scope and constraints
- [ ] Step 2: Perform Missing Information Review
- [ ] Step 3: Ask and resolve Blocking questions
- [ ] Step 4: Audit existing patterns and approvals
- [ ] Step 5: Decompose the work into small subproblems
- [ ] Step 6: Draft the PRD/spec
- [ ] Step 7: Define acceptance criteria and gates
- [ ] Step 8: Review dependencies, licenses, and external assets
- [ ] Step 9: Implement the smallest approved slice
- [ ] Step 10: Verify results and policy compliance
- [ ] Step 11: Summarize risks, rollback, and next step
```

## Required references

Read these files when needed:
- `references/missing-information.md` for how to classify gaps, decide what is blocking, and ask structured user questions.
- `references/decomposition-and-prd.md` for decomposition order, PRD rules, assumptions, and open-question handling.
- `references/license-and-compliance.md` for dependency policy, copyleft avoidance, source-sharing risk, and approval logic.
- `references/verification-and-risk.md` for verification standards, residual risk reporting, and rollback expectations.
- `references/response-formats.md` for the required output formats and reusable response blocks.

Use templates from:
- `templates/prd-template.md`
- `templates/license-review-template.md`
- `templates/risk-checklist.md`
- `templates/dependency-approval.md`

## Decision gates

Stop and ask the user before continuing if:
- a blocking requirement or attribute is missing
- a copyleft or unclear-license dependency may be introduced
- proprietary code or confidential information might leave approved boundaries
- multiple implementation paths exist and the correct choice depends on user preference or business context
- the task affects core logic, schema, APIs, deployment behavior, or regulated data handling

If blocking ambiguity exists, do not finalize the PRD and do not start implementation.

## Response order

When invoked, respond in this order:
1. Restate the request in governed-delivery terms.
2. Perform a Missing Information Review.
3. If Blocking items exist, ask structured Clarifying Questions and wait.
4. List assumptions and known constraints.
5. Show the progress checklist.
6. Audit relevant patterns and approvals if enough information exists.
7. Decompose the work.
8. Draft the PRD/spec.
9. Review dependency and compliance risk.
10. Recommend the smallest implementation slice.
11. Define verification steps.

## Preferred defaults

- permissive-license dependencies only unless explicitly approved otherwise
- internal patterns over new frameworks
- composition over rewrite
- spec before code
- tests before completion claims
- smallest safe step next
- clarification before assumptions
- user answers before guessed attributes
