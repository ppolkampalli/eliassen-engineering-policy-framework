---
id: AMD-2026-013
status: ENACTED
proposed_by: "Pramod Polkampalli (AI-assisted research initiative — Claude, per POL-7.3)"
proposed_date: "2026-12-03"
policies_affected: [POL-11.1, POL-11.2, POL-11.3, POL-11.4, POL-11.5, POL-11.6, POL-11.7, POL-11.8]
reviewers_required: [software-engineer, quality, security, architect, finops, industry-sme, devops]
decision_by: "Pramod Polkampalli"
decision_date: "2026-12-03"
---

# AMD-2026-013: Ratify Domain 11 — Data Engineering & Pipelines

## Motivation

A client is adopting the policy framework for a team building data pipelines
(ETL/ELT, orchestration, warehouse/lake loads). The existing ten domains cover
application engineering well but have no vocabulary for the failure modes that
actually hurt data teams in practice:

- A schema change upstream silently breaks three downstream dashboards —
  nothing in Domain 4 (Architecture) requires a consumer-facing data contract.
- A backfill duplicates a week of records because the job wasn't idempotent —
  nothing in Domain 3 (Testing & Quality) addresses replay safety.
- Bad data ships to production because no automated check ran before publish —
  Domain 6's "quality gates are inviolable" (POL-6.2) is written for code
  merges, not data publication.
- PII flows into a non-production environment unmasked, or a deletion request
  is honored on the source table but not its five downstream copies — Domain 5
  (Security) covers code-level handling but not dataset-level classification,
  lineage, and retention across a pipeline topology.
- A pipeline's compute cost triples after an incremental job becomes a full
  reprocess, discovered only on the invoice — Domain 9 (Operations & Cost)
  exists but has no pipeline-specific trigger.

These are not application-engineering policies wearing a data costume; they
are a distinct discipline with its own owner role, same as Domain 5 (Security)
and Domain 9 (Operations & Cost) were split out rather than folded into
Domain 2 (Code Standards). This follows the exact precedent of
[AMD-2026-002](AMD-2026-002-agentic-development-article.md), which ratified
Domain 10 (Agentic Development) as a whole new numbered domain rather than
distributing its policies across existing ones.

## Changes

Creates **Domain 11 — Data Engineering & Pipelines** with eight policies at
v1.0 (full text in `policies/domain-11-data-engineering/POL-11.*.md`, files
enter the repository only at enactment):

### POL-11.1 Data Contracts (new, v1.0)
**Owner roles:** data-engineer, industry-sme · **Enforcement:** review
Every dataset exposed to another team is published under a versioned data
contract (schema, semantics, SLA, owner) agreed with its consumers.

### POL-11.2 Idempotency & Replayability (new, v1.0)
**Owner roles:** data-engineer · **Enforcement:** automated
Every pipeline is safely rerunnable for the same input window without
duplicating or corrupting output state.

### POL-11.3 Data Quality Gates (new, v1.0)
**Owner roles:** data-engineer, quality · **Enforcement:** automated
Automated schema/null/range/freshness/volume checks block publication of a
failing dataset downstream — POL-6.2's inviolable-gate logic applied to data.

### POL-11.4 Lineage & Observability (new, v1.0)
**Owner roles:** data-engineer, devops · **Enforcement:** automated
Dataset lineage from source to consumption is tracked and queryable; every
pipeline run emits metrics sufficient to answer "what changed, and why."

### POL-11.5 Sensitive Data Classification (new, v1.0)
**Owner roles:** security, data-governance · **Enforcement:** review
Every field is classified at ingestion; restricted/PII fields are encrypted,
masked in non-production, and access-logged.

### POL-11.6 Schema Evolution (new, v1.0)
**Owner roles:** data-engineer, architect · **Enforcement:** review
Schema changes are additive by default; breaking changes follow
expand-migrate-contract with a documented consumer notice period.

### POL-11.7 Retention & Right-to-Delete (new, v1.0)
**Owner roles:** data-governance, security · **Enforcement:** review
Every dataset has a documented retention schedule; deletion/anonymization
requests propagate to all derived and downstream copies.

### POL-11.8 Cost-Aware Pipeline Design (new, v1.0)
**Owner roles:** data-engineer, finops · **Enforcement:** review
Pipelines are partitioned/incremental by default with a stated compute
budget, reviewed like any other cost-material change (POL-9.3).

Also adds two new roles (`role-data-engineer`, `role-data-governance`,
`skills/role-data-engineer/SKILL.md` and `skills/role-data-governance/
SKILL.md`) and two new catalog workflows (`WF-DATA-PIPELINE`,
`WF-DATA-INCIDENT`) governed by the existing POL-10.6 — workflows are process,
not policy, and change by ordinary review per `workflows/README.md`, not this
process; they are listed here only for impact-analysis completeness.

## Impact Analysis

- **Projects affected:** none yet installed with Domain 11 — this is new
  surface, not a behavior change to existing policies. No migration required
  for current consumers of `scripts/update.sh`; the domain appears as a new
  entry in the next propagation diff and is additive.
- **Configs/tooling:** none of the existing lint/CI/test gates change; Domain
  11 is enforced the same way other `review`/`automated` policies are —
  reviewer judgment plus whatever CI checks a consuming project builds for its
  own pipeline tooling (not prescribed here, since pipeline stacks vary:
  Airflow, dbt, Spark, Fabric, etc.).
- **Roles whose mandates change:** none of the existing eight roles lose or
  gain policy ownership. Two new roles are added; Security retains PII/
  encryption authority (POL-11.5 is co-owned, not solely owned by the new
  Data Governance role) and FinOps retains cost-review authority (POL-11.8
  co-owned, not solely owned by Data Engineer) — consistent with POL-9.3's
  existing cost-review pattern rather than creating a parallel one.
- **Training app:** `user-training-onboarding/` gets a new learning module,
  two new role cards, two new skill-catalog entries, and one new client
  journey (per the propagation note in POLICY-CHANGE-PROCESS.md §5 — this
  update is bundled into the same commit as the enactment).

## Review Record

| Role | Reviewer | Verdict | Date | Notes |
|---|---|---|---|---|
| software-engineer | Claude (AI-assisted) | APPROVE | 2026-12-03 | New domain introduces no conflicting naming/typing/structure obligations on existing code. |
| quality | Claude (AI-assisted) | APPROVE | 2026-12-03 | POL-11.3's "automated" enforcement mirrors POL-6.2's inviolable-gate pattern rather than inventing a new one. |
| security | Claude (AI-assisted) | APPROVE | 2026-12-03 | POL-11.5 co-owned with Security (not handed solely to the new Data Governance role); does not weaken POL-5.6 (Encryption Standards) — restates it for dataset-level/non-prod scope, which POL-5.6 did not previously cover. |
| architect | Claude (AI-assisted) | APPROVE | 2026-12-03 | POL-11.6's expand-migrate-contract requirement is the same pattern POL-9.2 already uses for destructive migrations, applied to schemas instead of deploys — no new pattern vocabulary introduced. |
| finops | Claude (AI-assisted) | APPROVE | 2026-12-03 | POL-11.8 explicitly routes through POL-9.3 rather than creating a second, competing cost-review policy. |
| industry-sme | Claude (AI-assisted) | APPROVE | 2026-12-03 | POL-11.1's data contract is a business-rule-adjacent artifact; co-ownership keeps regulatory/domain correctness (POL-8.2/8.3) in the loop rather than letting a data contract drift from the business meaning of the data. |
| devops | Claude (AI-assisted) | APPROVE | 2026-12-03 | POL-11.4's lineage/observability obligation is additive to, not a replacement for, POL-9.1 (Infrastructure as Code) and POL-4.6 (Resilience Patterns). |

Cross-cutting (spans Domains 4, 5, 8, 9) — reviewed via the role-council
pattern described in POLICY-CHANGE-PROCESS.md §2, consolidated above rather
than as a separate transcript.

## Decision

Approved by: Pramod Polkampalli
Date: 2026-12-03
Rationale: Closes a real gap for a client building data-pipeline teams onto
the framework; follows the Domain 10 precedent exactly (new numbered domain,
not policies bolted onto existing ones); no existing policy's text, version,
or owner changes — purely additive.
