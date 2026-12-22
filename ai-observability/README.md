# ai-observability

Instrument the application so operators can explain a bad outcome without collecting sensitive content unnecessarily.

## Use it

- "Instrument our AI agent so we can trace failed tool calls."
- "Design dashboards for LLM latency, errors, cost, and quality signals."

## Inputs and access

An observability connection is optional. Existing logs, tracing code, and a workflow diagram suffice to design instrumentation.

## What to provide

AI workflow, model and tool boundaries, current telemetry, privacy policy, volume, service-level goals, and incident questions the team needs to answer.

## What you get

An instrumentation map, telemetry schema, privacy rules, and example operational queries.

## How to judge the result

A failed request can be traced across stages without leaking unnecessary user content.

Read [SKILL.md](SKILL.md) for the complete workflow and decision checks.

## Install

Use the [repository installation guide](../README.md#install-a-skill). Keep this whole folder together; [SKILL.md](SKILL.md) is its entrypoint.

See [examples.md](examples.md) for prompt checks.
