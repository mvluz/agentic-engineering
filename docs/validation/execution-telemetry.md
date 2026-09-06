# Codex Execution Telemetry Validation

## Environment

- Codex CLI `0.150.1`;
- Windows 11 x86_64;
- 2026-08-30;
- native `codex exec --json` with collaboration in a disposable non-Git laboratory.

## Result

Four distinct Agent Runs completed: Root/Copilot, Lead, Specialist A, and Specialist B. The runtime exposed identities, parent relationships, actual model and reasoning metadata, completion records, and final cumulative token counters for each run.

| Finding | Result |
| --- | --- |
| Per-Agent-Run measurement | PASS |
| Parent / child relationship reconstruction | PASS |
| Child usage excluded from parent total | PASS |
| Reclassification measured as distinct runs | PASS |
| Workflow Execution aggregation | PASS |
| Telemetry quality | `FULL` |

## Accounting Evidence

The tested Workflow Execution total was `208,701` tokens: `56,772 + 95,563 + 18,715 + 37,651`. The valid rule was to sum the final cumulative total once for each distinct run. Summing intermediate token events would double count, and adding cached-input or reasoning-output fields separately would be incorrect because they are already represented in observed totals.

## Inference-Cycle and RTK Observation

In simple direct Codex repository-inspection trials, runtime evidence showed the following approximate total usage and inference-cycle counts:

| Configuration | Total tokens | Inference cycles |
| --- | ---: | ---: |
| RTK disabled | ~237k | 7 |
| RTK disabled | ~258k | 8 |
| RTK `0.48.0` enabled | ~648k | 14 |

The RTK-enabled trial used substantially more total tokens and inference cycles than the comparable RTK-disabled trials. This does not prove RTK is generally harmful: the trials do not establish performance for every workload. Current evidence is insufficient for global RTK adoption. Reconsider it only with targeted validation for workloads dominated by verbose build, test, or log output.

## Limitations

Parent relationships and detailed token records came from local rollout/session JSONL, an internal version-sensitive runtime format. A future collector must check the current Codex version and fail visibly when expected fields or semantics change.

## Conclusion

`THIN_TOOLING_RECOMMENDED`

The runtime provides the required measurements; deterministic extraction and deduplication remain implementation work.
