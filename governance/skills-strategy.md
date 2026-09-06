# Skills Strategy

This document defines the approved v1 use of native repository-local Codex Skills in Agentic Engineering.

## Core Model

Human -> Root Copilot -> ephemeral isolated worker + explicitly selected Skill

The Root selects the minimum required process capability and directly dispatches the worker. Skills define reusable process, not authority, persona, memory, operational state, or authenticated external capability. Workers are isolated and cannot delegate.

## Native and Explicit

Framework Skills live in the native repository-local discovery structure: `.agents/skills/<skill-name>/`. Each has a `SKILL.md`; native `agents/openai.yaml` policy disables implicit invocation. The Root explicitly selects the required Skill, so broad Skill discovery is not a worker instruction and non-selected Skills are not preloaded.

## Just-in-Time Procedure Loading

The selected Skill begins with its objective, target repository, approved scope, acceptance criteria, relevant artifact references, and minimal constraints. It retrieves governance, repository documentation, and supporting evidence only when a current decision requires them. Use targeted sections and references rather than copying large artifacts or rereading unchanged material.

Skills may reference authoritative governance and repository documentation, but do not replace them. The Root, repository `AGENTS.md`, durable documentation, Specifications, Plans, contracts, source code, tests, and evidence remain authoritative according to their ownership.

## Boundaries

Skills do not store current tasks, progress, blockers, GitHub state, token usage, Feature state, credentials, or secrets. GitHub Issues / Projects hold operational work state; repository artifacts hold durable technical knowledge; authenticated MCP or native capabilities provide external access. Preserve: Secure capability, never credentials.

Product repositories do not require Skills by default. Repository-specific procedures should normally use local `AGENTS.md` and durable documentation. Additional Skills require demonstrated reusable value and must remain focused, explicit, and evidence-driven.

## Relationship With Existing Governance

Skills Strategy remains consistent with [context and artifact strategy](context-artifact-strategy.md), [agent contracts](agent-contracts.md), [repository strategy](repository-agent-strategy.md), [tooling strategy](tooling-strategy.md), and [execution budget](execution-budget.md). Those documents retain their detailed policies.
