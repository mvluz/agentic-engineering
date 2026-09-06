# Initial Runtime Architecture

## Core Distinction

Roles != workers != workflow steps

A role defines responsibility. A worker is an ephemeral isolated execution selected for a capability. Workers are not permanent organizational roles and are not created merely to imitate a traditional company organization.

## Flat Runtime Model

The active runtime is:

Human Operator -> Root Engineering Copilot -> isolated worker + required Skill

The Root is the sole orchestration authority. Workers are ephemeral, receive a minimal Execution Context Pack, and cannot delegate further. When more capability is needed, the worker returns evidence to the Root for a separate sequential invocation.

## Root Authority

### Root Engineering Copilot

The Root Engineering Copilot is a dedicated root agent. Its responsibilities are defined in [governance/copilot.md](copilot.md). It owns product coordination, global orchestration, state reconstruction, context routing, human escalation, and consolidated communication with the human operator. It must not become the primary technical implementation agent.

## Capability Layer

The active reusable capability layer is defined by native Skills: `repository-onboarding`, `technical-planning`, `implement-task`, `consistency-check`, `convergence-check`, `review-change`, `quality-validation`, and `security-review`. Skills define process; the Root supplies orchestration; repository artifacts supply durable technical knowledge.

Repository specialization comes from local `AGENTS.md`, applicable configuration, repository documentation, Specifications, Plans, contracts, source code, tests, and Just-in-Time retrieval. One worker executes in one repository at a time.

Independent review and validation use fresh workers and objective artifacts. Quality and security validation remain on-demand. Architecture review uses an isolated technical-planning evaluation when required; no permanent Architecture Reviewer is created.

CMS, database, UX/UI, frontend, backend, mobile, and platform specialization remain repository- and task-specific context, not permanent framework workers.

### Organizational Roles

No dedicated workers are created at this stage for Scrum Master, Product Owner, Release Manager, or Technical Writer. Their useful responsibilities are covered by the human operator, Root Engineering Copilot, deterministic project workflows, and the workers responsible for producing and maintaining their own artifacts.

## Cost Principle

The existence of a Skill does not imply participation in every task. Worker invocation remains proportional to task complexity and risk.

Examples:

- A trivial administrative task may require only Copilot -> deterministic verification -> done.
- A small repository task may require Root -> worker + `implement-task` -> deterministic verification.
- A higher-risk task may additionally require a separate `review-change`, `quality-validation`, `security-review`, or other future approved capability run according to the work.
