---
id: POL-11.5
title: Sensitive Data Classification
policy_domain: 11
policy_domain_name: Data Engineering & Pipelines
status: ACTIVE
version: 1.0
effective_date: 2026-12-03
owner_roles: [security, data-governance]
enforcement: review
enforcement_mechanism: "Every new field in a published dataset is classified in the data contract (public/internal/confidential/restricted, with PII/PHI/PCI flags) at review time; restricted fields without encryption or masking fail review"
policy_change_history:
  - policy_change: AMD-2026-013
    date: "2026-12-03"
    change: "Initial ratification"
---

# POL-11.5: Sensitive Data Classification

## Statement (quotable)

> Every field in every dataset is classified at ingestion — public, internal,
> confidential, or restricted, with PII/PHI/PCI flagged explicitly — and the
> classification travels with the field through every downstream copy.
> Restricted and PII fields are encrypted at rest (POL-5.6), masked or
> tokenized in non-production environments, and access-logged; "we'll classify
> it later" leaves a field as unclassified-and-therefore-restricted by
> default, never as implicitly safe.

## Rationale (the WHY — always citable alongside the statement)

POL-5.6 (Encryption Standards) already governs how sensitive data is
protected once you know it is sensitive — the gap this policy closes is
upstream of that: data pipelines routinely copy production data into staging,
analytics sandboxes, and local developer environments without anyone having
first decided which fields were sensitive in the first place. A classification
done once, at the point data enters the pipeline, is the single control point
that makes every downstream protection (encryption, masking, access logging)
possible to apply consistently instead of ad hoc per copy.

## Compliance Examples

VIOLATION:
```text
A pipeline copies the production `customers` table — including raw SSNs and
dates of birth — into an analytics sandbox so a data scientist can explore
churn patterns. Nobody classified the fields, so nobody masked them; the
sandbox has broader read access than production.
```

COMPLIANT:
```text
The `customers` contract flags `ssn` and `date_of_birth` as restricted/PII.
The sandbox-sync job automatically tokenizes `ssn` and generalizes
`date_of_birth` to birth year for any environment below production, per the
classification — no manual judgment call required per copy.
```

## Related Policies
- POL-5.6 (Encryption Standards)
- POL-11.7 (Retention and Right-to-Delete)
- POL-8.3 (Regulatory Mapping)

## Citation Format
[POL-11.5 v1.0] "Every field is classified at ingestion; restricted/PII fields are encrypted, masked in non-production, and access-logged."
