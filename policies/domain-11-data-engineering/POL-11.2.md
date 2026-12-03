---
id: POL-11.2
title: Idempotency and Replayability
policy_domain: 11
policy_domain_name: Data Engineering & Pipelines
status: ACTIVE
version: 1.0
effective_date: 2026-12-03
owner_roles: [data-engineer]
enforcement: automated
enforcement_mechanism: "A rerun-equivalence test runs the pipeline twice over the same input window and asserts identical output state; CI fails a pipeline with no such test"
policy_change_history:
  - policy_change: AMD-2026-013
    date: "2026-12-03"
    change: "Initial ratification"
---

# POL-11.2: Idempotency and Replayability

## Statement (quotable)

> Every pipeline or job is idempotent and safely replayable: running it again
> for the same input window — because it failed partway, because an upstream
> correction landed, or because an operator asked for a backfill — produces
> the same output state as the first run, never duplicate, doubled, or
> corrupted records. "We can't rerun that job" is treated as a defect in the
> job, not a fact about the data.

## Rationale (the WHY — always citable alongside the statement)

Pipelines fail partway through more often than any other kind of production
code, because they depend on external systems (APIs, upstream tables, object
stores) that application code mostly doesn't touch mid-request. A pipeline
that appends on every run instead of upserting by a stable key turns every
retry, backfill, or late-arriving-data correction into a data-corruption
event. This is the data-engineering equivalent of POL-3.1's guardrail against
fixing symptoms instead of root causes: the fix for "the backfill duplicated
records" is never "add a dedup step after the fact" as a permanent crutch — it
is making the job itself safe to rerun.

## Compliance Examples

VIOLATION:
```text
A daily job appends `INSERT INTO orders SELECT * FROM staging`. It fails at
80% completion due to a transient network error. On rerun, it reprocesses the
whole day — orders already inserted are now duplicated, and every downstream
revenue report is wrong until someone notices and manually dedupes.
```

COMPLIANT:
```text
The same job performs `MERGE INTO orders ... ON order_id` (or deletes-then-
inserts the exact partition being processed) keyed on a stable identifier.
Rerunning after a partial failure, or deliberately replaying last Tuesday for
a backfill, produces exactly the same `orders` table state either way —
verified by the rerun-equivalence test that runs in CI.
```

## Related Policies
- POL-11.4 (Lineage and Observability)
- POL-4.6 (Resilience Patterns)
- POL-3.1 (Test-First Development)

## Citation Format
[POL-11.2 v1.0] "Every pipeline is idempotent and safely replayable: rerunning it for the same input window produces the same output state, never duplicate or corrupted records."
