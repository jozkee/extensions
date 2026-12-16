---
name: triage-pr
description: Assess one open pull request for ASAP review using evidence of a fixed stable regression, blocked first-party adoption, or significant customer impact, plus a separate quick-win signal; emit structured results for parallel aggregation.
---

# Triage One Pull Request

Before triaging, read [`../triage-common/common.md`](../triage-common/common.md) and apply all of its rules: the rubric, statuses, workaround, category, `model`, and output rules. This file adds only the PR-specific parts.

Require one PR URL or repository and PR number; ask if missing or ambiguous. Handle exactly one PR per run. An external orchestrator may run this skill in parallel and aggregate results; do not launch other runs.

## Evidence

Read the PR description, diff, tests, reviews, checks, and linked issues (prefer `gh pr view`, `gh pr diff`, and `gh issue view`). Do not post comments or reviews, change labels, push, approve, or merge.

Claims come from the PR description and issue reports; verified facts come from the diff, tests, and release or source history. A PR's claim that it fixes an issue does not establish that the issue meets a criterion or that the fix is complete.

## Quick win

Assess `quick_win` separately as `yes`, `no`, or `unknown`; it never changes `status`. `yes` requires all of: a focused change; likely low review effort (clear intent, no material unresolved design, API, or behavioral decision); tests or a clear reason none are needed; and concrete practical value. Size alone is insufficient: a small diff can change public behavior, serialization, or telemetry contracts, and a large one can be mechanical. A demonstrably nonblocking open question need not disqualify `yes`, but a material unresolved design decision affecting review effort (e.g., where the fix belongs or whether a behavior/contract change is accepted) cannot support `yes`. Use `no` when evidence shows significant review effort or negligible value; use `unknown` when an open question's effect, or review effort, is unclear. Record blockers (draft, conflicts, failing checks, requested changes) in `review_state`.

## Output

Follow the shared output rules and base example. URL key: `pr_url` (e.g., `"pr_url": "https://github.com/dotnet/extensions/pull/123"`). Extra fields:

- `linked_issues`: `["https://github.com/dotnet/extensions/issues/122"]`
- `quick_win`: `{ "result": "unknown", "reason": "Review effort and value are unassessed.", "evidence": [] }`
- `review_state`: `"Open, not draft; checks and reviews not yet assessed."`

Exact top-level key order: `pr_url`, `model`, `linked_issues`, `category`, `status`, `workaround`, `quick_win`, `review_state`, `missing_info`, `next_step`, `criteria`.
