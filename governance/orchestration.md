# Orchestration Rules

This document defines how work moves through the initial Agentic Engineering system. It does not define detailed implementation workflows, checkpoint formats, model routing, token accounting, or telemetry rules.

## Entry Point

The Root Engineering Copilot is the normal entry point for human interaction. The Human Operator should normally communicate with the Copilot rather than manually selecting an engineering agent. The Copilot determines the appropriate route from the approved requirement and existing governance.

## Root Orchestration

The Root Engineering Copilot is the single runtime orchestration authority. The active path is:

Human Operator -> Root Engineering Copilot -> isolated worker + required Skill

For every worker run, the Root determines required work, selects the Skill, classifies execution, selects model and reasoning under Model Routing, assembles the minimum Execution Context Pack, receives the concise outcome, persists required operational state, and selects the next step or returns to the Human.

## Delegation Boundary

The runtime has one delegation boundary: Root to worker. A worker must not spawn or delegate to another worker. When it discovers another required capability, it returns concise evidence to the Root, which decides whether to invoke another isolated worker.

## Sequential Execution

The initial version must not execute engineering worker tasks in parallel. Only one planned engineering task may be actively executed at a time.

Even when a Technical Specification contains independent tasks, the Root determines an execution order and processes them sequentially. Parallel execution may be considered in a future version, but is excluded from the initial version.

## Persistent Progress

Execution must never depend on conversational memory to determine where work stopped. After every completed atomic task, persistent state must identify at least:

- the parent requirement or feature;
- the technical plan;
- completed tasks;
- current task status;
- the next eligible task;
- blockers;
- pending human decisions.

A fresh Copilot session must be able to reconstruct the stopping point from persistent artifacts. The exact persistence format is intentionally undefined.

## Result Flow

Workers return only the structured result and persistent artifacts required by the Root Engineering Copilot. The Root consolidates outcomes and presents the Human with the required result, decision, blocker, or status rather than worker execution history.

## Context Isolation

Private execution context must not automatically move between workers. A worker receives only the relevant task, applicable specification, required repository context, relevant contracts, constraints, required Skill, and necessary artifacts.

When execution finishes, its internal working context is not propagated to subsequent agents. Persistent artifacts and structured results are the collaboration mechanism.

## Escalation

Workers return technical blockers and decisions outside their assigned authority to the Root. The Root is the normal interface for escalating decisions to the Human Operator.

Conceptually:

Worker -> NEEDS_DECISION -> Root Engineering Copilot -> Human Operator

Workers should not independently interrupt the Human Operator during normal execution.

## Fast Path

Not every task requires the full Spec-Driven lifecycle.

### Administrative Work

Small administrative work may follow:

Human -> Copilot -> deterministic verification -> done

### Trivial Technical Work

A technically trivial, fully specified, low-risk repository change may follow:

Copilot -> worker + `implement-task` -> deterministic verification -> Copilot

This path is only appropriate when no meaningful technical design or decomposition is required.

### Normal Engineering Work

Work requiring meaningful technical analysis, design, decomposition, multiple relevant components, multiple repositories, or significant risk must use:

Copilot -> worker + `technical-planning` -> required sequential worker runs

The Fast Path supports cost-aware execution; it does not bypass engineering governance.

## Technical Accountability

Every normal engineering workflow has the Root Engineering Copilot responsible for orchestration, routing, consolidation, and operational persistence. Technical conclusions remain grounded in the durable planning, implementation, validation, and review artifacts produced by the appropriate workers. A workflow must not reach completion without the Root determining that the required lifecycle evidence has converged.

## Independent Evaluation

An implementation worker must not independently approve its own work when independent evaluation is required. Independent review uses a fresh isolated execution context.

The reviewing execution receives the required specifications, artifacts, repository rules, test evidence, and relevant diff without inheriting the implementation worker's private working context.

## Human Interaction

The Root Engineering Copilot is the normal communication boundary between the agent system and the Human Operator. The Human Operator normally receives consolidated status, important decisions, blockers, risks, final engineering results, and required manual validation.

The Human Operator should not need to follow internal conversations or intermediate reasoning of individual workers. When more investigation is needed, the Root invokes the appropriate fresh worker and returns a concise consolidated result.

## Initial Execution Philosophy

The initial framework favors controlled sequential execution over maximum autonomous throughput. Its goals are predictable token consumption, measurable execution cost, easy interruption and resumption, clear responsibility, strong context isolation, and simple debugging of the agent system itself.

The system may become more autonomous or parallel in future versions after sufficient operational evidence has been collected.
