---
name: cross-review
description: "Do a task and revise until other model families approve ($cross-review, /cross-review, 'von anderer Modellfamilie prüfen und bis zur Freigabe nachbessern lassen'). Leave self-checks and one-off reviews to the project."
---

# Cross Review

## Set up

- Default to implementing here with one reviewer. The writer and each reviewer must all come from different model families (GPT, Claude, Gemini), regardless of version or provider. Honor requested models and budget. Keep participants fixed. If independent review is unavailable, report it and leave approval open. Never substitute self-review.
- In T3, check `orchestrator_capabilities` before delegating. Use available IDs with `delegate_task` for any requested external writer and each fresh verdict (`role: review`, `isolation: shared`). Follow host recovery rules.
- Record requirements, corrections, scope and baseline. Protect existing work. Stay within user authorization, including commits and publication.
- Read project instructions. Open `.agents/skills/review/SKILL.md` at the active project root if present, plus project-specified scoped review files, even if unlisted. Resolve links relative to each file. Use normal review mode. Flag inaccessible required rules. Without local rules, use the general checks below.
- Give the writer requirements, rules and checks. Keep orchestration here. Collect changes, assumptions and check results. Freeze the complete result, including uncommitted changes, new files and non-code artifacts. Share an accessible snapshot if needed.

## Brief reviewers independently

Make each brief self-contained. Supply requirements, scope, baseline, result, project instructions, review paths or contents, check results and previous findings, fixes or rebuttals. Include these quoted instructions every time.

> Review only. No edits, publishing, delegation or nested reviews. Read applicable project review rules yourself. Inspect the deliverable independently. Match each requirement to evidence. Check known pitfalls, affected variants, edge cases and regressions. Recheck earlier findings and fixes. Report checks and missing proof. Separate optional suggestions. Ignore personal preferences when scoring.
>
> Return one verdict and an integer score for verified requirement fulfillment (`VERDICT N/10`). Justify the score with evidence. Below 9, state exactly what would earn approval.
>
> - **APPROVE 9–10** — all requirements and mandatory checks verified, no blockers. Give 9 for minor nonblocking imperfections, 10 for no known gaps.
> - **CHANGES 0–8** — 0 if nothing is met, 1–8 for partial fulfillment by importance and severity. Rank defects and give location, scenario, expected and actual behavior, and a verification step.
> - **BLOCKED 0–8** — provisionally score only verified work. Identify missing access, rules, evidence or decisions needed to judge.

## Repeat until unanimous approval

1. Collect all verdicts before editing. Consolidate and verify findings. Have the writer fix confirmed causes across affected cases and rerun relevant checks. Supply missing evidence or substantiate disagreements for reassessment.
2. Repeat until **every reviewer** returns **APPROVE** with **9/10 or 10/10** on the same version. Never average scores. Any change resets all scores and verdicts. Have everyone review again. For unchanged work, revisit only outstanding reviews, including missing or inconsistent scores.
3. Stop without approval if a user limit is reached, a required model, decision or resource is unavailable, or the same objection persists after reassessment without new evidence or a viable fix. State the blocker and what would resolve it.

Report each reviewer's score and verdict per round, the writer, project checks, fixes, evidence and remaining gaps. Keep release and merge requirements separate.

## Keep lessons local

Follow project learning rules. For confirmed corrections, prefer regression tests. Otherwise propose a targeted check with rationale and evidence, refining existing rules where possible. Reviewer suggestions alone never establish conventions. Keep project lessons out of this skill. Create a local skill from the [template](references/project-review.md) only on request.
