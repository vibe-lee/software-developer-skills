# safe-refactoring

Improve code structure while preserving externally observable behavior.

## Use it

- "Extract this parser into smaller functions without changing its behavior."
- "Refactor this module to remove duplication and keep the API stable."

## Inputs and access

Code, callers, and tests help; no external service is required. In chat, supply the relevant code and public contract.

## What to provide

Code, callers, tests, desired structure, and public compatibility requirements.

## What you get

A focused refactor with preserved contract and checks, or a plan when code is unavailable.

## How to judge the result

Observable behavior is compared before and after the structural change.

Read [SKILL.md](SKILL.md) for the complete workflow and decision checks.

## Install

Use the [repository installation guide](../README.md#install-a-skill). Keep this whole folder together; [SKILL.md](SKILL.md) is its entrypoint.

See [examples.md](examples.md) for prompt checks.
