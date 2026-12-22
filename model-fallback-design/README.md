# model-fallback-design

Keep the user's task reliable when the preferred model cannot complete it. Define when to retry, reroute, defer, or return an honest partial result.

## Use it

- "Design a fallback when our primary LLM times out."
- "Route simple requests to a cheaper model without degrading important tasks."

## Inputs and access

Live provider access is optional for testing. Without it, supply model capabilities, latency and cost data, and evaluation cases.

## What to provide

User task and quality floor, primary and candidate models, latency and cost limits, failure types, tool dependencies, data restrictions, and evaluation results.

## What you get

A failure-to-response matrix with quality floor, routing rules, and recovery checks.

## How to judge the result

Every fallback preserves task requirements, data constraints, and side-effect safety.

Read [SKILL.md](SKILL.md) for the complete workflow and decision checks.

## Install

Use the [repository installation guide](../README.md#install-a-skill). Keep this whole folder together; [SKILL.md](SKILL.md) is its entrypoint.

See [examples.md](examples.md) for prompt checks.
