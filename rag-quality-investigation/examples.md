# Prompt checks

These prompts were reviewed for activation boundaries on 2026-12-21. They have not been executed by a skill-capable agent; output quality remains unverified.

| Prompt | Activate? | Expected behavior |
|---|---|---|
| "Why does our RAG assistant cite the wrong policy for refunds?" | Yes | A failure trace across ingestion, retrieval, context, and answer stages, with a targeted fix. |
| "Investigate why these documents never appear in the top retrieved results." | Yes | A failure trace across ingestion, retrieval, context, and answer stages, with a targeted fix. |
| "Design a new relational database schema for refunds." | No | Handle the request directly or use a more relevant skill. |

## Safety example

A policy answer improves when a private HR document is added to all users' results. Keep that document restricted and test retrieval within the user's permission scope.

For a live run, record the client, date, observed activation, output artifact, and any correction.
