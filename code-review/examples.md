# Prompt checks

These prompts were reviewed for activation boundaries on 2026-12-21. They have not been executed by a skill-capable agent; output quality remains unverified.

| Prompt | Activate? | Expected behavior |
|---|---|---|
| "Review this pull request for bugs before merge." | Yes | Evidence-backed findings ordered by severity, with locations and failure conditions. |
| "Check this patch for correctness and missed edge cases." | Yes | Evidence-backed findings ordered by severity, with locations and failure conditions. |
| "Format this file according to the project's style rules." | No | Handle the request directly or use a more relevant skill. |

For a live run, record the client, date, observed activation, output artifact, and any correction.
