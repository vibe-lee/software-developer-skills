---
name: code-review
description: Review a code diff or pull request for actionable correctness and maintainability issues. Use when asked to review code before merge or to find defects in a proposed change.
---

# Code review

Prioritize findings that could change the decision to merge. Report specific evidence and realistic failure conditions.

## Inputs

Use the diff, surrounding implementation, requirements, tests, and project conventions. Ask for missing context only when it changes a finding; review the available material first.

## Workflow

1. Understand the intended behavior and the full changed surface. Read relevant callers and tests, not just added lines.
2. Trace normal and failure paths for changed logic. Check data assumptions, boundary conditions, error handling, concurrency, and compatibility where they apply.
3. Verify each suspected defect against code or a focused experiment. Distinguish a concrete bug from a style preference or an unverified concern.
4. Rank findings by impact and likelihood. For each, name the file and location, triggering condition, consequence, and smallest practical correction.
5. Briefly state coverage limits and checks run. If no actionable defect is found, say so without implying the code is proven correct.

## Decision checks

- Report merge-blocking defects separately from optional improvements; avoid presenting taste as a defect.
- If a finding depends on an unverified caller or runtime condition, state the condition and the quickest confirming check.
- Use the smallest relevant location and explain the user-visible or operational consequence, not only the code smell.

## Output and connections

Return findings first, ordered by severity, then verification and open questions. No external service is required; repository and test access improve confidence. In plain chat, review the supplied diff and state what surrounding code was unavailable. Do not change or approve a pull request unless asked and authorized.
