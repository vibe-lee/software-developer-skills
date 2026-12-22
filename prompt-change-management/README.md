# prompt-change-management

Treat a prompt change as an application behavior change with a version, reason, tests, and rollback path.

## Use it

- "Revise our support agent prompt without regressing refund handling."
- "Compare these two prompt versions before rollout."

## Inputs and access

No MCP is required. A prompt registry or evaluation platform can help; otherwise use project files and sanitized fixtures.

## What to provide

Current prompt and variables, task contract, failure examples, model and settings, evaluation cases, deployment mechanism, and privacy constraints.

## What you get

A versioned prompt diff, evaluation comparison, and rollout and rollback plan.

## How to judge the result

The comparison controls model and settings and reports regressions by task slice.

Read [SKILL.md](SKILL.md) for the complete workflow and decision checks.

## Install

Use the [repository installation guide](../README.md#install-a-skill). Keep this whole folder together; [SKILL.md](SKILL.md) is its entrypoint.

See [examples.md](examples.md) for prompt checks.
