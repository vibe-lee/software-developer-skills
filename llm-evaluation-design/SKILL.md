---
name: llm-evaluation-design
description: Design representative evaluations for an LLM application or agent. Use when asked to measure output quality, compare model or prompt changes, define graders, or set release thresholds.
---

# llm-evaluation-design

Make quality claims testable against the application's real tasks. Keep evaluation cases and scoring criteria independent of the candidate change.

## Inputs

Task definition, user journeys, failure reports, sample inputs and outputs, current prompt/model settings, and business constraints. Remove or protect sensitive examples.

## Workflow

1. Define the behavior to measure and the decision the evaluation will support.
2. Collect representative normal, edge, adversarial, and past-failure cases; prevent test-set leakage into prompt development.
3. Choose observable criteria and scoring methods: exact checks where possible, human or calibrated model grading for judgment-heavy output.
4. Create a small pilot set, inspect disagreements and grader errors, then expand only after the rubric discriminates useful from poor behavior.
5. Compare candidates on the same cases and settings; report per-slice results, uncertainty, cost, and regressions before a rollout decision.

## Decision checks

- A single average score can hide failures in high-risk slices; report those separately.
- Calibrate model graders against human judgments before relying on them for a release gate.
- Do not claim a model is safe or accurate outside the tested distribution.

## Safety rule

Sanitize production examples and keep evaluation cases out of the prompt or model development set when they are used as an independent release gate.

## Output and connections

Return an evaluation plan, case schema, rubric, baseline, thresholds, and reporting format. No specific platform is required; use project fixtures or an available evaluation service. In chat, draft cases from supplied examples without claiming a run. See [evaluation best practices](https://developers.openai.com/api/docs/guides/evaluation-best-practices) and [NIST AI RMF](https://www.nist.gov/itl/ai-risk-management-framework).
