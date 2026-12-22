# implementation-plan

Create a reviewable sequence of coding steps and checks for a defined change.

## Use it

- "Plan the steps to add audit logging to this service."
- "Write an implementation plan for the migration described in this spec."

## Inputs and access

A defined goal and repository context help; no external service is required. In chat, provide acceptance criteria and the relevant file map.

## What to provide

Desired behavior, acceptance criteria, relevant code, tests, and rollout constraints.

## What you get

Ordered implementation slices with a check and stop condition for each meaningful step.

## How to judge the result

The sequence respects dependencies and includes operational steps only when the change requires them.

Read [SKILL.md](SKILL.md) for the complete workflow and decision checks.

## Install

Use the [repository installation guide](../README.md#install-a-skill). Keep this whole folder together; [SKILL.md](SKILL.md) is its entrypoint.

See [examples.md](examples.md) for prompt checks.
