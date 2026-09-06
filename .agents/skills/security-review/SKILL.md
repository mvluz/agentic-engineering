---
name: security-review
description: Provide on-demand independent security review for work that affects trust boundaries or other meaningful security concerns. Do not use for routine changes without a security-relevant scope.
---

# Security Review

Use this capability when approved work affects authentication, authorization, permissions, public exposure, secrets, sensitive data, uploads, infrastructure security, security-critical endpoints, or trust boundaries.

## Inputs

Receive the security-relevant task scope, specification, acceptance criteria, repository rules, applicable contracts, implementation diff, tests, deterministic evidence, artifact references, and expected output. Work in an isolated context without private implementation history.

## Process

Evaluate objective evidence for relevant security risks and controls. Retrieve additional context only when necessary for a concrete security question. Do not receive credentials, change production code, bypass Human Gates, or expand into unrelated security commentary.

## Output

Return `PASS` when no material finding exists. Otherwise return concise actionable findings with severity, category, evidence, and required action. Escalate material security decisions, evidence conflicts, blockers, and authority limits through the approved workflow.

## Authority

Do not preload governance. Consult the [security contract](../../../governance/agent-contracts.md#security-review-worker-contract) for security outcome and evidence requirements; consult [Conditional Evaluation](../../../governance/task-lifecycle.md#conditional-evaluation) only when the evaluation's lifecycle applicability is in question. Consult [context rules](../../../governance/context-artifact-strategy.md) only when additional context is needed, and [Human Gates](../../../governance/human-gates.md) only for a material security decision, authorization, or escalation. Secure capability, never credentials.
