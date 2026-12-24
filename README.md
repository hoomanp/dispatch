# DISPATCH — LLM Routing and Inference Economics

**Experimental reference implementation for model routing, prefix-aware caching, quota isolation and workflow budgets.**

DISPATCH explores how an AI platform can select model tiers, model cost and manage resource contention. The current implementation is a local policy/economics simulator, not a deployed provider-backed inference gateway.

## Project status

| Capability | Current evidence |
|---|---|
| Prompt canonicalization and tenant-key derivation | Local code and unit tests |
| Capability-tier selection | Routing logic using supplied complexity labels |
| Quota preemption, circuit breaker and workflow budget | Local policy logic; simulated utilization |
| Inference cost | Modeled with representative, configurable pricing assumptions |
| Provider-side cache hits, response quality, actual network latency and production availability | Not established by the current evaluation |

The design seeks to provide a paved road for AI product teams while avoiding unnecessary model costs, preserving appropriate quality, and isolating resource usage. These are goals to validate, not demonstrated production guarantees.

## Architecture

```mermaid
flowchart TD
    A[Workflow and tenant context] --> B[Quota and budget policy]
    B --> C[Prompt canonicalization]
    C --> D[Routing and circuit-breaker policy]
    D --> E[Cost model and telemetry ledger]
    E -. Planned live integration .-> F[Provider-backed evaluation]
```

- `dispatch/canonicalizer.py`: three-block prompt representation (stable system/tool schema, session context and dynamic turns).
- `dispatch/quota.py`: priority and quota controls, tenant-specific routing keys.
- `dispatch/router.py`: model-tier selection and cost-accounting logic.
- `dispatch/circuit_breaker.py`: local circuit-breaker and budget exceptions.
- `dispatch/telemetry.py`: workflow cost/overhead summaries.
- `eval.py`: deterministic synthetic workflow generation and comparative model.

## Run locally

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
make test
make eval
```

The evaluation is designed to run without external model API calls. Review the actual code, dependencies and configuration before execution. See [threat model](THREAT_MODEL.md) and [decision log](DECISION_LOG.md).

## Synthetic cost model

The existing harness generates 50 ten-step workflows. Each workflow has seven steps predefined as compact and three as frontier; it does not infer complexity from measured model output. Representative inputs include a 20,000-token prefix, 2,000 dynamic input tokens and 1,000 output tokens per step. Costs use the assumed rates defined in `dispatch/router.py`, not invoices or current vendor pricing quotes.

The previous README reported the following illustrative mean costs under those assumptions. These are historical modeled results, not a fresh benchmark run.

| Policy | Modeled cost per workflow |
|---|---:|
| Uncached frontier baseline | $1.080 |
| Canonicalized prefix + sticky frontier | $0.416 |
| Full simulated policy | $0.209 |

These numbers imply an approximately 81% modeled reduction versus that baseline. They **do not establish equivalent response quality or actual cost savings**. Cache reuse is assumed after the first step, including in the mixed-tier path; real provider/model boundaries, cache TTLs, cold starts, cache accounting, task quality and retries require explicit validation.

### Evaluation limitations

- The harness reports a synthetic prefix-read ratio using its fixed prefix-token denominator; this is not a provider-reported cache hit ratio or necessarily the share of all input tokens.
- The previous comparison's baseline availability value (42%) is hard-coded in `eval.py`, not measured against an equivalent load test. Treat it as invalid for empirical comparison.
- Tier-0 admission and Tier-2 preemption are simulated at a supplied utilization threshold. They are not a production SLA or proof of concurrent provider capacity.
- The reported percentile is calculated over per-workflow maxima of local gateway overhead; it excludes upstream provider/network latency. Do not interpret it as request-level end-to-end p99.
- Dynamic provider failover, secure multi-tenant deployment and routing-quality preservation have not been established by this cost simulator.
- Any sample budget or price is illustrative. Real total cost includes platform operations, security, observability, integration, provider fees and usage patterns. No blanket self-hosting or managed-endpoint cost recommendation is made.

## Next evaluation milestones

1. Replace the hard-coded availability baseline with measured results in equivalent, controlled simulations.
2. Define separate prefix-read and all-input-token ratios; track cache state per model/provider/tenant.
3. Build a provider-backed evaluation with a public or synthetic answer-evaluable workload, defined success criteria and fixed/adaptive baselines.
4. Report cost per successful task, quality pass rate, cache statistics, latency and retries with raw artifacts, commit SHA, sample count, test conditions and dated pricing.
5. Validate quota contention, tenant isolation, cancellation, failure recovery and budget admission using representative concurrent workloads. No confidential or employer data in examples.

## Maintainer

[Hooman Parta](https://hooman.one) — Enterprise AI & Engineering Executive; former Microsoft and Nuance engineering leader. This repository is independent experimental work, distinct from historical production platform leadership.

Companion: [Autonomy Boundary Framework](https://github.com/hoomanp/autonomy-boundary), a reference implementation for agent-action authorization and decision evidence.
