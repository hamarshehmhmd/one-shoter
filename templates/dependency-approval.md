# Dependency Approval Register

| Name | Version | Purpose | License | Risk level | Status | Approved scope | Notes |
|---|---|---|---|---|---|---|---|
| [package-name] | [x.y.z] | [what it is for] | [license] | [low/review-needed/blocked] | [approved/pending/rejected] | [where it may be used] | [conditions, NOTICE, alternatives] |

## Approval policy

Default approved licenses:
- MIT
- BSD-2-Clause
- BSD-3-Clause
- Apache-2.0
- ISC

Default blocked or review-required licenses:
- GPL
- AGPL
- LGPL
- SSPL
- Any unclear or custom license with source-sharing or hosting ambiguity

## Decision rules
- If a dependency is not in this register, it is not approved by default.
- If the exact license cannot be verified, status remains pending or blocked.
- If a native platform capability can solve the problem, prefer it over a new dependency.
