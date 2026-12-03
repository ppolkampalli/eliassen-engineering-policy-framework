---
id: WF-DATA-INCIDENT
title: Data Quality Incident
version: 1.0
status: ACTIVE
trigger: "Bad, missing, or duplicated data reached a downstream consumer — confirmed or suspected"
applies_to: [agent, human, mixed]
governed_by: [POL-10.6]
stages:
  - id: triage
    role: data-engineer
    action: "Confirm the defect, assess blast radius via the lineage graph: which downstream tables, dashboards, models, or exports consumed the bad data"
    entry: "A reported or detected data-quality anomaly"
    exit: "Blast radius enumerated from lineage (POL-11.4); severity assigned by consumer impact"
    gates: [POL-11.4, POL-1.5]
    hard: true
    human_checkpoint: recommended
  - id: contain
    role: data-engineer
    action: "Pause the pipeline or quarantine the affected partition/run; prevent further bad data from propagating"
    entry: "Triage with blast radius"
    exit: "Propagation stopped; affected consumers identified for notification"
    gates: [POL-11.3]
    hard: true
    human_checkpoint: none
  - id: root-cause
    role: data-engineer
    action: "Identify why the data-quality gate missed this, or why none existed"
    entry: "Contained incident"
    exit: "Root cause identified: missing check, upstream contract violation, or a gap in POL-11.1/11.3 coverage"
    gates: [POL-11.1, POL-11.3]
    hard: false
    human_checkpoint: none
  - id: remediate
    role: data-engineer
    action: "Fix the root cause; backfill or reprocess the affected window using the pipeline's idempotent replay path"
    entry: "Root cause identified"
    exit: "Corrected data replayed via POL-11.2's replay guarantee — not a one-off manual patch; new or corrected quality check added"
    gates: [POL-11.2, POL-11.3, POL-3.1]
    hard: true
    human_checkpoint: none
  - id: consumer-notification
    role: data-governance
    action: "Notify every consumer enumerated in triage; confirm each has corrected or is aware of the correction"
    entry: "Remediation complete"
    exit: "All consumers from the lineage-derived blast radius notified and acknowledged"
    gates: [POL-11.4, POL-11.7]
    hard: true
    human_checkpoint: required
  - id: postmortem
    role: quality
    action: "Record the incident, the missing or insufficient gate, and the corrective action"
    entry: "Consumers notified"
    exit: "Postmortem recorded; a new/strengthened data-quality check exists so the same defect cannot ship silently again"
    gates: [POL-11.3, POL-9.6]
    hard: false
    human_checkpoint: none
escalation: "Blast radius includes PII/regulated data → Data Governance + Security immediately, treated with WF-SECBUG's urgency; unresolved triage disputes → Data Engineer's call stands (domain authority), escalate to human per POL-7.5 if novel"
---

# WF-DATA-INCIDENT: Data Quality Incident

## When to Use

Bad, missing, duplicated, or stale data reached a downstream consumer — a
dashboard, a model, a report, another team's pipeline — whether confirmed or
merely suspected. This is the data-team's WF-SECBUG: suspicion is enough to
open it, and the same contain-before-cure ordering applies, except the
"vulnerability" here is a data-quality defect rather than a security one.
Not for: planned schema changes (WF-DATA-PIPELINE's `design` stage handles
those) or a pipeline failing to run at all with no bad data shipped (an
operational alert, not this workflow).

## Stages

### 1. triage — Data Engineer *(hard)*
Blast radius is read directly from the lineage graph (POL-11.4) — this is
exactly why POL-11.4 exists: without it, "who else saw this bad data" is a
guess instead of a query result.

### 2. contain — Data Engineer *(hard)*
Stop the bleeding before investigating the cause, same ordering WF-SECBUG
uses for a leaked secret: pause the pipeline or quarantine the specific
partition, don't let correct understanding of the cause gate stopping the
damage.

### 3. root-cause — Data Engineer
Did a quality check exist and get bypassed, or did none exist? Both are
findings; only the second is a POL-11.3 gap to close in `remediate`.

### 4. remediate — Data Engineer *(hard)*
The fix for a backfill is always the pipeline's own idempotent replay path
(POL-11.2) — never a manual one-off SQL patch run once and forgotten, which
leaves the pipeline unable to reproduce its own corrected state if the
question comes up again.

### 5. consumer-notification — Data Governance *(hard, human checkpoint)*
The role that owns retention/compliance obligations (POL-11.7) also owns
confirming every consumer named in triage actually got the correction —
closing an incident without notifying a consumer who built on the bad data is
the data equivalent of closing a vulnerability without confirming the patch
reached production.

### 6. postmortem — Quality
Mirrors WF-SECBUG's `close` stage in spirit but stays soft here (no human
sign-off gate) unless the incident meets POL-9.6's postmortem trigger —
escalate to that if severity warrants it.

## Deviation Notes

- Only `root-cause` and `postmortem` are skippable, and only for trivial,
  single-partition incidents with no external consumer impact.
- `triage`, `contain`, `remediate`, `consumer-notification` are never
  skippable: each guards a policy with no quiet-fix path (POL-11.2, POL-11.3,
  POL-11.4, POL-11.7).
- Adding stages is always permitted — an extra validation pass before
  reopening the pipeline never needs justification.

## Escalation

If the blast radius includes PII or regulated data, this workflow's own pace
is not fast enough — switch to treating it with WF-SECBUG's urgency:
Security and Data Governance triage together, immediately, in parallel with
containment. Novel root causes with no clear fix → human escalation per
POL-7.5.
