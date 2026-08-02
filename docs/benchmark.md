# Reproducible benchmark contract

[简体中文](benchmark.zh-CN.md) · [Back to README](../README.md)

Misceo does not claim a universal savings percentage. A public result is valid
only when its task set, configuration summary, raw outcomes, and pricing
snapshot are published together.

## Required policies

Every comparison runs the same versioned tasks across:

1. `strong-only`
2. `cheap-only`
3. `cheap-first + structural gate`
4. `cheap-first + judge`

All four policies should run in one time window under comparable provider load.

## Required metrics

| Metric | Definition |
|---|---|
| Task success | Fraction passing each task's predeclared objective validator. |
| Quality loss | Success-rate percentage-point difference from `strong-only`. |
| Cost | Reported usage priced from the recorded provider snapshot. |
| Latency | Median and p95 end-to-end wall time for scored tasks. |
| Escalation rate | Fraction whose attempted and serving backends differ. |
| Judge false positive | `cheap-only` passed, but an actual judge decision escalated it. |
| Judge false negative | `cheap-only` failed, but an actual judge decision accepted it. |
| Handoff retention | Fraction passing continuity checks with an observed backend change. |

Judge error rates use the cheap-only run as a cross-run oracle. Provider
sampling can change that oracle, so raw outcomes must remain available.

## Reproducibility metadata

A report must record:

- Misceo version;
- immutable task-set identifier and hash;
- models and provider endpoint types;
- safe configuration summary and routing modes;
- model maps and actual upstream model identifiers when available;
- runtime platform, region, and run time;
- price source, currency, units, and effective date;
- raw replies or objective validator outputs with secrets removed.

Missing provider usage or pricing must produce an unavailable cost value. It
must not be replaced with an undocumented estimate.

## Task design

Each task needs an objective validator declared before execution. Deterministic
checks can cover exact answers, structured output, tool-call shape, and context
retention.

Broader coding claims require executable validators and a versioned task suite.
Loose keyword checks are insufficient for general capability claims.

Handoff tasks must verify both retained content and an observed backend change.
Otherwise they measure recall without proving that a handoff happened.

## Publication rule

Every result must be described as applying to its task set, models, providers,
prices, region, and run time. It is not a universal quality or savings promise.

This repository currently publishes the methodology only. A result will be
added when the corresponding versioned tasks and sanitized raw report can be
released together.
