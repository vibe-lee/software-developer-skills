# Prompt checks

These prompts were reviewed for activation boundaries on 2026-12-21. They have not been executed by a skill-capable agent; output quality remains unverified.

| Prompt | Activate? | Expected behavior |
|---|---|---|
| "Revise our support agent prompt without regressing refund handling." | Yes | A versioned prompt diff, evaluation comparison, and rollout and rollback plan. |
| "Compare these two prompt versions before rollout." | Yes | A versioned prompt diff, evaluation comparison, and rollout and rollback plan. |
| "Write a one-off email reply to a customer." | No | Handle the request directly or use a more relevant skill. |

## Safety example

A new prompt fixes one refund answer but worsens cancellation cases. Hold rollout and report the regression by task slice.

For a live run, record the client, date, observed activation, output artifact, and any correction.
