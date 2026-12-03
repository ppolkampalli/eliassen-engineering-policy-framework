---
id: POL-11.7
title: Retention and Right-to-Delete
policy_domain: 11
policy_domain_name: Data Engineering & Pipelines
status: ACTIVE
version: 1.0
effective_date: 2026-12-03
owner_roles: [data-governance, security]
enforcement: review
enforcement_mechanism: "Every dataset's contract names a retention period; a deletion/anonymization request is tracked against the lineage graph (POL-11.4) until every derived/downstream copy confirms completion"
policy_change_history:
  - policy_change: AMD-2026-013
    date: "2026-12-03"
    change: "Initial ratification"
---

# POL-11.7: Retention and Right-to-Delete

## Statement (quotable)

> Every dataset has a documented retention schedule stated in its contract.
> A deletion or anonymization request (regulatory right-to-delete, contract
> expiry, or internal policy) is honored across every derived and downstream
> copy reachable via the dataset's lineage — not only the source table — within
> the applicable regulatory window, and the completion is itself recorded.

## Rationale (the WHY — always citable alongside the statement)

A "delete the user's data" request that only touches the source table and
ignores the backup that was copied into a warehouse, the extract that feeds a
BI tool, and the feature store built from it is not compliance — it is the
appearance of compliance, which is a worse position to be in during an audit
than having never claimed it. This is why POL-11.4 (Lineage) is a precondition
here: a deletion request can only be verifiably completed across "every
downstream copy" if downstream copies are enumerable in the first place.

## Compliance Examples

VIOLATION:
```text
A GDPR deletion request is honored by deleting the row from the production
`users` table. The nightly warehouse sync had already copied that row into
three downstream marts and a training dataset six weeks earlier; none of them
are touched.
```

COMPLIANT:
```text
The request is logged against the user's lineage trace, which lists every
dataset that ever ingested their row. Each is deleted or anonymized per its
own contract's method, and the request is closed only once every listed copy
confirms completion — the same evidence-not-assertion standard POL-10.2
applies to agent work, applied to compliance.
```

## Related Policies
- POL-11.4 (Lineage and Observability)
- POL-8.3 (Regulatory Mapping)
- POL-5.6 (Encryption Standards)

## Citation Format
[POL-11.7 v1.0] "Every dataset has a documented retention schedule; deletion/anonymization requests propagate to all derived and downstream copies."
