# security-review

Review a change for practical security weaknesses tied to real trust boundaries.

## Use it

- "Security review this new file upload endpoint."
- "Check this authorization change for cross-tenant access risks."

## Inputs and access

Code, data flows, and auth context help; no external service is required. Optional scanners or advisory feeds require the project's existing access.

## What to provide

Changed code or design, entry points, trust boundaries, auth model, and deployment context.

## What you get

Findings with exploit path, preconditions, impact, evidence, mitigation, and residual risk.

## How to judge the result

Each finding ties an attacker-controlled action to an actual asset or privilege boundary.

Read [SKILL.md](SKILL.md) for the complete workflow and decision checks.

## Install

Use the [repository installation guide](../README.md#install-a-skill). Keep this whole folder together; [SKILL.md](SKILL.md) is its entrypoint.

See [examples.md](examples.md) for prompt checks.
