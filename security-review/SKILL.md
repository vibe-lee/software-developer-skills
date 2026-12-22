---
name: security-review
description: Review a software change for concrete security weaknesses in inputs, trust boundaries, access control, secrets, and dependencies. Use when asked for a security review of code or a design.
---

# Security review

Find plausible exploit paths tied to the actual system. Keep the review proportional to the exposed surface and available evidence.

## Inputs

Use the changed code or design, entry points, data flows, authentication model, deployment context, and relevant tests. If the system context is missing, state the assumptions behind each risk.

## Workflow

1. Identify untrusted inputs and where they cross into privileged operations, storage, rendering, or outbound requests.
2. Trace authorization separately from authentication: who can call each changed operation, which resource they can affect, and whether checks happen at the enforcing layer.
3. Inspect applicable failure modes such as injection, unsafe deserialization, secret exposure, path traversal, cross-tenant access, and dependency risk. Do not force every category onto unrelated code.
4. Validate findings with a code path or safe local proof when possible. Do not run intrusive tests against systems without authorization.
5. Recommend a concrete mitigation and a regression check for each supported finding; note residual risk and unreviewed surfaces.

## Decision checks

- Describe the attacker-controlled input, trust boundary, required privilege, exploit path, and affected asset for each finding.
- Check whether an existing guard actually executes on every relevant path; a nearby guard is not sufficient evidence.
- Keep severity tied to realistic exposure and impact, and state what context would change the rating.

## Safety rule

Keep proofs local or in an authorized test environment; do not turn a review request into intrusive testing of a live target.

## Output and connections

Report severity, affected path, preconditions, impact, evidence, and fix for each finding. No external service is required; scanners or advisory feeds are optional and must be configured by the user or project. In plain chat, review supplied material and avoid declaring the whole system secure from a partial excerpt.
