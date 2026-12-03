---
id: POL-11.1
title: Data Contracts
policy_domain: 11
policy_domain_name: Data Engineering & Pipelines
status: ACTIVE
version: 1.0
effective_date: 2026-12-03
owner_roles: [data-engineer, industry-sme]
enforcement: review
enforcement_mechanism: "Data contract reviewed and agreed with consuming teams before a dataset is published; pipeline code validates its output against the contract before marking a run successful"
policy_change_history:
  - policy_change: AMD-2026-013
    date: "2026-12-03"
    change: "Initial ratification"
---

# POL-11.1: Data Contracts

## Statement (quotable)

> Every dataset, table, or topic exposed to another team is published under a
> versioned data contract — schema, field semantics, update cadence/SLA, and a
> named owner — agreed with its consumers before the first row ships. A
> pipeline validates its own output against its contract before a run is
> considered successful; a schema that silently drifts from what consumers
> were told is a defect, not a surprise they absorb.

## Rationale (the WHY — always citable alongside the statement)

The single most common data-pipeline incident is not a crashed job — it is a
healthy-looking job producing data that quietly stopped meaning what a
downstream dashboard, model, or report assumed it meant. Application code has
compilers and type systems catching interface drift at build time; data
pipelines typically do not, because the "interface" is an implicit agreement
living in someone's memory of what a column used to contain. A data contract
makes that agreement explicit, versioned, and checkable — the same move
POL-2.4 (Explicit Return Types) makes for function signatures, applied to data
instead of code.

## Compliance Examples

VIOLATION:
```text
A pipeline renames `customer_status` values from `ACTIVE`/`CHURNED` to
`active`/`churned` to "clean up" casing. Three downstream dashboards that
filter on the old values silently show zero active customers. No contract
existed to violate, so nothing caught it before a stakeholder noticed.
```

COMPLIANT:
```text
The `customers` table ships a contract: field names, types, allowed enum
values, update frequency, and an owner. The casing change is proposed against
the contract, consumers are notified, the contract version bumps, and the
pipeline's own validation step would have failed the run had the actual
output not matched the new, agreed contract.
```

## Related Policies
- POL-11.6 (Schema Evolution)
- POL-2.4 (Explicit Return Types on Exported Functions)
- POL-8.2 (Business Rules Are Documented and Cited)

## Citation Format
[POL-11.1 v1.0] "Every dataset exposed to another team is published under a versioned data contract agreed with its consumers; a pipeline validates its output against that contract before a run is considered successful."
