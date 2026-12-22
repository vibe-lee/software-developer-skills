---
name: systematic-debugging
description: Investigate a software bug or failing test to identify its cause and verify a fix. Use when behavior is wrong, intermittent, or unexplained and the user asks for debugging help.
---

# Systematic debugging

Move from a symptom to a supported cause before changing code. Scale the investigation to the failure's cost and reproducibility.

## Inputs

Use the observed and expected behavior, reproduction steps, logs or stack traces, environment, and relevant code. Ask for the smallest missing fact needed to reproduce or distinguish plausible causes.

## Workflow

1. Reproduce the failure or establish the exact evidence already available. Record the command, input, environment, and observed result; do not call a guess a reproduction.
2. Narrow the failing path through logs, code flow, recent changes, or controlled experiments. Keep a short list of hypotheses and a discriminating check for each.
3. Find the earliest point where actual state diverges from expected state. Confirm the cause with a test or observation that would fail under the original behavior.
4. Make the smallest fix that addresses that cause when the user asked for a fix. Add a durable regression check when it captures the failure meaningfully.
5. Rerun the reproduction and relevant surrounding checks. Report what passed, what failed, and any remaining uncertainty.

## Decision checks

- Prefer a check that separates competing hypotheses over repeated logging that confirms only the symptom.
- When reproduction is intermittent, record frequency and conditions; compare multiple runs or an isolating experiment before declaring a cause.
- A fix is supported when the original failure is explained, a regression check detects it, and the relevant path passes after the change.

## Safety rule

If the reproduction can charge, delete, notify, or otherwise affect real users, use a safe fixture or isolated environment before running it.

## Output and connections

Give the symptom, evidence, root cause or current hypothesis, fix, and verification. No service is required; logs, debugger, and test tools help. In plain chat, reason from supplied artifacts and propose the next discriminating check. For intermittent failures, do not claim success from one passing run; state the limits of verification.
