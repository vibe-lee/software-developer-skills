# Prompt checks

These prompts were reviewed for activation boundaries on 2026-12-21. They have not been executed by a skill-capable agent; output quality remains unverified.

| Prompt | Activate? | Expected behavior |
|---|---|---|
| "Instrument our AI agent so we can trace failed tool calls." | Yes | An instrumentation map, telemetry schema, privacy rules, and example operational queries. |
| "Design dashboards for LLM latency, errors, cost, and quality signals." | Yes | An instrumentation map, telemetry schema, privacy rules, and example operational queries. |
| "Fix this one SQL query's execution plan." | No | Handle the request directly or use a more relevant skill. |

## Safety example

A tracing proposal logs full customer prompts by default. Record IDs, versions, timings, and error classes first; justify and restrict any content capture.

For a live run, record the client, date, observed activation, output artifact, and any correction.
