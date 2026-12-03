---
id: POL-11.4
title: Lineage and Observability
policy_domain: 11
policy_domain_name: Data Engineering & Pipelines
status: ACTIVE
version: 1.0
effective_date: 2026-12-03
owner_roles: [data-engineer, devops]
enforcement: automated
enforcement_mechanism: "Pipeline orchestration emits structured run metadata (inputs, outputs, row counts, duration, check results) to a queryable lineage store; a dataset with no traceable upstream source fails review"
policy_change_history:
  - policy_change: AMD-2026-013
    date: "2026-12-03"
    change: "Initial ratification"
---

# POL-11.4: Lineage and Observability

## Statement (quotable)

> Every dataset's lineage — the chain of sources, transformations, and jobs
> that produced it — is tracked and queryable from any table back to its
> origin. Every pipeline run emits structured metrics and logs (inputs,
> outputs, row counts, duration, which quality checks passed or failed)
> sufficient to answer "what changed, and why did this number move" without
> manually reading job code or guessing.

## Rationale (the WHY — always citable alongside the statement)

When a number in a dashboard looks wrong, the first question is always "where
did this come from" — and in an unobserved pipeline, answering it means
reading orchestration code, guessing at execution order, and hoping someone
remembers which of six jobs touches that table. This is POL-6.4's comments-
explain-WHY principle and POL-9.1's infrastructure-as-code principle both
applied to data flow: the lineage graph is the data equivalent of a stack
trace, and it is also the precondition for POL-11.7's right-to-delete —
honoring a deletion request across "all downstream copies" is impossible if
nobody can enumerate what the downstream copies are.

## Compliance Examples

VIOLATION:
```text
A revenue number drops 15% overnight. Investigating requires three engineers,
each reading a different pipeline's source code, to reconstruct that table A
feeds table B feeds the dashboard — two days later they find a silent filter
change in a job nobody remembered existed.
```

COMPLIANT:
```text
The lineage store answers "what feeds the revenue dashboard" in one query:
source → staging → fact_revenue → dashboard, with the job, owner, and last-run
timestamp at each hop. Combined with per-run metrics, the regression is traced
to a specific run's row-count anomaly within minutes, not days.
```

## Related Policies
- POL-11.7 (Retention and Right-to-Delete)
- POL-9.1 (Infrastructure as Code)
- POL-6.4 (Comments Explain WHY)

## Citation Format
[POL-11.4 v1.0] "Every dataset's lineage from source to consumption is tracked and queryable; every pipeline run emits metrics sufficient to answer what changed, and why."
