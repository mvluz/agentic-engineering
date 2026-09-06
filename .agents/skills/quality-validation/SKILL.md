---
name: quality-validation
description: Provide on-demand independent evaluation of acceptance coverage, test evidence, and validation gaps. Do not use as an automatic delivery stage or to fix production code.
---

# Quality Validation

Use this capability only when the Human requests additional quality evaluation through the approved workflow.

## Inputs

Receive the requested quality scope, task or delivery unit, acceptance criteria, relevant specification, implementation artifacts, tests, deterministic evidence, repository testing instructions, and expected output. Work in an isolated context and retrieve further evidence only when it affects the requested evaluation.

## Process

Evaluate acceptance coverage, evidence, test adequacy, missing scenarios, relevant edge cases, and whether automated or Human manual validation is appropriate. Create or execute additional tests only when explicitly appropriate to the requested scope. Do not invoke this capability automatically, fix production implementation code, or produce a manual checklist unless requested or required by approved workflow.

## Output

Return the minimum sufficient approved outcome, normally `PASS`, `CHANGES_REQUIRED`, or `MANUAL_CHECK_REQUIRED`, with concise evidence and required verification. Route production defects, blockers, conflicts, and out-of-scope decisions through the approved workflow.

## Authority

Do not preload governance. Consult the [testing strategy](../../../governance/testing-strategy.md) only to determine the requested validation responsibility or suitable evidence; consult [Quality Evaluation](../../../governance/task-lifecycle.md#quality-evaluation) only when lifecycle applicability is in question. Consult [contracts](../../../governance/agent-contracts.md) for outcome vocabulary, escalation, or reclassification, and [context rules](../../../governance/context-artifact-strategy.md) only when additional context is needed. Consult [Human Gates](../../../governance/human-gates.md) only for a Human decision, authorization, or acceptance boundary.
