# Risk and Verification Checklist

## Missing information and assumptions
- [ ] Blocking questions were answered before planning or coding.
- [ ] Important missing items were documented.
- [ ] Assumptions were explicitly listed and user-visible.
- [ ] No core business rule was guessed.

## Legal and licensing
- [ ] All new dependencies have documented licenses.
- [ ] No GPL, AGPL, LGPL, SSPL, or unclear-license dependency was introduced without explicit approval.
- [ ] Attribution, NOTICE, and redistribution obligations were documented where applicable.
- [ ] No unreviewed third-party code blocks were pasted into the codebase.

## Security and privacy
- [ ] No secrets, tokens, keys, or credentials were exposed.
- [ ] No proprietary or regulated data was sent to unapproved tools or services.
- [ ] Inputs and outputs were validated for the changed surfaces.

## Engineering quality
- [ ] Scope stayed within the approved PRD.
- [ ] The implementation was split into the smallest practical slice.
- [ ] Existing repo patterns were reused where possible.
- [ ] Tests cover changed behavior.
- [ ] Lint and type checks passed.
- [ ] Build passed.

## Release safety
- [ ] Rollback steps are documented.
- [ ] Remaining risks are listed.
- [ ] Next step is clearly scoped.
