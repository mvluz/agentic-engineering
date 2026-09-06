# Execution Telemetry and Token-Based Cost Accounting

This policy defines how Agentic Engineering measures token consumption, inference cycles, and engineering efficiency. It does not represent subscription cost or cash charged by OpenAI, and it does not define telemetry implementation.

## Core Principle

The system measures useful engineering outcome per token and per inference cycle, without optimizing for low usage at the expense of correctness, evidence, security, or required validation.

Token cost depends on more than context size. Repeated inference over a growing context can materially increase total usage even when much of that context is cached.

## Accounting Levels

### Workflow Execution

A Workflow Execution is the complete execution initiated for an approved unit of work. It is the primary economic unit.

Conceptually:

Copilot -> planning worker when required -> implementation worker -> validation or review worker when required -> correction worker when required -> Copilot

### Agent Run

An Agent Run is one distinct independent isolated execution within a Workflow Execution. Retries, corrections, and repeated reviews are separate runs when runtime evidence identifies them as such.

Continuation rollout files, intermediate events, and repeated cumulative-usage records do not create new Agent Runs. Run identity must come from deterministic runtime evidence when available.

### Inference Cycle

An inference cycle is one model-call cycle attributable to an Agent Run. It is distinct from an Agent Run: one run may contain multiple cycles as it processes context, tool results, and follow-up work.

Inference cycles are important because a growing cached context can be reprocessed across many cycles. Cycle count must be interpreted with input, cached input, output, retries, task complexity, and context growth; it is not an independent quality or failure metric.

## Per-Run Measurements

When runtime evidence exposes them, each Agent Run records:

- execution and run identifiers;
- workflow, requirement, Feature, direct work item, or Atomic Task when applicable;
- worker capability and Skill;
- execution class, model, and reasoning effort;
- start time, finish time, duration, status, and retry relationship;
- inference-cycle count and measurement classification;
- cumulative input tokens;
- cached input tokens;
- non-cached input tokens;
- output tokens;
- reasoning tokens when exposed;
- final cumulative total tokens;
- API-Equivalent Reference Cost in USD and BRL when calculated.

Telemetry contains operational usage data, not private reasoning or complete conversation content.

## Inference-Cycle Measurement Rule

Prefer explicit runtime model-call records. When those are unavailable, count distinct attributable cumulative token-usage events that deterministically demonstrate a new inference cycle for the same Agent Run.

Classify the resulting count as:

- `MEASURED`: explicit model-call evidence, or unambiguous attributable cumulative usage events;
- `APPROXIMATE`: available evidence strongly supports a count but cannot distinguish every event unambiguously;
- `NOT_MEASURABLE`: runtime evidence cannot safely establish a count.

Do not invent exact model-call counts from ambiguous logs. `NOT_MEASURABLE` is preferable to false precision.

## Token Accounting

Token counts come from measurable runtime evidence whenever available. Workers must not estimate or self-report consumption.

For one distinct Agent Run:

`non_cached_input_tokens = cumulative_input_tokens - cached_input_tokens`

`run_total_tokens = final cumulative total token count reported for that run`

Reasoning tokens are preserved separately when exposed. They must not be added to `run_total_tokens` unless the current runtime explicitly defines total tokens as excluding them.

For a Workflow Execution:

`workflow_total_tokens = sum(final cumulative total tokens of each distinct Agent Run exactly once)`

Do not:

- count continuation rollout files as new Agent Runs;
- sum cumulative token events as if each were a separate total;
- add cached input tokens separately to cumulative input or total tokens;
- add reasoning tokens again when already represented by the runtime total.

Input, cached input, non-cached input, output, and reasoning are analysis dimensions. They are not independently additive unless the runtime explicitly defines compatible, non-overlapping fields.

## Reference Cost

API-Equivalent Reference Cost uses the pricing semantics and documented pricing snapshot applicable to the selected model:

`non-cached input tokens * standard input price`

`+ cached input tokens * cached input price`

`+ output tokens * output price`

Reasoning-token billing follows the current model's published pricing semantics and must not be assumed to be an additional line item. Historical calculations retain their pricing snapshot. BRL reference cost preserves USD cost, exchange rate, source, date, and calculated BRL amount.

## Telemetry Quality

### FULL

Per-run token data and deterministic run identity are available. Inference-cycle measurement may still be `NOT_MEASURABLE` when the runtime does not expose it safely.

### PARTIAL

Some per-run or component data is available, but complete attribution is not.

### EXECUTION_ONLY

Only a measured Workflow Execution total is available. This is preferable to fabricated breakdowns.

## Required Telemetry Output

When measurable, a run or workflow report includes:

- Agent Runs;
- inference cycles and their measurement classification;
- input, cached input, non-cached input, output, reasoning, and total tokens;
- duration;
- retries;
- model and reasoning effort;
- execution or Workflow Execution totals.

The physical report format remains intentionally undefined.

## Efficiency Interpretation

High cached-input percentage is not automatically bad. Cached input can reduce marginal pricing, but repeatedly reprocessing a growing cached context across many inference cycles can still dominate aggregate usage.

Likewise, fewer tokens in individual tool outputs do not guarantee lower Workflow Execution usage when those outputs cause extra model turns, rereads, retries, or context growth. Interpret cycles together with context growth, output, retries, task complexity, and outcome quality.

For workflow analysis, the Root may record one or more evidence-based diagnostic labels:

- `TOO_MANY_AGENT_RUNS`;
- `EXCESSIVE_INFERENCE_CYCLES`;
- `CONTEXT_GROWTH`;
- `LARGE_TOOL_OUTPUTS`;
- `EXCESSIVE_REREADS`;
- `RETRIES`;
- `INDETERMINATE`.

These labels are diagnostic, not automatic failure conditions or budget thresholds.

## Retry, Rework, and Cumulative Analysis

Retries and correction loops remain visible as separate Agent Runs when measurable. Telemetry should support analysis by workflow, Feature, task, direct work item, worker capability, Skill, execution class, model, reasoning effort, duration, retry and rework rate, token dimensions, inference cycles, and reference cost.

The purpose is to identify whether cost is dominated by planning, implementation, repeated evaluation, unnecessary worker participation, context growth, inference cycles, tool output, rereads, or rework. A reliable execution total is more valuable than artificial attribution.

## Relationship With Model Routing

Execution Telemetry provides evidence for [governance/model-routing.md](model-routing.md):

Model Routing -> Execution -> Telemetry -> Cost and Quality Analysis -> Governance Improvement

Routing changes must be based on accumulated evidence rather than isolated impressions.

## Measurement Responsibility

Token and inference-cycle accounting must be deterministic whenever possible:

Codex Runtime -> usage and model-call evidence -> deterministic collector -> execution ledger -> reports

Workers do not spend reasoning effort calculating their own usage. The Root may read, summarize, and present measured telemetry, but must not invent token, cost, or cycle values.

## Implementation Status

This document defines what is measured and why, not collection commands, storage, schemas, scripts, or automatic enforcement. Current runtime evidence and version-sensitive limitations are recorded in [docs/validation/execution-telemetry.md](../docs/validation/execution-telemetry.md).
