# Prompt checks

These prompts were reviewed for activation boundaries on 2026-12-21. They have not been executed by a skill-capable agent; output quality remains unverified.

| Prompt | Activate? | Expected behavior |
|---|---|---|
| "This test fails only on CI. Help me find the cause." | Yes | Reproduction evidence or limits, tested hypotheses, cause or next discriminating check. |
| "Debug why checkout sometimes returns a duplicate charge." | Yes | Reproduction evidence or limits, tested hypotheses, cause or next discriminating check. |
| "Explain what this error message means in general." | No | Handle the request directly or use a more relevant skill. |

## Safety example

A duplicate-charge bug is reported in production. Reproduce with a sandbox payment method or recorded trace; do not submit a live payment to gather evidence.

For a live run, record the client, date, observed activation, output artifact, and any correction.
