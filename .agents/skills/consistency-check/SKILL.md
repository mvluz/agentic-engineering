---
name: consistency-check
description: Independently check that a Technical Specification, Implementation Plan, and Atomic Tasks are coherent before implementation. Read-only; do not rewrite planning artifacts.
---

# Consistency Check

Use this capability after a new or materially changed Specification, Plan, and Task set is created, or when their consistency is genuinely at risk. Do not use it for direct work with no newly created planning artifacts.

## Inputs

Receive references to the Technical Specification, Implementation Plan, Atomic Tasks, applicable constraints, and expected output. Use a fresh isolated context and inspect only the artifacts and evidence needed for the check.

## Process

Check that specification requirements are represented in the Plan, required Plan activities are represented by Tasks, dependencies and acceptance conditions are covered, and material contradictions or gaps are absent. Do not inherit private planning context, rewrite artifacts, publish tasks, or begin implementation.

## Output

Return `PASS` when coherent. Otherwise return concise, independently actionable `CHANGES_REQUIRED` findings with evidence and required correction. Escalate unresolved authority or evidence conflicts through the approved workflow.

## Authority

Do not preload governance. Consult the [Consistency Check rules](../../../governance/task-lifecycle.md#consistency-check) only to confirm applicability or the required lifecycle outcome; consult [independent evaluation](../../../governance/orchestration.md#independent-evaluation) only when isolation or evidence independence is in question. Consult [contracts](../../../governance/agent-contracts.md) for an outcome, escalation, or reclassification question, and [context rules](../../../governance/context-artifact-strategy.md) only when additional context is needed. Escalate a material authority decision through [Human Gates](../../../governance/human-gates.md).
