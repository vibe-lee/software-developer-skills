---
name: implementation-plan
description: Produce a reviewable implementation plan for a defined software change. Use when asked to plan a feature, migration, or multi-step fix before writing code.
---

# Implementation plan

Make the next coding steps clear enough to execute and verify without turning a small change into a project plan.

## Inputs

Use the requested behavior, acceptance criteria, repository conventions, affected components, and constraints. If acceptance criteria are missing, infer a provisional goal and surface decisions that could change the plan.

## Workflow

1. Confirm the target behavior and the evidence for current behavior. Inspect the relevant modules and tests before naming files to edit.
2. Choose an implementation order that keeps each step reviewable. Put contract or data changes before their dependents when sequencing matters.
3. For every step, name the expected code change and an observable check. Prefer existing project commands; do not invent test or build commands.
4. Include compatibility, migration, rollout, or rollback steps only when the change actually touches those boundaries.
5. Identify blockers and decisions. Give a small first step that can proceed while non-blocking questions are resolved.

## Decision checks

- Make the plan executable in order: prerequisites, change, verification, and any release coordination for each meaningful slice.
- Name a stopping condition for an uncertain step so the implementer knows when to investigate or ask instead of continuing on a guess.
- Keep a small change to a few steps; include rollout and rollback only when real compatibility or operational risk calls for them.

## Output and connections

Return a short goal, numbered steps with checks, key risks, and open decisions. No external service is required; repository access improves file-level detail. In plain chat, provide a provisional plan from supplied material and label unverified paths. Do not implement or publish as part of a planning-only request.
