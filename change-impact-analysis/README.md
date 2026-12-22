# change-impact-analysis

Trace the likely code, data, API, and test effects of a proposed change.

## Use it

- "What will break if we rename the account status field?"
- "Before editing, trace which parts of the app use this authentication helper."

## Inputs and access

Repository search and read access help; no external service is required. In chat, provide relevant symbols, callers, schemas, and tests.

## What to provide

Proposed behavior change, target files or symbols, and compatibility constraints.

## What you get

An impact map across callers, data, interfaces, tests, and documentation, with a verification plan.

## How to judge the result

Observed dependencies are separated from likely or uninspected consumers.

Read [SKILL.md](SKILL.md) for the complete workflow and decision checks.

## Install

Use the [repository installation guide](../README.md#install-a-skill). Keep this whole folder together; [SKILL.md](SKILL.md) is its entrypoint.

See [examples.md](examples.md) for prompt checks.
