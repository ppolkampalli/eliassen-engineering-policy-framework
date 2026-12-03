---
id: POL-11.6
title: Schema Evolution
policy_domain: 11
policy_domain_name: Data Engineering & Pipelines
status: ACTIVE
version: 1.0
effective_date: 2026-12-03
owner_roles: [data-engineer, architect]
enforcement: review
enforcement_mechanism: "A breaking schema change is flagged in review against the dataset's contract; merge requires a documented consumer notice period and an expand-migrate-contract plan"
policy_change_history:
  - policy_change: AMD-2026-013
    date: "2026-12-03"
    change: "Initial ratification"
---

# POL-11.6: Schema Evolution

## Statement (quotable)

> Schema changes to a published dataset are additive and backward-compatible
> by default (new nullable column, new optional field). A breaking change —
> rename, type change, removal, semantic change of an existing field — follows
> expand-migrate-contract: the new shape ships alongside the old, consumers
> are given a documented notice period to migrate, and the old shape is
> removed only after that window closes.

## Rationale (the WHY — always citable alongside the statement)

POL-9.2 (Deployment Safety) already requires destructive database migrations
to expand-migrate-contract rather than drop-and-recreate; this policy is the
same discipline applied to the schema of data in flight between teams, where
the "database" migrating is effectively every downstream consumer's own code
and dashboards at once, usually with no coordination mechanism forcing them to
notice. A breaking change made "because it's cleaner" without a notice period
is privatizing a convenience for the producer by externalizing an outage onto
every consumer.

## Compliance Examples

VIOLATION:
```text
A pipeline team renames `order_total` to `total_amount` in one deploy because
the old name was "always confusing." Every downstream dashboard and the ML
pricing model that reference `order_total` break simultaneously with no
warning.
```

COMPLIANT:
```text
The team adds `total_amount` alongside the existing `order_total` (expand),
announces a 30-day deprecation window to every consumer named in the data
contract (migrate), and removes `order_total` only after the window closes
and no consumer still reads it (contract) — the same three-phase shape POL-9.2
already mandates for database migrations.
```

## Related Policies
- POL-9.2 (Deployment Safety)
- POL-11.1 (Data Contracts)
- POL-4.5 (ADR Requirement)

## Citation Format
[POL-11.6 v1.0] "Schema changes are additive by default; breaking changes follow expand-migrate-contract with a documented consumer notice period."
