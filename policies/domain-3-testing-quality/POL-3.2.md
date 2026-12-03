---
id: POL-3.2
title: Coverage Floors
policy_domain: 3
policy_domain_name: Testing & Quality
status: ACTIVE
version: 1.1
effective_date: 2026-06-01
owner_roles: [quality, software-engineer]
enforcement: automated
enforcement_mechanism: "jest.config.js coverageThreshold; enforced in CI quality.yml — build fails below floor. A local hook may run the same check early as a convenience; the one unconditional enforcement point is the CI merge gate."
policy_change_history:
  - policy_change: AMD-2026-001
    date: 2026-06-01
    change: "Initial ratification"
  - policy_change: AMD-2026-012
    date: "2026-10-28"
    change: "Renamed id LAW-X.Y -> POL-X.Y as part of framework terminology
      realignment (v1.2.0 -> v2.0.0). No statement/rationale text change."
  - policy_change: AMD-2026-014
    date: "2026-12-03"
    change: "Clarified that the floor is a merge gate, not a commit gate:
      local commits may land below it while iterating; CI on the merge gate
      is the floor's one unconditional enforcement point (POL-6.2)."
---

# POL-3.2: Coverage Floors

## Statement (quotable)

> Minimum line coverage is enforced by CI and may not be lowered to make
> a build pass: 80% for business logic (services, domain), 100% for
> shared utilities, 70% for controllers/route handlers. Coverage floors
> are a floor, not a target — meeting the number with hollow assertions
> violates POL-3.5.
>
> The floor is a merge gate, not a commit gate: local commits may land below
> it while iterating, and a local pre-commit/pre-push hook may run the same
> check early as a convenience — but the floor's one unconditional
> enforcement point is CI on the merge gate (POL-6.2).

## Rationale (the WHY — always citable alongside the statement)

Low test coverage was a founding pain point: untested paths are where
production incidents live. The floors are differentiated by blast
radius — a shared utility's bug propagates to every caller (hence 100%),
business logic carries the domain's correctness (80%), while controllers
are thin translation layers whose complexity should live below them
(70%; if a controller needs more, logic is in the wrong layer, see
POL-4.1). CI enforcement removes the floor from negotiation — coverage
debates end at the gate, not in the review thread (POL-6.2).

Blocking every local commit on the full coverage floor punishes mid-task
iteration without buying anything CI doesn't already guarantee before merge;
the floor's only job is to be true at the one moment it actually matters.

## Compliance Examples

VIOLATION:
```js
// jest.config.js, edited in a feature PR
coverageThreshold: { global: { lines: 60 } }  // lowered to make CI pass
```

COMPLIANT:
```js
// jest.config.js — policy framework config, unchanged
coverageThreshold: { global: { lines: 80, branches: 80, functions: 80 } }
// Feature PR adds the missing tests instead of moving the floor.
```

## Related Policies
- POL-3.1 (Test-First Development)
- POL-3.5 (No Skipped or Hollow Tests)
- POL-6.2 (Quality Gates Are Inviolable)

## Citation Format
[POL-3.2 v1.1] "CI enforces coverage floors — 80% business logic, 100% utilities, 70% controllers — at the merge gate; they may not be lowered to make a build pass."
