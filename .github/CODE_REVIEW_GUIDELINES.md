# Code Review Guidelines

## What to Review

1. **Functionality** — does it do what it claims? Are edge cases handled?
2. **Security** — no hardcoded secrets, no SQL injection, input validation present
3. **Tests** — are tests included and meaningful? Do they cover failure paths?
4. **Readability** — would a new team member understand this in 6 months?
5. **Performance** — no unnecessary queries, no O(n²) where O(n) is possible

## Comment Prefixes

Use these prefixes so authors know what must be fixed before merging:

| Prefix | Meaning | Blocks merge? |
|--------|---------|--------------|
| `MUST:` | Blocking issue — must be fixed before merge | Yes |
| `SHOULD:` | Strong suggestion — should be addressed | No |
| `CONSIDER:` | Optional idea | No |
| `QUESTION:` | Asking for clarification | Only if unanswered |
| `NITPICK:` | Minor style preference | No |

## Examples

**Good review comments:**
- `MUST: Add null check on line 45 — user can be undefined if JWT is expired`
- `SHOULD: Extract lines 78–95 into a helper function for reusability`
- `CONSIDER: A Map lookup here would be O(1) vs O(n) for the current array search`
- `QUESTION: Why setTimeout instead of async/await? Is the delay intentional?`
- `NITPICK: Missing space after comma (line 12)`

**Poor review comments:**
- "This is wrong" (no explanation)
- "Fix this" (no guidance)
- "Bad code" (not constructive)

## Response Time

| PR type | Response target |
|---------|----------------|
| Hotfix | 1 hour |
| Normal | 24 hours |
| Large (>500 lines) | 48 hours |

## For PR Authors

- Keep PRs small and focused (< 400 lines changed where possible)
- Test before requesting review
- Respond to all comments — "done" or "disagree because..."
- Don't take feedback personally — reviewers improve the product, not critique you

## Merge Criteria

A PR may merge when:
- All CI checks pass (lint, test, security, build)
- Required approvals received (2 by default)
- Code owners have approved their sections
- All MUST: comments are resolved
