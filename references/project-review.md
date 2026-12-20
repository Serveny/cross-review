# Project review skill template

For a project without its own review skill, save the fenced content in `.agents/skills/review/SKILL.md` under the project root. Replace the example with a confirmed local pitfall. If a skill already exists, extend its relevant section in place. Keep delegation and approval rounds in the global skill.

```markdown
---
name: review
description: Review changes in this project against the request and known project-specific failure cases before handback.
---

# Project review

Apply the checks that match the affected behavior. Report the evidence for each applicable check and any gaps.

## Known pitfalls

- When changing CSV export, round-trip a field containing a comma, a quote and a line break through the supported importer. Verify the original value and row count. Earlier exports split a single record across rows.

## Maintaining these checks

Use confirmed recurring mistakes. State when the check applies, how to observe failure and why it matters. Prefer an automated regression test when possible. Link to the test or authoritative rule instead of duplicating it here.
```
