---
name: codebase-onboarding
description: Map an unfamiliar software repository so a developer can start work safely. Use when asked to explain a codebase, find its entry points and conventions, or prepare to contribute to an existing project.
---

# Codebase onboarding

Build a compact, evidence-backed map of the repository for the user's intended task. Prefer the paths and commands that help someone make their next change over a tour of every file.

## Inputs

Use the repository, its README and project instructions, build manifests, test configuration, and the user's area of interest. If the user provides only excerpts, map those excerpts and label what remains unknown.

## Workflow

1. Identify the language, build system, application entry points, and major packages from files actually present. Read project instructions before proposing commands.
2. Trace one representative request, job, or command through the relevant modules. Name the interfaces and data stores it touches. Distinguish observed connections from inferred ones.
3. Find the closest existing implementation and test for the user's intended work. Note local naming, error handling, and configuration conventions with file paths.
4. Locate documented setup, test, and run commands. Run a safe discovery or test command only if the environment permits it; report the exact result instead of calling an unrun command verified.
5. Produce a short map: where to start, how the relevant flow works, how to check a change, and the largest unanswered questions. Link each non-obvious claim to a path or symbol.

## Decision checks

- Identify whether the repository is a monorepo; scope the map to the relevant package and distinguish generated or vendored code from maintained code.
- For every suggested setup or test command, state whether it was found in project files, inferred from a manifest, or actually run.
- If entry points conflict, trace one real invocation to resolve them before presenting an architecture map.

## Boundaries and connections

Do not edit code or install dependencies for an orientation request. No external service is required; repository read access improves the result. In plain chat, ask for the directory tree, relevant manifests, and a few source files, then give a provisional map. Never invent paths, commands, or architecture that the evidence does not show.
