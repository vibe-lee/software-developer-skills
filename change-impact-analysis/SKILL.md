---
name: change-impact-analysis
description: Trace the likely effects of a proposed software change across code, data, interfaces, and tests. Use before editing when asked what a change will affect or what may break.
---

# Change impact analysis

Find the smallest reliable change surface and the risks a developer should check before implementation.

## Inputs

Use the proposed behavior change, repository, relevant symbols or files, and any compatibility constraints. If the target is vague, locate likely entry points and state the assumption.

## Workflow

1. Identify the behavior or interface being changed and its current implementation. Trace calls both into and out of it rather than relying on a filename search alone.
2. Follow data shape changes through producers, consumers, persistence, serialization, and external boundaries. Inspect configuration and generated code when they participate in the path.
3. Search for direct and indirect callers, tests, documentation, and scripts that rely on the current behavior. Use language-aware tools when available; confirm search hits in context.
4. Classify affected items as required edits, likely checks, or unknowns. Separate evidence of actual use from speculation about possible use.
5. Recommend a verification plan covering the highest-risk paths and compatibility points. If the change is broad, identify a smaller first slice.

## Decision checks

- Treat exported APIs, persisted data, and cross-service messages as compatibility boundaries even if local callers are few.
- Assign confidence to each impact claim: observed reference, inferred dependency, or uninspected consumer.
- If generated files appear, identify their source and regeneration path before proposing direct edits.

## Output and connections

Return a path or symbol-based impact map, risk list, and verification checklist. No external service is required; code search and test tools help. In plain chat, analyze provided files and call out uninspected callers. Do not edit code or claim exhaustive coverage unless the relevant graph was inspected.
