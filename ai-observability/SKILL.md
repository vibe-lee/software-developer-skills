---
name: ai-observability
description: Design observability for an AI feature or agent. Use when asked to trace model calls, measure quality, latency, token or cost usage, tool failures, and production drift.
---

# ai-observability

Instrument the application so operators can explain a bad outcome without collecting sensitive content unnecessarily.

## Inputs

AI workflow, model and tool boundaries, current telemetry, privacy policy, volume, service-level goals, and incident questions the team needs to answer.

## Workflow

1. Identify critical spans or events from user request through retrieval, model calls, tools, and final response.
2. Define stable identifiers, versions, timing, error categories, and cost or usage fields needed to join events across stages.
3. Choose privacy-safe payload handling: redaction, sampling, retention, access control, and whether content capture is permitted.
4. Build dashboards or queries for latency, failures, cost, and quality proxies; add human feedback or eval links where the product needs them.
5. Test one failure trace end to end and confirm the telemetry answers a concrete operational question.

## Decision checks

- A trace with every prompt and response may expose personal data; collect only what is justified.
- Quality cannot be inferred from latency or token count alone.
- Label estimated cost separately from billed cost when pricing or usage detail is incomplete.

## Safety rule

Capture prompt or response content only under the project's privacy policy, with access controls, redaction, and retention appropriate to the data.

## Output and connections

Return a telemetry schema, instrumentation map, privacy choices, and example incident queries. OpenTelemetry or an observability platform is optional; existing logs and traces can be mapped first. In chat, draft the schema without claiming live measurements. Consult current [OpenTelemetry GenAI conventions](https://opentelemetry.io/docs/specs/semconv/gen-ai/).
