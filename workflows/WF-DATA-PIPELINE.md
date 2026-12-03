---
id: WF-DATA-PIPELINE
title: New or Changed Data Pipeline
version: 1.0
status: ACTIVE
trigger: "A new data pipeline/ETL job, or a material change to one: new dataset published, new source, new transformation logic, or a schema change"
applies_to: [agent, human, mixed]
governed_by: [POL-10.6]
stages:
  - id: contract-definition
    role: data-engineer
    action: "Define the dataset's contract with Industry SME: schema, field semantics, update cadence/SLA, owner, and classification of each field"
    entry: "A requirement to publish or change a dataset"
    exit: "Written contract (POL-11.1); every field classified (POL-11.5)"
    gates: [POL-11.1, POL-11.5]
    hard: true
    human_checkpoint: recommended
  - id: design
    role: architect
    action: "Design placement, orchestration pattern, and — for a breaking schema change — the expand-migrate-contract plan"
    entry: "Approved contract"
    exit: "Design notes naming storage/partitioning pattern and, if applicable, the consumer notice-period plan (POL-11.6)"
    gates: [POL-4.1, POL-11.6]
    hard: false
    human_checkpoint: recommended
  - id: quality-definition
    role: quality
    action: "Define the data-quality checks (schema, null/range, freshness, volume) and the idempotency/replay test, before implementation"
    entry: "Contract + design"
    exit: "Quality-check list and replay-test plan defined per POL-10.2's runnable-check requirement"
    gates: [POL-11.3, POL-10.2]
    hard: true
    human_checkpoint: none
  - id: implement
    role: data-engineer
    action: "Build the pipeline: idempotent by construction, quality checks wired as a blocking stage, lineage metadata emitted"
    entry: "Quality-check list + design"
    exit: "Rerun-equivalence test green; quality checks block on failure; lineage queryable; evidence presented per POL-10.2"
    gates: [POL-11.2, POL-11.3, POL-11.4, POL-10.2]
    hard: true
    human_checkpoint: none
  - id: code-review
    role: quality
    action: "Fresh-context review of the pipeline against the contract and checklist"
    entry: "Implementation with evidence"
    exit: "Findings resolved; two human approvals per POL-6.1"
    gates: [POL-6.1, POL-10.5]
    hard: true
    human_checkpoint: required
  - id: security-review
    role: security
    action: "Classification and non-production masking pass; co-reviewed with Data Governance for retention/right-to-delete reachability"
    entry: "Code-review complete"
    exit: "No unclassified restricted/PII fields; retention schedule set; no CRITICAL/HIGH findings open"
    gates: [POL-11.5, POL-11.7, POL-5.6]
    hard: true
    human_checkpoint: none
  - id: release-readiness
    role: devops
    action: "Rollback/replay plan documented; cost budget confirmed for any scan-pattern change"
    entry: "Reviews complete"
    exit: "Backfill plan doubles as the rollback path; cost estimate attached if the scan pattern changed (POL-11.8)"
    gates: [POL-9.2, POL-11.8, POL-6.2]
    hard: true
    human_checkpoint: recommended
escalation: "Stage conflicts → role-council; suspected PII in an unclassified field, mid-flow → Security immediately, same urgency as WF-SECBUG; unresolved → human per POL-7.5"
---

# WF-DATA-PIPELINE: New or Changed Data Pipeline

## When to Use

Building a new pipeline, publishing a new dataset, adding a new source, or
materially changing an existing pipeline's transformation logic or schema.
This is the data-team's WF-FEATURE: same shape (requirements → design → test
definition → implementation → review → security review → release
readiness), with the gates swapped for Domain 11's data-specific obligations.
Not for: a bad-data incident in an already-running pipeline (WF-DATA-INCIDENT)
or a pure structural reorganization with no new dataset or schema change
(WF-REFACTOR).

## Stages

### 1. contract-definition — Data Engineer *(hard)*
The data contract (POL-11.1) and field classification (POL-11.5) are written
before a single transformation is coded — the data-domain equivalent of
POL-8.1's acceptance criteria. A dataset with no contract has no defined
"done," and an unclassified field is restricted by default, not assumed safe.

### 2. design — Architect
Names the storage/partitioning pattern and, for a breaking schema change, the
expand-migrate-contract plan (POL-11.6) — the same discipline POL-9.2 already
requires for destructive database migrations. Skippable for additive,
trivially-scoped changes; reinstated the moment a breaking change is detected.

### 3. quality-definition — Quality *(hard)*
The data-quality check list and the idempotency/replay test plan are written
from the contract before implementation — the test-definition stage's
equivalent for pipelines, closing against POL-10.2's runnable-check
requirement.

### 4. implement — Data Engineer *(hard)*
Idempotent by construction (POL-11.2), quality checks wired as a blocking
publish stage (POL-11.3), lineage metadata emitted (POL-11.4). Evidence —
the rerun-equivalence test's actual output, not an assertion — accompanies
the work per POL-10.2.

### 5. code-review — Quality *(hard, human checkpoint)*
Fresh-context review (POL-10.5) against the contract and the quality-check
list; POL-6.1's two human approvals stand regardless of how many agent passes
preceded them.

### 6. security-review — Security *(hard)*
Always hard, unlike WF-FEATURE's conditionally-hard security-review stage:
every dataset has a classification surface by definition (POL-11.5), so there
is no "no Policy-Domain-5 surface" exemption here. Co-reviewed with Data
Governance for POL-11.7 reachability — can a future deletion request actually
find and clear every downstream copy this pipeline creates?

### 7. release-readiness — DevOps *(hard)*
The backfill/replay plan IS the rollback plan (POL-9.2 applied to data); a
change altering the scan pattern carries a cost estimate (POL-11.8) before
release, not after the invoice.

## Deviation Notes

- `design` is skippable only for additive, non-breaking changes to an
  existing pipeline's internals.
- `contract-definition`, `quality-definition`, `implement`, `code-review`,
  `security-review`, `release-readiness` are never skippable: each guards a
  policy with no override path (POL-11.1/11.2/11.3/11.5 have no exemption
  clause, unlike WF-FEATURE's security-review).
- Reordering: `design` and `quality-definition` may run in parallel when the
  contract is stable.

## Escalation

Design-vs-cost or classification-vs-timeline conflicts → role-council.
Suspected PII discovered in an unclassified field, at any stage → switch to
treating it with WF-SECBUG's urgency (Security triages immediately, same as a
suspected vulnerability) rather than waiting for this workflow's own
security-review stage to arrive.
