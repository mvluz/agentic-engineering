# Execution State and Checkpoints

This document defines the logical Execution State and Checkpoint strategy for the initial Agentic Engineering system. It defines what operational state must survive isolated executions and fresh sessions, not how that state is stored.

## Core Principle

A checkpoint must preserve enough operational state to resume safely, but no more than is necessary to determine current position, dependencies, blockers, and next eligible work.

Operational state must never depend on conversational memory.

## Operational Source of Truth

The intended operational source of truth is GitHub Issues / GitHub Projects. GitHub MCP has passed technical validation and is the intended operational capability. The approved operational representation is governed by [governance/github-workflow.md](github-workflow.md).

The distinction is:

- GitHub: operational work state;
- repository: durable technical memory and engineering artifacts;
- conversation: temporary execution context, never authoritative state.

Repository files must not become competing temporary task-progress trackers.

## When Operational State Begins

Operational execution state begins when approved work is materialized in GitHub.

For new full-path work, materialization follows:

Product Requirement -> Technical Specification -> Implementation Plan -> Atomic Tasks -> Consistency Check PASS

After the required Consistency Check succeeds, approved Atomic Tasks become eligible to be materialized as GitHub operational work according to [governance/github-workflow.md](github-workflow.md). Existing planned Tasks already retain their operational state. A direct request without an existing Task does not require an artificial GitHub item or checkpoint merely for process structure.

## Minimum Checkpoint Contract

When applicable, a checkpoint must preserve enough information to determine:

- active requirement, Feature, or Task and relevant repository or repositories;
- references to the Technical Specification, Implementation Plan, and other required durable artifacts when they exist;
- last completed Atomic Task, current Atomic Task, next eligible Atomic Task, and current operational status;
- blockers, pending Human decisions, replan requirements, and unresolved dependencies;
- relevant commits, Pull Requests, implementation artifacts, validation status, and review status.

Checkpoints should reference authoritative artifacts rather than duplicate their contents.

## Initial Operational States

The initial lifecycle vocabulary is intentionally small:

- `PLANNED`
- `READY`
- `IN_PROGRESS`
- `BLOCKED`
- `NEEDS_DECISION`
- `VALIDATING`
- `CHANGES_REQUIRED`
- `TECHNICALLY_COMPLETE`
- `DONE`

No additional states should be introduced unless approved governance demonstrates a real requirement.

Meaningful transitions include:

Atomic Task created -> `READY`

Execution authorized -> `IN_PROGRESS`

Blocker discovered -> `BLOCKED`

Human decision required -> `NEEDS_DECISION`

Required validation begins -> `VALIDATING`

Evaluation requires correction -> `CHANGES_REQUIRED`

Technical lifecycle requirements succeed -> `TECHNICALLY_COMPLETE`

Task operational state is persisted -> STOP boundary

Required Human review or approval of the technically converged delivery unit -> `DONE`

After a Task's final state is persisted, identify the next eligible Atomic Task and STOP the current Agent Run. The Root Engineering Copilot may start that Task only when it remains within the current Human authorization and no Human Gate or blocker applies.

## State Update Responsibility

The Root Engineering Copilot owns state consolidation and persistence:

- workers return implementation or evaluation results and evidence;
- the Root determines consolidated technical state and persists operational state in GitHub.

Workers do not require direct GitHub MCP access merely to report routine progress. The Root Engineering Copilot remains the primary GitHub operational capability owner in v1.

Operational state is a current-state checkpoint, not an execution diary. Do not record every inspected file, hypothesis, reasoning step, tool invocation, or temporary implementation attempt. Git and Pull Requests preserve implementation changes, Execution Telemetry preserves runtime measurements, repository artifacts preserve technical knowledge, and Agent Contracts preserve concise execution outcomes.

## Mandatory Persistence Boundary

No next Atomic Task may start until the previous task's final operational state has been persisted successfully.

Atomic Task -> technically complete -> persist evidence and appropriate final operational state -> identify next eligible task -> STOP

If operational state cannot be persisted safely, do not begin the next Atomic Task. Report the persistence problem through the Root/Human escalation path.

## Fresh Session Reconstruction

A fresh Root Engineering Copilot session must reconstruct current execution position without previous conversation history:

Fresh session -> query GitHub operational state -> identify active work -> determine current or last completed task -> determine next eligible task -> identify blockers and decisions -> resolve specification and plan references when they exist -> retrieve repository context when required

It must be possible to determine what operational work is active, the last completed task, whether work is in progress, the next eligible task, blockers, pending Human decisions, and the locations of required durable artifacts when they exist.

## Interrupted Execution and State Reconciliation

`IN_PROGRESS` does not prove completion. If execution terminates unexpectedly while an Atomic Task is `IN_PROGRESS`, a fresh session must not assume success, mark the task `DONE` without evidence, or start the next task automatically.

State Reconciliation determines whether operational state and technical evidence remain consistent. Relevant evidence may include repository state, commits, Pull Requests, implementation artifacts, validation results, structured handoffs, and current GitHub state.

Reconciliation may result in:

- Resume: the task remains incomplete and continues from durable evidence;
- Restart: insufficient durable progress requires executing the task again;
- Reconcile Completion: objective evidence proves completion and operational state is updated;
- Block: evidence is insufficient or contradictory and requires diagnosis or decision.

State Reconciliation must not reconstruct private reasoning from the interrupted agent.

## Replanning

When the Root determines from planning evidence that the approved Implementation Plan must change, it initiates replanning and records the resulting evidence in the appropriate canonical operational state. Replanning is an action and transition, not an additional operational state. Affected Atomic Tasks may become obsolete, superseded, modified, or replaced.

After replanning:

1. update the Implementation Plan;
2. derive or update Atomic Tasks;
3. perform required consistency validation;
4. update operational work;
5. resume sequential execution.

Do not silently execute tasks derived from an invalidated Plan. The exact representation of superseded or replaced tasks is deferred.

## Technical and Operational Completion

`TECHNICALLY_COMPLETE` and `DONE` are distinct. `TECHNICALLY_COMPLETE` means the Root determined from required technical lifecycle evidence that the conditions succeeded. A Task's final operational state must be persisted before another Task begins. The Human-selected delivery unit - Task, User Story, or Feature - becomes `DONE` only after required Human review or approval.

Task technically complete -> persist Task operational state -> STOP boundary

Delivery unit technically converged -> `TECHNICALLY_COMPLETE` -> Human review or approval -> `DONE`

## Blockers, Decisions, and Evidence

Blockers and pending decisions that prevent safe continuation must be preserved concisely, for example:

BLOCKED

Reason:
<concise blocker>

or:

NEEDS_DECISION

Decision:
<required Human decision reference>

Checkpoint state should reference authoritative Technical Specifications, Implementation Plans, commits, Pull Requests, validation evidence, and review evidence when they exist. Follow: "One authoritative home whenever practical."

## Relationship With GitHub Workflow

This document defines what operational state must survive. [governance/github-workflow.md](github-workflow.md) defines the approved GitHub hierarchy, Project fields, and status mapping. This document does not duplicate that representation.

Concrete MCP commands, schemas, synchronization automation, automatic recovery mechanisms, Issue templates, and label usage remain outside this document.

## Relationship With Existing Governance

Execution State must remain consistent with:

- `governance/task-lifecycle.md`;
- `governance/orchestration.md`;
- `governance/context-artifact-strategy.md`;
- `governance/agent-contracts.md`;
- `governance/github-mcp.md`;
- `governance/human-gates.md`.

Detailed policies remain owned by those documents.

## Initial Strategy Summary

1. GitHub Issues / Projects are the operational source of truth.
2. Repository artifacts are technical memory, not task-progress state.
3. Conversational memory is never authoritative.
4. Persist only the state necessary for safe continuation.
5. Update state at meaningful lifecycle transitions.
6. The Copilot owns routine operational persistence in v1.
7. No next Atomic Task begins before previous final state is persisted.
8. `IN_PROGRESS` never implies completion.
9. Interrupted work requires State Reconciliation.
10. Replanning invalidates affected downstream execution state.
11. `TECHNICALLY_COMPLETE` and `DONE` are distinct.
12. Fresh sessions reconstruct state from persistent sources.
