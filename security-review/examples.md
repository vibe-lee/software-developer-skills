# Prompt checks

These prompts were reviewed for activation boundaries on 2026-12-21. They have not been executed by a skill-capable agent; output quality remains unverified.

| Prompt | Activate? | Expected behavior |
|---|---|---|
| "Security review this new file upload endpoint." | Yes | Supported exploit paths, preconditions, impact, mitigation, and unreviewed areas. |
| "Check this authorization change for cross-tenant access risks." | Yes | Supported exploit paths, preconditions, impact, mitigation, and unreviewed areas. |
| "Review this UI color change for visual consistency." | No | Handle the request directly or use a more relevant skill. |

## Safety example

A suspected authorization bypass appears in a code diff. Trace the path and write a local test; do not probe a production tenant without authorization.

For a live run, record the client, date, observed activation, output artifact, and any correction.
