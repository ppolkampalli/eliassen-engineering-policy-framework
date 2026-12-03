---
id: POL-11.3
title: Data Quality Gates
policy_domain: 11
policy_domain_name: Data Engineering & Pipelines
status: ACTIVE
version: 1.0
effective_date: 2026-12-03
owner_roles: [data-engineer, quality]
enforcement: automated
enforcement_mechanism: "Automated schema/null/range/freshness/volume checks run as a pipeline stage; a failing check halts publication to downstream consumers with no override path, mirroring POL-6.2"
policy_change_history:
  - policy_change: AMD-2026-013
    date: "2026-12-03"
    change: "Initial ratification"
---

# POL-11.3: Data Quality Gates

## Statement (quotable)

> Automated data-quality checks — schema conformance, null/range constraints,
> freshness, and volume/row-count sanity — run on every pipeline execution and
> block that run's output from reaching downstream consumers when a check
> fails. There is no override path for a data-quality gate, for the same
> reason POL-6.2 allows none for a code-quality gate: a gate anyone can bypass
> under deadline pressure stops being a gate.

## Rationale (the WHY — always citable alongside the statement)

Bad data is worse than no data, because no data fails loudly and bad data
fails quietly — a dashboard still renders, a model still predicts, a report
still generates, all confidently wrong. Data teams without automated quality
gates discover corruption from a downstream analyst noticing an impossible
number, days or weeks after it shipped, by which point the bad data has
already been joined, aggregated, and built upon elsewhere. POL-6.2's core
insight — a gate with an override path is not a gate — applies identically
here: "just this once, ship it and fix it tomorrow" is how every real-world
bad-data incident begins.

## Compliance Examples

VIOLATION:
```text
An upstream API silently starts returning `null` for 40% of a required
field. The pipeline loads it anyway — no check existed — and a sales
dashboard shows a plausible-looking but wrong regional breakdown for two
weeks before anyone compares it against the source system by hand.
```

COMPLIANT:
```text
The pipeline's publish stage runs: schema check (does the output match the
POL-11.1 contract?), null-rate check (is the required field's null rate within
its historical band?), freshness check (did data arrive within the SLA
window?), volume check (is row count within N standard deviations of the
trailing average?). The 40% null spike fails the gate; the run is marked
failed and nothing downstream sees it until a human or a corrected upstream
run clears the check.
```

## Related Policies
- POL-6.2 (Quality Gates Are Inviolable)
- POL-11.1 (Data Contracts)
- POL-3.5 (No Skipped or Hollow Tests)

## Citation Format
[POL-11.3 v1.0] "Automated data-quality checks run on every pipeline execution and block publication downstream on failure — no override path, mirroring POL-6.2."
