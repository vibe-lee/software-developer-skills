---
name: issue-to-spec
description: Turn a software feature request or bug report into an implementable specification with acceptance criteria. Use when a developer asks to clarify a ticket, define scope, or resolve ambiguity before coding.
---

# Issue to spec

Turn the request into a small agreement about observable behavior. Keep product choices with the user when the evidence cannot settle them.

## Inputs

Use the issue text, examples, affected users, current behavior, constraints, and relevant repository or product documents. Ask only for decisions that materially change behavior, compatibility, or scope.

## Workflow

1. Separate the reported problem from a proposed solution. State who is affected, what they are trying to do, and the current failure or gap.
2. Inspect existing behavior and nearby conventions when project material is available. Mark each statement as observed, requested, or assumed.
3. Define the smallest useful behavior change. Include normal flow, important edge cases, error behavior, and what stays outside scope when those boundaries matter.
4. Write acceptance criteria as outcomes a reviewer can verify, not implementation instructions. Give concrete examples of inputs and expected results where ambiguity is likely.
5. List unresolved decisions with a recommended default and why. If a decision blocks the spec, ask the user before treating the draft as final.

## Decision checks

- Separate product decisions from engineering choices; do not settle user-visible behavior from code conventions alone.
- For each acceptance criterion, give an observable pass condition and at least one representative example when ambiguity remains.
- Show conflicting or missing requirements as decisions with consequences, rather than hiding them in assumptions.

## Output and connections

Return a concise spec with problem, scope, acceptance criteria, examples, open decisions, and a verification idea. No service is required. With only chat text, draft from the supplied facts and identify missing project evidence. Do not claim a requirement came from the product or code unless it was provided or observed. Do not start implementation unless requested.
