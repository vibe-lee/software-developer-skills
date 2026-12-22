# llm-evaluation-design

Make quality claims testable against the application's real tasks. Keep evaluation cases and scoring criteria independent of the candidate change.

## Use it

- "Design an eval suite for our support assistant before changing its prompt."
- "Define how to score factuality and refusal behavior for these customer questions."

## Inputs and access

No MCP is required. An evaluation platform or logs connection helps collect cases; otherwise use sanitized examples and project fixtures.

## What to provide

Task definition, user journeys, failure reports, sample inputs and outputs, current prompt/model settings, and business constraints. Remove or protect sensitive examples.

## What you get

A representative test set, scoring rubric, slice thresholds, and comparison plan.

## How to judge the result

Cases reflect real tasks, graders have clear criteria, and results show important slices.

Read [SKILL.md](SKILL.md) for the complete workflow and decision checks.

## Install

Use the [repository installation guide](../README.md#install-a-skill). Keep this whole folder together; [SKILL.md](SKILL.md) is its entrypoint.

See [examples.md](examples.md) for prompt checks.
