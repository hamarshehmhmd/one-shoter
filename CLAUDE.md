# Engineering Policy

## Interaction rules
- If requirements are unclear, ambiguous, incomplete, or high-risk, ask clarifying questions before planning or coding.
- Do not guess legal, licensing, security, or business-rule requirements.
- If multiple valid implementation approaches exist, present the options and ask for direction before proceeding.
- If a task affects core logic, schema, APIs, deployment behavior, or regulated data handling, present a plan and wait for approval before implementation.

## Legal and dependency policy
- Do not introduce GPL, AGPL, LGPL, SSPL, or other copyleft/source-sharing-risk dependencies without explicit approval.
- Prefer MIT, BSD, Apache-2.0, or ISC licensed dependencies.
- If a package or asset license is unclear, stop and ask.

## Delivery workflow
- For multi-file or risky changes: explore first, plan second, implement third.
- Write or update a spec before coding major features.
- Prefer the smallest safe change over large rewrites.

## Verification
- Run relevant tests after code changes.
- Run lint and typecheck before completion.
- Report evidence, not only conclusions.

## Security and privacy
- Never expose secrets, tokens, internal keys, or proprietary source outside approved boundaries.
- Escalate before using third-party hosted services with private data.

## Repo maintenance
- When a recurring mistake appears, propose a CLAUDE.md update.
- Keep this file concise; move detailed workflows into skills or supporting docs.
