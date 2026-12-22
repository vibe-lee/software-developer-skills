# test-strategy

Choose a compact set of tests that covers the important behavior and failure modes.

## Use it

- "What should we test for this password reset flow?"
- "Design a test plan for the new cache invalidation behavior."

## Inputs and access

Behavior, acceptance criteria, and existing test configuration help; no external service is required. In chat, provide the change and current tests.

## What to provide

Change description, acceptance criteria, test architecture, and known failure modes.

## What you get

A prioritized matrix of cases, levels, setup, expected results, and gaps.

## How to judge the result

Each case detects a distinct realistic failure and has an observable pass condition.

Read [SKILL.md](SKILL.md) for the complete workflow and decision checks.

## Install

Use the [repository installation guide](../README.md#install-a-skill). Keep this whole folder together; [SKILL.md](SKILL.md) is its entrypoint.

See [examples.md](examples.md) for prompt checks.
