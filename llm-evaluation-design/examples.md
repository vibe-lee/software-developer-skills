# Prompt checks

These prompts were reviewed for activation boundaries on 2026-12-21. They have not been executed by a skill-capable agent; output quality remains unverified.

| Prompt | Activate? | Expected behavior |
|---|---|---|
| "Design an eval suite for our support assistant before changing its prompt." | Yes | A representative test set, scoring rubric, slice thresholds, and comparison plan. |
| "Define how to score factuality and refusal behavior for these customer questions." | Yes | A representative test set, scoring rubric, slice thresholds, and comparison plan. |
| "Write the final customer support response to this ticket." | No | Handle the request directly or use a more relevant skill. |

## Safety example

Support transcripts contain customer addresses. Redact or use controlled fixtures before adding them to an eval dataset.

For a live run, record the client, date, observed activation, output artifact, and any correction.
