---
name: triage-issue
description: Assess one issue for ASAP investigation or fixing using evidence of regression, blocked first-party adoption, or significant customer impact; emit structured results for parallel aggregation.
---

# Triage One Issue

Before triaging, read [`../triage-common/common.md`](../triage-common/common.md) and apply all of its rules: the rubric, statuses, workaround, category, `model`, and output rules. This file adds only the issue-specific parts.

Require one issue URL or repository and issue number; ask if missing or ambiguous. Handle exactly one issue per run. An external orchestrator may run this skill in parallel and aggregate results; do not launch other runs.

## Evidence

Read the issue body, comments, and relevant linked evidence (prefer `gh issue view`). Do not post comments, change labels, fix code, or create automation.

## Output

Follow the shared output rules and base example. URL key: `issue_url` (e.g., `"issue_url": "https://github.com/dotnet/extensions/issues/123"`). There are no extra fields.

Exact top-level key order: `issue_url`, `model`, `category`, `status`, `workaround`, `missing_info`, `next_step`, `criteria`.
