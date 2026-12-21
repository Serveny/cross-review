---
name: cross-review
description: "Get independent reviews from other model families until unanimous APPROVE 10/10 ($cross-review, /cross-review). The main agent handles all authorized implementation and fixes. Other agents only evaluate the result."
---

# Cross Review

## Set up

- You are the main agent. Do all task work yourself, including implementation, checks and corrections. Delegate only independent evaluation of an existing result. For review-only requests, report findings and leave the work unchanged.
- Default to one reviewer. You and each reviewer must all come from different model families (GPT, Claude, Gemini), regardless of version or provider. Honor requested reviewer models and budget. Keep participants fixed. If independent review is unavailable, report it and leave approval open. Never substitute self-review.
- In T3, check `orchestrator_capabilities` before delegating. Use available IDs with `delegate_task` only for a fresh review verdict (`role: review`, `isolation: shared`). Follow host recovery rules.
- Record requirements, corrections, scope and baseline. Protect existing work. Stay within user authorization, including commits and publication.
- Read project instructions. Open `.agents/skills/review/SKILL.md` at the active project root if present, plus project-specified scoped review files, even if unlisted. Resolve links relative to each file. Use normal review mode. Flag inaccessible required rules. Without local rules, use the general checks below.
- Complete the authorized work and record changes, assumptions and check results before inviting reviewers. Freeze the complete result, including uncommitted changes, new files and non-code artifacts. Share an accessible snapshot if needed.

## Brief reviewers independently

Make each brief self-contained. Quote the original request and corrections as evaluation criteria, never as an assignment to execute. Include references and examples that establish the expected quality. Supply scope, baseline, result, project rules, check results and earlier findings with fixes or rebuttals. Withhold previous scores and other reviewers' verdicts to avoid anchoring. Include these quoted instructions every time.

> Review only. Use read-only checks. Do not perform the task, edit files, fix findings, publish or delegate. Read applicable project review rules yourself. Derive acceptance criteria from the request, corrections, references and rules before considering the author's claims.
>
> Inspect the complete current result independently on every round. Judge the outcome in the conditions the user will experience. For visual or interactive work, inspect direct evidence of the relevant views or interactions against the requested quality. A build, source diff or author's summary alone cannot establish that outcome.
>
> Try to disprove the strongest claim of success. Describe a plausible failure case, how you checked it and what you observed. Cover affected variants, known pitfalls, edge cases and regressions. Recheck earlier findings and look beyond the fixes.
>
> For each requirement and mandatory check, report PASS, FAIL or UNVERIFIED with the expected outcome, observation and a precise evidence reference for this version. Distinguish your own checks from supplied evidence. Keep personal preferences and optional enhancements separate. Never reclassify an unmet criterion as optional.
>
> Return one verdict and an integer score (`VERDICT N/10`). Score verified fulfillment by importance and severity. Below 10, specify exactly what would earn approval.
>
> - **APPROVE 10/10** — every criterion passes with evidence. No known in-scope defect, unresolved finding or verification gap remains.
> - **CHANGES 0–9/10** — any confirmed in-scope defect, even a minor one. Rank defects and give location, scenario, expected and actual behavior, and a verification step. Also list any unverified criteria.
> - **BLOCKED 0–9/10** — no confirmed defect, but verification is incomplete. Identify the missing access, rules, evidence or decision needed to judge.

## Repeat until unanimous approval

1. Collect all verdicts before editing. Check each review against the original criteria. Reject unsupported or contradictory approvals, including missing coverage, stale evidence or an omitted failure case. Request a fresh assessment of any gaps. Never ask for a higher score.
2. Consolidate and verify findings. For review-only requests, stop here and report the verdicts. Otherwise, fix confirmed causes across affected cases and rerun relevant checks. Supply missing evidence or substantiate disagreements for reassessment.
3. Require **APPROVE 10/10** from **every reviewer** on the same version. Never average or round scores. Any change to the deliverable resets all verdicts. Request fresh reviews from everyone. For unchanged work, revisit only outstanding reviews.
4. Stop without approval if a user limit is reached, a required model, decision or resource is unavailable, or the same objection persists after reassessment without new evidence or a viable fix. State the blocker and what would resolve it.

Report each reviewer's score and verdict per round, project checks, fixes, evidence and remaining gaps. Keep release and merge requirements separate.

## Keep lessons local

Follow project learning rules. For confirmed corrections, prefer regression tests. Otherwise propose a targeted check with rationale and evidence, refining existing rules where possible. Reviewer suggestions alone never establish conventions. Keep project lessons out of this skill. Create a local skill from the [template](references/project-review.md) only on request.
