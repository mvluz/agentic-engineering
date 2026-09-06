# Engineering Responsibility Catalog

This document maps enduring engineering responsibilities to the active V1 capability model. It does not define runtime actors.

## Product and Control

### Human Operator

The Human Operator is the final authority for product goals, priorities, scope, business expectations, material decisions, and final engineering validation.

### Root Engineering Copilot

The Root Engineering Copilot is the single orchestration authority. It provides product coordination, selects and configures isolated worker runs, routes minimum context, consolidates evidence, persists operational state, and escalates Human decisions. Its responsibilities are defined in [governance/copilot.md](copilot.md).

## Engineering Capabilities

### Technical Planning

`technical-planning` produces Technical Specifications, Implementation Plans, architecture impact analysis, contracts, dependencies, technical risks, validation strategy, and repository-bounded Atomic Tasks from approved requirements.

### Implementation

`implement-task` implements and deterministically validates one Atomic Task in one repository. Repository and task context provide practical specialization and durable repository memory remains close to that repository.

### Consistency and Convergence

`consistency-check` independently evaluates planning coherence before implementation. `convergence-check` evaluates meaningful planned work-item or Feature completion in a fresh isolated context under the lifecycle rules; neither capability creates a permanent runtime actor.

### Independent Review and Quality Validation

`review-change` evaluates implementation evidence for correctness, maintainability, regressions, unnecessary complexity, repository-rule violations, and missing validation. `quality-validation` is on-demand and evaluates acceptance coverage, evidence, relevant edge cases, and the need for additional automated or Human validation.

### Security Evaluation

`security-review` is on-demand for meaningful security impact, including authentication, authorization, public exposure, file uploads, secrets, infrastructure, sensitive data, permissions, and security-critical endpoints.

## Repository and Task Specialization

Frontend, backend, mobile, platform, CMS, database, UX/UI, and similar engineering concerns are repository- or task-specific context. They do not automatically create permanent framework components. An approved future Skill may package a demonstrated reusable capability without changing this boundary.

## Core Rule

Responsibilities != Skills != workers != workflow steps

A responsibility identifies work that may be needed. The Root selects the applicable Skill; an isolated worker executes it; governance and repository artifacts provide the applicable authority and durable knowledge.
