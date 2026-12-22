---
name: test-strategy
description: Design a focused software test plan for a feature, bug fix, or risky change. Use when asked what to test, which test level to use, or how to cover edge cases without a bloated suite.
---

# Test strategy

Choose tests that reveal realistic failures and give maintainers useful feedback. Do not reward test count over coverage of behavior.

## Inputs

Use the behavior or change, acceptance criteria, code and test architecture, known incidents, and available test tools. If code is unavailable, state assumptions about boundaries and dependencies.

## Workflow

1. List the important behaviors and failure modes, including permissions, invalid inputs, persistence, timing, and external responses only where relevant.
2. Map each risk to the cheapest test level that can observe it. Favor real boundaries for integration risks and small isolated tests for pure logic.
3. Identify existing tests that already cover the behavior; extend them where that improves clarity. Avoid tests that only repeat implementation details or mock away the risk.
4. Define a compact set of cases with setup, action, expected result, and why each case matters. Include a negative or failure case when it is consequential.
5. Name the project commands to run only when found in repository documentation or configuration. Record gaps that need a test environment or fixture.

## Decision checks

- Give each proposed test a failure it can detect and an observable oracle; omit cases with no distinct signal.
- Use boundary-level tests for contracts, persistence, and integration behavior that mocks cannot establish.
- For nondeterministic code, control time, randomness, and external responses where possible while preserving the risk under test.

## Output and connections

Return a prioritized test matrix and a short explanation of tradeoffs. No external service is required. In plain chat, provide a provisional matrix from the supplied behavior. Do not claim tests passed when you only designed them.
