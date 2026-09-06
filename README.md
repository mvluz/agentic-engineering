# Agentic Engineering

Agentic Engineering is a governance framework for cost-aware, Human-controlled software engineering with Codex.

## Operating Model

Human -> Root Copilot -> ephemeral isolated worker + explicitly selected Skill

The Root is the single orchestration authority. Skills provide focused processes; workers execute in isolated contexts and do not delegate. Repository artifacts preserve durable technical memory, while GitHub Issues / Projects hold operational work state when applicable.

## Core Approach

- Use the smallest reliable process: direct execution, existing planned work, or Spec-Driven work when complexity justifies it.
- Preserve clear intent, scope, acceptance expectations, deterministic validation, and explicit Human approval for material decisions.
- Transfer evidence and artifact references, never private worker reasoning or conversation history.
- Keep context, model capability, retries, and output proportional to the work.
- Use authenticated capabilities without exposing credentials.

Start with [the Root operating map](AGENTS.md). Current framework rules live in [governance](governance/); native repository-local process Skills live under `.agents/skills/`.

## License

GNU Affero General Public License v3.0
