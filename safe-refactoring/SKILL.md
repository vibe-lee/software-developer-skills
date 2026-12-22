---
name: safe-refactoring
description: Restructure existing software while preserving externally observable behavior. Use when asked to simplify, extract, rename, or reorganize code without changing its contract.
---

# Safe refactoring

Improve the requested structure while keeping the behavior boundary explicit and verifiable.

## Inputs

Use the code to refactor, its callers and tests, the desired structural improvement, and compatibility constraints. Clarify only when the requested change could alter public behavior.

## Workflow

1. State the behavior and interfaces that must remain stable, including errors, ordering, data formats, and side effects where relevant.
2. Inspect callers and existing tests. Choose the smallest coherent structural step and avoid unrelated cleanups.
3. Establish a meaningful baseline with existing tests or focused characterization checks when behavior is poorly documented.
4. Make one structural change at a time, preserving names or compatibility shims when consumers depend on them. Use language-aware rename tools when available.
5. Run relevant checks after each risky step and compare observable behavior. Review the final diff for accidental contract changes.

## Decision checks

- List the observable contract before editing, including serialization, errors, order, timing, and side effects where applicable.
- If behavior is undocumented, add a focused characterization check that would catch an accidental change.
- Review the final diff for mixed behavior changes; split intentional behavior changes into a separate request or clearly labeled change.

## Output and connections

Return the structural change, preserved contract, checks run, and any behavior that could not be verified. No external service is required. In plain chat, propose a refactor and show a patch only for provided code; do not claim equivalence without evidence.
