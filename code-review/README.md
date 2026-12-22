# code-review

Review a diff for actionable correctness and maintainability findings.

## Use it

- "Review this pull request for bugs before merge."
- "Check this patch for correctness and missed edge cases."

## Inputs and access

A diff and surrounding code help; no external service is required. In chat, paste the patch and relevant callers or tests.

## What to provide

Diff, requirements, surrounding code, tests, and project conventions.

## What you get

Severity-ranked findings with location, trigger, consequence, and practical correction.

## How to judge the result

Findings distinguish supported defects from preferences and hypotheses.

Read [SKILL.md](SKILL.md) for the complete workflow and decision checks.

## Install

Use the [repository installation guide](../README.md#install-a-skill). Keep this whole folder together; [SKILL.md](SKILL.md) is its entrypoint.

See [examples.md](examples.md) for prompt checks.
