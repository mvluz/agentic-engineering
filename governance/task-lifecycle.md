# Atomic Task Lifecycle

This governance guideline defines the right-sized lifecycle for direct work, existing planned work, and full Spec-Driven work. It preserves sequential Atomic Task execution, validation, persistent operational state updates, and final delivery completion where applicable. It does not implement integrations, automation, or storage mechanisms.

## Repository Onboarding Exception

Repository Onboarding is a narrow pre-lifecycle bootstrap for an existing repository that lacks its first local `AGENTS.md`. An explicit Human onboarding request authorizes this exception only. It uses the bounded Root Copilot -> worker + `repository-onboarding` flow to create and validate that artifact, without a Product Requirement, Technical Specification, Implementation Plan, Atomic Task, Consistency Check, or GitHub materialization.

It must not be used for Product Work or material repository change. Those requests use one of the supported paths below. Detailed onboarding scope and repository isolation are governed by [governance/repository-agent-strategy.md](repository-agent-strategy.md).

## Process Selection

Before dispatching a worker, the Root selects the smallest process that reliably preserves correctness, evidence, safety, and long-term coherence. It considers requirement ambiguity, implementation complexity, architectural and cross-repository impact, security or privacy risk, external contract impact, reversibility, and regression risk.

The Root uses the Human request, existing work artifacts, repository operating map, known scope and risk metadata, and targeted evidence when needed. It does not deeply inspect implementation merely to classify the process. If uncertainty itself is material, it selects the safer deeper path or returns `NEEDS_DECISION`.

### Direct Execution

Use direct execution for small, well-specified, local, reversible work whose requested outcome and acceptance criteria are already clear:

Human request or existing Task -> `implement-task` -> deterministic validation -> compact result -> applicable Human Gate

Do not create a Product Requirement, Technical Specification, Implementation Plan, task decomposition, or Consistency Check merely to restate sufficient information. A direct request does not require an artificial GitHub work item; an existing Task retains its normal operational-state obligations.

### Existing Planned Work

When an approved Specification, Plan, and Tasks already exist, execute the eligible Task with `implement-task`, deterministic validation, required state persistence, and the next authorized Task or meaningful delivery-unit convergence.

Do not regenerate or reinterpret upstream planning artifacts unless evidence shows they are insufficient, inconsistent, or materially outdated. If they are, stop and replan only the necessary scope under the Replanning rules.

### Full Spec-Driven Path

Use the full path for new or materially complex work where planning is necessary:

Product Requirement -> Technical Specification -> Implementation Plan -> Atomic Tasks -> Consistency Check -> Implementation -> validation -> Convergence Check -> technical completion -> Human approval

Material new features, ambiguous requirements, foundational architecture changes, significant cross-repository work, external API or data-contract changes, security or privacy-sensitive changes, and large or difficult-to-reverse work generally justify this path. These are evidence and risk signals, not a rigid checklist.

## Lifecycle Levels

The full Spec-Driven path has five primary levels:

Product Requirement -> Technical Specification -> Implementation Plan -> Atomic Tasks -> Implementation

The Product Requirement defines what and why. The Technical Specification defines what must be technically true. The Implementation Plan defines how the Technical Specification will be delivered. Atomic Tasks are the executable engineering units derived from the Implementation Plan. Implementation produces the resulting engineering change.

## Full-Path Product Requirement

The Human Product Authority and Root Engineering Copilot define and approve the Product Requirement. It may contain:

- objective;
- business need;
- expected behavior;
- scope and out of scope;
- known constraints;
- priority;
- definition of success.

Technical implementation decisions must not be silently introduced at this stage. The Product Requirement is the upstream contract for full-path technical engineering work. Once approved, it becomes eligible for engineering planning.

## Full-Path Requirement Quality and Clarification

Before deep technical planning, meaningful ambiguity in the Product Requirement should be resolved when it would materially affect the Technical Specification. Trivial details that can be resolved safely within existing authority do not require Human clarification.

Escalation remains governed by [governance/human-gates.md](human-gates.md). This stage prevents expensive technical planning against materially ambiguous product intent and does not require a dedicated agent.

## Full-Path Technical Specification

The Root Engineering Copilot invokes a fresh worker with `technical-planning`. The worker analyzes the approved Product Requirement with relevant technical evidence and repository context, then produces:

- the Technical Specification;
- relevant architecture and system behavior;
- technical constraints and interfaces;
- API contracts and data requirements;
- integration boundaries and security requirements;
- technical acceptance conditions and compatibility expectations.

The Technical Specification is the technical contract that implementation must satisfy. It answers: “What must be technically true when this requirement is correctly implemented?”

## Full-Path Implementation Plan

The technical-planning worker creates the Implementation Plan from the approved Technical Specification. It defines how the specification will be delivered and may include affected repositories and components, implementation approach, dependency order, migration strategy, integration sequence, validation strategy, required Skills, technical risks, and execution ordering.

The Implementation Plan must remain consistent with the Technical Specification. If it requires behavior that contradicts or exceeds the specification, the specification must be reconsidered rather than silently bypassed.

The planning worker owns the produced technical artifacts. The Copilot must not author the technical solution on behalf of the worker.

## Full-Path Sequential Task Plan

The initial version executes Atomic Tasks sequentially. Only one planned engineering task is actively executed at a time, and the Root determines the order. Parallel worker execution is excluded from the initial version.

## Full-Path Atomic Tasks

On the full path, Atomic Tasks are derived from the Implementation Plan and must not be generated independently of the approved Plan. The relationship is:

Product Requirement -> Technical Specification -> Implementation Plan -> Atomic Tasks -> Implementation

Traceability between these levels must be preserved.

## Full-Path Atomic Task Readiness

Before execution, an Atomic Task must contain sufficient information for isolated work, including when applicable:

- unique task identifier;
- objective;
- relevant technical context;
- scope and out of scope;
- acceptance criteria;
- dependencies;
- relevant contracts or artifacts;
- execution configuration is selected by orchestration and normally remains separate from task content.

An Atomic Task should be independently understandable without requiring reconstruction of the complete parent-workflow history.

## Context Routing

The Root provides the executing worker only the context necessary for the current work: a direct objective or Atomic Task, applicable acceptance criteria, relevant specification when one exists, repository instructions, relevant contracts, project documentation, required artifacts, and known constraints.

Complete conversation history, private reasoning from previous workers, unrelated future tasks, and unnecessary project context are not automatically propagated. Persistent artifacts and repository knowledge are the durable mechanisms for transferring technical context.

## Consistency Check

Require a read-only Consistency Check after a new Specification, Plan, and Task set is created, after those artifacts are materially changed, or when consistency between requirement, design, and Tasks is genuinely at risk. It evaluates whether specification requirements are represented in the Plan, required Plan activities are represented by Tasks, dependencies and acceptance conditions are covered, and material contradictions or gaps are absent.

The Consistency Check must not silently rewrite the Technical Specification, Implementation Plan, or Atomic Tasks. Its preferred successful result is `PASS`; inconsistencies are returned as concise actionable findings under [governance/agent-contracts.md](agent-contracts.md).

Do not invoke the Consistency Check for direct work that has no newly created planning artifacts. When invoked, it uses a fresh isolated worker with `consistency-check`, evaluating persistent artifacts without inheriting private planning context.

## Publish Operational Tasks

After a required Consistency Check passes, full-path Atomic Tasks become eligible for representation in the intended operational source of truth: GitHub Issues / GitHub Projects. Existing planned Tasks are already represented; direct work creates no operational item merely for ceremony.

GitHub operational materialization follows [governance/github-workflow.md](github-workflow.md). GitHub MCP is the validated operational capability; concrete automation and command implementation remain outside this lifecycle policy.

## Implementation

An isolated worker with `implement-task` executes the approved direct request or Atomic Task and normally:

- implements the requested change;
- creates or updates relevant tests;
- runs applicable deterministic validation;
- updates technical artifacts when required;
- reports implementation evidence and blockers.

Implementation remains within the approved direct scope or Atomic Task scope.

## Deterministic Verification First

Before additional reasoning-heavy evaluation, applicable deterministic verification is run. Depending on the repository, this may include builds, linting, formatting checks, unit tests, integration tests, schema validation, static checks, or project-specific verification commands.

Failures normally return to a fresh `implement-task` worker for correction before independent evaluation continues.

## Quality Evaluation

Quality validation is on-demand. The Human Operator decides whether to request `quality-validation` after implementation is technically ready, as governed by [governance/testing-strategy.md](testing-strategy.md). When invoked, it evaluates whether sufficient evidence shows that the implementation satisfies applicable technical artifacts and acceptance criteria.

The `quality-validation` Skill may review acceptance coverage, inspect tests, identify missing scenarios and edge cases, add or request tests when appropriate, and produce a concise manual verification checklist when the Human requests one. It must not fix production implementation code. Implementation defects return to the Root for routing to a fresh `implement-task` worker.

## Manual Verification

Manual verification may be used when automated verification would create disproportionate cost or complexity, particularly for visual frontend or mobile behavior during the initial phase. When required, a `quality-validation` worker provides a concise and reproducible checklist. Manual verification is conditional and is not required for every Atomic Task.

## Independent Change Review

When required, change review uses a fresh isolated execution. The worker receives only necessary evidence, such as the direct scope or Atomic Task, relevant Technical Specification when one exists, acceptance criteria, repository rules, relevant diff, tests, and deterministic verification evidence.

Possible outcomes include `PASS` and `CHANGES_REQUIRED`. When changes are required, the path is:

review-change worker -> Root -> implement-task worker -> deterministic verification -> required evaluation again

The implementation worker must not independently approve its own work.

## Conditional Evaluation

Security, architecture, UX/UI, and other evaluation is conditional. Security-sensitive work may require `security-review`, major architectural changes may require an independent `technical-planning` evaluation, and interface design may require a future approved capability.

The Root determines required Skill invocation according to applicable planning, risk, Human request, and governance. These are not mandatory steps for every direct request or Atomic Task.

## Correction Loops

Validation, quality validation, change review, or other evaluation may return work for correction:

implement-task worker -> validation -> evaluation -> issue found -> Root -> fresh implement-task worker -> correction -> validation again

Correction loops must remain bounded. Retry limits, escalation thresholds, and termination conditions are defined separately under Human Gates and Termination Conditions governance and are not defined here.

## Technical Completion

An Atomic Task becomes technically complete only when all required lifecycle stages have succeeded. Depending on the work, this may include implementation, deterministic checks, required quality validation, change review, security or architecture evaluation, and manual verification.

The Root determines whether required lifecycle evidence shows that the work satisfies its applicable acceptance criteria and technical artifacts. The resulting Task status is `TECHNICALLY_COMPLETE` when a Task exists.

## Operational Work State

Operational progress must not depend on Markdown checklists or repository files used as temporary task trackers. The intended source of truth is the external work-management system, initially GitHub Issues / GitHub Projects.

The validated GitHub MCP capability is used primarily by the Root Engineering Copilot under [governance/github-mcp.md](github-mcp.md). The approved representation is defined in [governance/github-workflow.md](github-workflow.md); this document does not implement it.

## Repository Memory vs Operational State

### Repository Memory

Durable technical knowledge belongs close to the code. Examples include `AGENTS.md`, repository-specific instructions, architecture and testing documentation, API contracts, coding standards, ADRs, and durable Technical Specifications where appropriate.

Repository memory answers: “How does this repository work and how should an agent work with it?”

### Operational Work State

Operational state describes current execution progress, including the current and completed tasks, next task, blockers, pending decisions, task status, and references to commits, pull requests, or artifacts.

Operational work state answers: “What work is currently happening and where did execution stop?” It belongs in the designated external work-management system rather than temporary repository tracking files.

## State Update After Every Atomic Task

After an Atomic Task reaches technical completion, its operational state is persisted before any following Atomic Task begins. When applicable, persistent state identifies:

- which Atomic Task completed;
- its final status;
- implementation evidence;
- blockers;
- pending decisions;
- references to commits, pull requests, or artifacts;
- the next eligible Atomic Task.

GitHub fields, hierarchy, and Project configuration are defined in [governance/github-workflow.md](github-workflow.md). MCP command and automation implementation remain outside this document.

For a direct request without an existing Task, return the compact result and required evidence without creating temporary operational state merely to imitate the planned path.

## Mandatory Stop Between Atomic Tasks

Every Atomic Task Agent Run ends at a mandatory boundary:

Atomic Task -> technical completion -> operational state update -> STOP

The next Atomic Task may be identified as ready, but may start only after the prior Task's final operational state is persisted. The Root Engineering Copilot may continue when the current Human authorization covers the containing User Story or Feature. If only one Task was authorized, execution remains stopped for Human review. Mandatory Human Gates, blockers, and retry limits still stop continuation.

This preserves explicit control over token consumption, predictable execution cost, easy interruption and resumption, and controlled observation of the initial framework without requiring redundant approval between Tasks already covered by the current Human authorization.

## Session Resumption

A fresh Copilot session must reconstruct progress from persistent sources of truth. Conversational memory must not be required to determine the active requirement, Technical Specification, Implementation Plan, completed task, next task, blockers, or pending human decision.

In the intended architecture, operational progress is primarily reconstructed from GitHub Issues / Projects, while durable technical knowledge is reconstructed from repository artifacts.

## Convergence Check

At a meaningful planned work-item or Feature boundary, a fresh isolated Convergence Check compares final implementation with the approved Product Requirement, Technical Specification, and Implementation Plan when those artifacts exist. It is not a heavyweight ceremony after every Atomic Task or direct request.

It uses current implementation evidence to determine whether required behavior is present, the specification is satisfied, the Plan was realized where applicable, required validation exists, and implementation gaps or omitted work remain. It must not rely on task completion statuses alone or inherit implementation agents' private conversations.

Its preferred result is `PASS`. If gaps remain, it returns `CHANGES_REQUIRED` followed only by concise actionable findings. If required evidence is unavailable, it returns `BLOCKED`. Real remaining work returns to the Root, which routes the required planning or implementation work, updates operational state when applicable, and resumes sequential execution. Convergence uses no separate permanent runtime actor.

## Delivery-Boundary Completion

The Human-selected delivery and validation boundary may be one Task, a User Story, or a Feature. When the authorized boundary contains multiple Tasks, each Task completes and persists sequentially before the next begins. Completing an internal Task does not require a new Human approval while the larger authorized scope still permits continuation.

When the delivery unit's technical work has converged, including the Convergence Check when applicable, the Root determines it is `TECHNICALLY_COMPLETE` from the required durable evidence. The delivery unit becomes `DONE` only after the required Human review or approval. For a single authorized Task, this review occurs after that Task's deterministic validation and technical completion.

## Initial Lifecycle States

The initial conceptual state vocabulary is intentionally small:

- `PLANNED`;
- `READY`;
- `IN_PROGRESS`;
- `BLOCKED`;
- `NEEDS_DECISION`;
- `VALIDATING`;
- `CHANGES_REQUIRED`;
- `TECHNICALLY_COMPLETE`;
- `DONE`.

The human-facing GitHub Project Status mapping is defined in [governance/github-workflow.md](github-workflow.md).

## Initial Lifecycle Summary

Conceptually:

Direct: Human request or existing Task -> implement-task worker -> deterministic validation -> compact result or persisted Task state -> applicable Human Gate

Existing planned work: eligible Task -> implement-task worker -> deterministic validation -> persist Task state -> next authorized Task or meaningful delivery-unit convergence

Full Spec-Driven: Human + Copilot -> Product Requirement -> Requirement Quality / Clarification -> technical-planning worker -> Technical Specification -> Implementation Plan -> Atomic Tasks -> required consistency-check worker -> publish operational work to GitHub -> authorize Task, User Story, or Feature -> sequential implement-task worker runs -> deterministic verification -> required independent evaluation -> correction loop when necessary -> persist each Task state -> STOP boundary -> continue only within current authorized scope

When all Atomic Tasks are complete:

Authorized delivery unit converges -> `TECHNICALLY_COMPLETE` -> Root Engineering Copilot -> Human review or approval -> `DONE`

Agentic Engineering owns these lifecycle concepts independently. Spec Kit is not a dependency, and no Spec Kit commands or file conventions are introduced here.
