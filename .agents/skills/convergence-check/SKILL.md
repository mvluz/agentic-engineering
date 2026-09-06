---
name: convergence-check
description: Independently determine whether a meaningful planned work item or Feature satisfies its approved requirements after implementation. Do not implement fixes or use this after every Atomic Task.
---

# Convergence Check

Use this capability at a meaningful planned work-item or Feature boundary when the lifecycle requires confirmation that the delivered implementation has converged. Do not use it as ceremony after every Atomic Task or for trivial direct work.

## Inputs

Receive references to the approved Product Requirement, Technical Specification, and Implementation Plan when they exist; acceptance criteria; relevant implementation state; deterministic validation evidence; repository artifacts; and expected output. Work in a fresh isolated context without implementation narratives or parent conversational history.

## Process

Compare only the relevant objective evidence. Determine whether required behavior is present, applicable specification and acceptance criteria are satisfied, the Plan was realized where applicable, required validation exists, and material implementation gaps or omitted work remain. Do not rely on task statuses alone, modify artifacts, implement fixes, or spawn workers.

## Output

Return `PASS` with concise evidence when the approved requirement is satisfied. Return `CHANGES_REQUIRED` with the minimum actionable gaps, supporting references, and required next action when concrete gaps remain. Return `BLOCKED` when required evidence is unavailable. Return control to the Root for any planning, implementation, operational-state, or authority decision.

## Authority

Do not preload governance. Consult the [Convergence Check rules](../../../governance/task-lifecycle.md#convergence-check) only to confirm applicability or delivery-boundary behavior; consult [independent evaluation](../../../governance/orchestration.md#independent-evaluation) only when isolation or evidence independence is in question. Consult [contracts](../../../governance/agent-contracts.md) for an outcome, escalation, or reclassification question, and [context rules](../../../governance/context-artifact-strategy.md) only when additional context is needed. Escalate a material authority decision through [Human Gates](../../../governance/human-gates.md).
