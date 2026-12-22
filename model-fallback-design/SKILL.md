---
name: model-fallback-design
description: Design fallback behavior for an AI feature when a model is slow, unavailable, costly, or fails a task. Use when asked to choose backup models, degrade gracefully, or route requests by capability and risk.
---

# model-fallback-design

Keep the user's task reliable when the preferred model cannot complete it. Define when to retry, reroute, defer, or return an honest partial result.

## Inputs

User task and quality floor, primary and candidate models, latency and cost limits, failure types, tool dependencies, data restrictions, and evaluation results.

## Workflow

1. Classify failures: timeout, rate limit, provider outage, invalid output, low confidence, or policy and capability mismatch.
2. Choose a response for each class: bounded retry, fallback model, deterministic path, queue, human review, or clear failure message.
3. Verify that any fallback supports required input types, tools, context length, data residency, and output contract.
4. Evaluate fallback quality on representative cases and test duplicate side effects, idempotency, and user-visible latency.
5. Define circuit-breaker or routing signals, monitoring, and recovery to the primary path; implement only when requested.

## Decision checks

- Never route restricted data to a provider that lacks the required permission or controls.
- Do not treat a low-quality answer as success merely because it is fast or cheap.
- Retries of tool or business actions may duplicate side effects; guard them explicitly.

## Safety rule

A fallback must satisfy the workload's data, tool, and output constraints; otherwise return a bounded failure or escalate.

## Output and connections

Return a failure-to-response matrix, routing criteria, quality evidence, and recovery plan. Provider connections are optional for live tests; use supplied contracts and evaluation results in chat. Verify current provider capabilities before naming APIs or limits.
