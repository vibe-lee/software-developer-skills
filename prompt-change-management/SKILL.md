---
name: prompt-change-management
description: Version and safely roll out prompts used by an application or agent. Use when asked to revise a production prompt, compare prompt versions, or prevent regressions while changing model instructions.
---

# prompt-change-management

Treat a prompt change as an application behavior change with a version, reason, tests, and rollback path.

## Inputs

Current prompt and variables, task contract, failure examples, model and settings, evaluation cases, deployment mechanism, and privacy constraints.

## Workflow

1. Define the behavior to change and the behavior that must remain stable; keep the change scoped to one hypothesis.
2. Record the current prompt version, model, settings, tool contract, and input schema so comparisons are reproducible.
3. Edit instructions or examples in the project's source of truth. Avoid duplicate or conflicting instructions and validate substituted variables.
4. Run representative evaluations and inspect individual regressions, not only aggregate scores. Compare cost, latency, and refusal behavior when relevant.
5. Document the version delta, evidence, rollout scope, monitoring signal, and rollback trigger. Deploy only when requested and authorized.

## Decision checks

- Do not attribute a behavior change to the prompt when model, tools, or data also changed.
- Keep secrets and private production examples out of committed prompt files.
- A passing small test set does not prove broad stability; report coverage limits.

## Safety rule

Do not replace a production prompt from a single favorable example; compare representative cases and retain a rollback version.

## Output and connections

Return a prompt diff, test cases and results, rollout recommendation, and rollback trigger. A prompt registry is optional; use the project's repository when available. In chat, draft a versioned change and mark unrun evaluations. See [prompting guidance](https://developers.openai.com/api/docs/guides/prompting) and [evaluation best practices](https://developers.openai.com/api/docs/guides/evaluation-best-practices).
