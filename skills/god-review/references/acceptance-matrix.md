# Acceptance Matrix

Select dimensions based on the change. Functional behavior and failure behavior are the default minimum; every other dimension must be justified by risk or product impact.

| Dimension | Questions | Typical Evidence |
| --- | --- | --- |
| Functional | Do all specified success paths behave as required? | Behavioral tests, API/CLI output, UAT |
| Failure and recovery | Are pending, failure, retry, cancellation, and recovery observable and usable? | Error-path tests, UI inspection, fault injection |
| Compatibility | Can supported old/new clients, schemas, configs, or saved state interoperate? | Compatibility fixtures, contract tests, version matrix |
| Data and migration | Are data integrity, idempotency, backfill, rollback, and partial failure controlled? | Migration dry run, invariant queries, rollback rehearsal |
| Security and privacy | Are identity, authorization, tenant boundaries, input validation, secrets, and disclosure safe? | Threat-focused review, negative tests, security tooling |
| UI and accessibility | Is the actual user flow responsive, non-overlapping, keyboard/screen-reader usable, and clear in all states? | Browser/device screenshots, accessibility audit, manual flow |
| Performance | Does the change stay within relevant latency, throughput, memory, bundle, or render budgets? | Benchmarks, profiles, before/after measurements |
| Operations | Can operators observe, diagnose, and recover the behavior? | Logs, metrics, traces, alerts, runbook exercise |
| Rollout and rollback | Can the change be released, gated, monitored, and reversed safely? | Staged rollout plan, feature gate, rollback command |

## Review Rules

- Mark a dimension not applicable only with a concrete reason.
- Prefer evidence from the real boundary over internal state assertions.
- Distinguish checks run now from checks deferred to CI, staging, a device, or a human.
- A passing automated suite does not replace applicable visual, operational, migration, or UAT evidence.
- Block release when a required dimension has no trustworthy evidence and the risk cannot be accepted explicitly.
