---
name: review-change
description: Independently review a completed implementation change for correctness, maintainability, regressions, and missing validation. Do not use to implement or silently fix production code.
---

# Review Change

Use this capability only when independent implementation review is required by the approved workflow or request.

## Inputs

Receive the task scope, acceptance criteria, relevant specification, repository rules, implementation diff, tests, deterministic validation evidence, artifact references, and expected output. Work in a fresh isolated context without private implementation history.

## Process

Evaluate correctness, maintainability, regressions, unnecessary complexity, missing tests, repository-rule violations, and relevant specification inconsistencies. Inspect only additional evidence needed for a concrete finding. Do not become the implementation worker or silently modify production code.

## Output

Return `PASS` when no meaningful finding exists. Otherwise return concise, independently actionable `CHANGES_REQUIRED` findings with severity, evidence, and required action. Report material conflicts, blockers, or authority limits through the approved workflow.

## Authority

Do not preload governance. Consult [independent evaluation](../../../governance/orchestration.md#independent-evaluation) only when isolation or evidence independence is in question, and [Independent Change Review](../../../governance/task-lifecycle.md#independent-change-review) only when review applicability or correction handling is relevant. Consult [contracts](../../../governance/agent-contracts.md) for outcome vocabulary, escalation, or reclassification, and [context rules](../../../governance/context-artifact-strategy.md) only when additional context is needed. Escalate a material authority decision through [Human Gates](../../../governance/human-gates.md).
