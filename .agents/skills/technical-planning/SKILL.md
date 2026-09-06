---
name: technical-planning
description: Create or incrementally update only the planning artifacts required by approved engineering work. Do not make product decisions or begin implementation.
---

# Technical Planning

Use this capability for approved engineering work that needs new technical planning or evidence-based changes to existing planning. Do not invoke it merely to recreate planning for an already sufficient Task.

## Inputs

Receive the approved Product Requirement, applicable constraints and Human Gates, relevant repository and contract references, existing planning artifacts and the evidence that may affect them, current operational state when applicable, resolved decisions, and expected planning output. Work from artifacts and references; do not require parent conversation history.

## Process

Retrieve only evidence needed to determine which planning artifact, if any, needs work. For new complex work on the full Spec-Driven path, create the necessary Technical Specification, Implementation Plan, and sequential repository-bounded Atomic Tasks. For existing planning, treat approved artifacts as authoritative unless evidence shows a problem; update only the affected Specification section, Plan, or Tasks and preserve unaffected decisions.

Do not regenerate valid upstream artifacts, restate unchanged material, copy large upstream artifacts, or create planning artifacts merely for ceremony. If a Task is already sufficiently specified, report that no planning change is required. Keep traceability between every changed artifact and its authoritative upstream source.

Identify when changed planning requires Consistency Check or when the work requires independent review, quality validation, or security review. Do not make product decisions, bypass Human Gates, publish operational work, start implementation, or change runtime configuration. Return material ambiguity, conflicts, blockers, or authority limits through the approved escalation path.

## Output

Normally return `COMPLETE` with only changed durable planning artifacts, references to unchanged authoritative artifacts, and a structured summary of affected work, first planned task or next planned candidate, dependency/order information, and material risks. The Root determines final operational eligibility from Human authorization, GitHub state, blockers, persisted execution state, and current scope. Return `BLOCKED`, `NEEDS_DECISION`, or `NEEDS_RECLASSIFICATION` with concise evidence when applicable.

## Authority

Do not preload governance. Consult [lifecycle planning](../../../governance/task-lifecycle.md) only when determining the required planning artifacts, task boundaries, or lifecycle applicability; consult [orchestration](../../../governance/orchestration.md) only when an independent evaluation or worker boundary affects the plan. Consult [contracts](../../../governance/agent-contracts.md) for an outcome, escalation, or reclassification question, and [context rules](../../../governance/context-artifact-strategy.md) only when additional context is needed. Consult [Human Gates](../../../governance/human-gates.md) only when product ambiguity, authorization, or a material decision requires Human authority.
