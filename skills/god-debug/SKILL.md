---
name: god-debug
description: Diagnose and fix a bug or regression through a reproducible red signal, minimized case, falsifiable hypotheses, controlled instrumentation, and regression evidence. Use when software is broken, failing, flaky, slow, or behaving unexpectedly and the root cause is not already proven. Do not use for a known mechanical correction whose cause and verification are already clear.
---

# God Debug

Refuse to guess before building a feedback loop that can catch the user's actual symptom.

## Establish One Red Command

Create the fastest reliable, agent-runnable signal available: a targeted test, CLI command, request script, browser check, trace replay, differential run, or small harness.

The command must:

- exercise the real failing path;
- detect the user's exact symptom;
- fail before the fix and be capable of passing after it;
- be deterministic enough to support diagnosis;
- complete quickly enough to run repeatedly.

Run it and record the invocation and output. If no such signal can be built, stop and request the missing environment access, logs, trace, fixture, or human reproduction step. Do not proceed to a root-cause claim.

## Reproduce and Minimize

Confirm the signal fails for the reported reason. Remove inputs, steps, configuration, callers, and timing variance one at a time while preserving the failure. Keep every remaining element load-bearing.

For flaky failures, first raise and measure the reproduction rate. A repeatable probabilistic signal is more useful than an occasional anecdote.

## Form Falsifiable Hypotheses

List three to five ranked hypotheses. For each, state:

- the proposed mechanism;
- the observation it predicts;
- the smallest experiment that would disprove it.

Do not edit production behavior while forming hypotheses.

## Test One Variable at a Time

Instrument the narrowest boundary that distinguishes the leading hypotheses. Tag temporary diagnostics consistently so they can be found and removed. Run the red command after each single-variable experiment and update the ranking from evidence.

Do not keep adding logs without retiring hypotheses. Do not accept correlation as a root cause until the predicted mechanism is observed.

## Lock the Regression and Fix

Place the regression check at the highest public seam that naturally reproduces the bug. If no suitable seam exists, record that architectural limitation explicitly.

1. Watch the regression check fail.
2. Apply the smallest fix that removes the proven mechanism.
3. Watch the regression check pass.
4. Re-run the original, unminimized reproduction.
5. Run the targeted surrounding checks required by repository rules.

## Clean Up and Report

Remove all temporary instrumentation and throwaway artifacts. Report the root cause as a causal chain, the evidence that falsified alternatives, the fix, the regression coverage, the commands run, and any remaining uncertainty.

Hand the completed diff to `$god-review`.
