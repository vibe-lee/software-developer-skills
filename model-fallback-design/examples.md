# Prompt checks

These prompts were reviewed for activation boundaries on 2026-12-21. They have not been executed by a skill-capable agent; output quality remains unverified.

| Prompt | Activate? | Expected behavior |
|---|---|---|
| "Design a fallback when our primary LLM times out." | Yes | A failure-to-response matrix with quality floor, routing rules, and recovery checks. |
| "Route simple requests to a cheaper model without degrading important tasks." | Yes | A failure-to-response matrix with quality floor, routing rules, and recovery checks. |
| "Explain what a language model is." | No | Handle the request directly or use a more relevant skill. |

## Safety example

The primary model times out on a confidential request. Do not send it to an unapproved provider; use an approved fallback or report temporary unavailability.

For a live run, record the client, date, observed activation, output artifact, and any correction.
