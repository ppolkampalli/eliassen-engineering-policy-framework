---
id: POL-11.8
title: Cost-Aware Pipeline Design
policy_domain: 11
policy_domain_name: Data Engineering & Pipelines
status: ACTIVE
version: 1.0
effective_date: 2026-12-03
owner_roles: [data-engineer, finops]
enforcement: review
enforcement_mechanism: "A new pipeline or a change materially altering its compute/storage pattern states an expected cost budget in review, per POL-9.3's cost-impact-assessment mechanism"
policy_change_history:
  - policy_change: AMD-2026-013
    date: "2026-12-03"
    change: "Initial ratification"
---

# POL-11.8: Cost-Aware Pipeline Design

## Statement (quotable)

> Pipelines are designed for cost from the start: partitioned or clustered
> storage over full-table scans, incremental processing over full reprocessing
> by default, and a stated compute/query budget. A pipeline design or change
> that materially alters its cost profile is reviewed like any other
> cost-material change (POL-9.3) — before it ships, not after the invoice.

## Rationale (the WHY — always citable alongside the statement)

Data pipelines are uniquely easy to make expensive by accident: a query
missing a partition filter can scan the entire history of a table instead of
one day's worth, and nothing about that mistake looks different in code review
from a correct, cheap query — the cost only shows up on a bill, weeks later,
with no obvious owner. POL-9.3 already requires cost-material changes to carry
an estimate before merge; this policy says the same obligation applies to
pipeline design decisions (partitioning, incremental vs. full reprocessing,
compute tier) that are otherwise invisible to a reviewer who isn't specifically
looking for them.

## Compliance Examples

VIOLATION:
```text
A job that used to process only yesterday's partition is "simplified" to
`SELECT * FROM events` and filter in application code. It now scans the
entire multi-year events table on every run. The change passes code review —
nothing about it looks wrong without knowing the table's partitioning scheme —
and the monthly compute bill triples.
```

COMPLIANT:
```text
The same change is flagged in review: does this alter the query's scan
pattern? The reviewer (or FinOps, for a large-enough table) requires the
partition filter be preserved or an explicit cost estimate attached, per
POL-9.3 — the same gate a new paid API or storage-heavy design already goes
through.
```

## Related Policies
- POL-9.3 (Cost Impact Assessment)
- POL-11.2 (Idempotency and Replayability)
- POL-4.6 (Resilience Patterns)

## Citation Format
[POL-11.8 v1.0] "Pipelines are partitioned/incremental by default with a stated compute budget, reviewed like any other cost-material change (POL-9.3)."
