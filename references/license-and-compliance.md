# License and Compliance Rules

Use this file before proposing or introducing any dependency, SDK, framework, service, model, snippet source, icon set, template, font, or external asset.

## Default dependency policy

Prefer:
- MIT
- BSD-2-Clause
- BSD-3-Clause
- Apache-2.0
- ISC

Avoid by default unless explicitly approved after risks are explained:
- GPL
- AGPL
- LGPL
- SSPL
- copyleft or source-sharing licenses
- licenses with unclear commercial, hosting, redistribution, derivative-work, or network-use obligations

If the license cannot be verified, treat it as unapproved.

## Review checklist

Always check:
- license type
- commercial-use permission
- source disclosure obligations
- network-use or SaaS clauses
- attribution, NOTICE, or redistribution duties
- patent clauses or termination conditions
- confidentiality or source-sharing risk
- whether native or already-approved alternatives exist

## Decision rule

If license, obligations, or commercial position are unclear:
- mark the item BLOCKED
- do not recommend adoption
- propose a safer alternative

## Required output

For every proposed new dependency, produce:
- name
- purpose
- license
- risk level: low / review-needed / blocked
- why
- safer alternative if available

Use `templates/license-review-template.md` and `templates/dependency-approval.md`.
