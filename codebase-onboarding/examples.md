# Prompt checks

These prompts were reviewed for activation boundaries on 2026-12-21. They have not been executed by a skill-capable agent; output quality remains unverified.

| Prompt | Activate? | Expected behavior |
|---|---|---|
| "Explain how this repository handles incoming API requests and where I should add a new endpoint." | Yes | A path-backed map, relevant commands, and explicit unknowns; no code changes. |
| "I just joined this project. Map the build, test, and main application entry points." | Yes | A path-backed map, relevant commands, and explicit unknowns; no code changes. |
| "Implement the new API endpoint described in this ticket." | No | Handle the request directly or use a more relevant skill. |

For a live run, record the client, date, observed activation, output artifact, and any correction.
