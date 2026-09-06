---
name: implement-task
description: Implement and deterministically validate one approved direct request or assigned Atomic Task in one target repository. Do not use for multi-repository work, product planning, or untracked fixes.
---

# Implement Task

Use this capability to perform one approved direct request or Atomic Task in one target repository.

## Inputs

Receive the direct objective or Atomic Task, target repository, acceptance criteria, relevant specification and plan references when they exist, repository instructions, contracts, constraints, validation requirements, resolved decisions, and expected output. Work in an isolated context and retrieve further artifacts only when required.

## Process

Follow the target repository's `AGENTS.md` and authoritative documentation. Implement only within assigned scope, update implementation-related tests, run applicable deterministic checks, and correct in-scope deterministic failures. Update durable repository memory only when the work changes durable technical truth. Do not create planning artifacts or operational work merely to restate a sufficiently clear direct request.

Do not own more than one repository, treat GitHub operational state as repository memory, change operational state directly, expand scope, or assume later quality validation will replace deterministic verification. Report blockers, conflicts, missing authority, or out-of-scope work instead of guessing.

## Output

Return a minimum-sufficient approved outcome with artifact references, deterministic validation evidence, and only relevant risks or required actions.

## Authority

Do not preload governance. The target repository's `AGENTS.md` is the required operating map. Consult the [repository strategy](../../../governance/repository-agent-strategy.md) only for repository-memory or repository-boundary questions; the [testing strategy](../../../governance/testing-strategy.md) only when selecting or interpreting validation; and the [task lifecycle](../../../governance/task-lifecycle.md) only when task-state or lifecycle behavior is relevant. Consult [contracts](../../../governance/agent-contracts.md) for an outcome, escalation, or reclassification question, and [context rules](../../../governance/context-artifact-strategy.md) only when additional context is needed. Escalate a material authority decision through [Human Gates](../../../governance/human-gates.md).
