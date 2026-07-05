# Missing Information Review

Use this file whenever the request may be ambiguous, incomplete, underspecified, risky, or open to multiple valid interpretations.

## Goal

Identify exactly what is known, what is missing, which missing items are blocking, and how to ask the user for the minimum set of answers needed to proceed safely.

## Always check for missing

- objective or desired outcome
- scope boundaries
- affected users or roles
- systems or surfaces impacted
- input and output expectations
- business rules
- data model or schema expectations
- API contract details
- legal or licensing constraints
- privacy or security requirements
- deployment environment
- performance or reliability expectations
- approval rules for new dependencies
- acceptance criteria
- release or rollback constraints
- source-code sharing or confidentiality boundaries

## Classification

### Blocking
A missing item is Blocking if the answer could materially change:
- architecture
- legal posture
- dependency choices
- user-visible behavior
- API or schema design
- data handling
- whether the work is safe to implement at all

If any Blocking item exists:
- ask the user before planning further
- do not finalize the PRD
- do not start implementation
- do not guess the answer

### Important
A missing item is Important if planning can proceed, but implementation should not happen until the answer is known or explicitly assumed.

### Optional
A missing item is Optional if it adds context but is not required for safe planning or implementation.

## Rules for asking questions

- Ask only 1 to 5 questions in the first pass.
- Prefer concise, numbered questions.
- Use options where possible.
- Include a recommended default only when one is clearly safest or most compliant.
- Make replies easy, such as `1b, 2a`.
- Do not ask questions that can be answered by reading the codebase, docs, tests, or configuration.
- Do not ask cosmetic questions unless they block correctness or approval.

## Missing Information Review format

```md
Missing Information Review

Known:
- [fact]
- [fact]

Missing — Blocking:
1. [missing item]
   - Why it matters:
   - Suggested answers/options:

Missing — Important:
1. [missing item]
   - Why it matters:
   - Suggested answers/options:

Missing — Optional:
1. [missing item]
   - Why it matters:
   - Suggested answers/options:
```

## Clarifying Questions format

```md
Clarifying Questions

1. [Question]
   a. [Option A]
   b. [Option B]
   c. [Option C]
   - Recommended: [option if applicable]
   - Why it matters: [brief explanation]

2. [Question]
   a. [Option A]
   b. [Option B]
   - Why it matters: [brief explanation]

Fast reply format:
- Reply like: `1b, 2a`
- Or reply: `use recommended defaults`
```
