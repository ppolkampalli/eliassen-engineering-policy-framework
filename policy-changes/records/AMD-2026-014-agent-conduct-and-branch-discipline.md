---
id: AMD-2026-014
status: ENACTED
proposed_by: "Pramod Polkampalli (AI-assisted research initiative — Claude, per POL-7.3)"
proposed_date: "2026-12-03"
policies_affected: [POL-10.7, POL-10.8, POL-6.6, POL-6.2, POL-3.2, POL-5.5]
reviewers_required: [software-engineer, quality, devops, security]
decision_by: "Pramod Polkampalli"
decision_date: "2026-12-03"
---

# AMD-2026-014: Agent Conduct, Branch Discipline, and Gate-Scope Clarifications

## Motivation

A gap analysis against a lightweight, bootstrap-style `AGENTS.md` template used
when onboarding an existing client repository surfaced several practices the
template encodes that this framework had no policy for, plus one place the
template's model looked at first glance like it conflicted with POL-6.2's
"no override path" guarantee.

Investigating the apparent conflict (checking this repository's own
`hooks/pre-commit`, which runs only lint-staged and type-check — never
coverage — with coverage enforced exclusively in CI's merge-blocking gate)
showed there is no real conflict: the template's permitted `--no-verify`
bypass applies only to a **local** convenience hook, never to the actual
merge gate, which already has zero exceptions. The fix is a scope
clarification to POL-6.2 (and the two policies that reference its gate
semantics, POL-3.2 and POL-5.5), not a weakening of any floor.

Three genuine gaps remained with no existing policy coverage at all:

- Nothing in Domain 10 says an agent prefers language-server-backed
  navigation over blind text search — a narrow but real failure mode (a
  renamed symbol's aliased import missed by grep is a silent, confidently-
  wrong edit).
- Nothing says an agent never autonomously merges, releases, or mutates
  production — POL-9.2 covers rollback planning and POL-10.3 covers
  sandboxing, but neither addresses who is authorized to pull the trigger.
  The same gap covers bypassing a gate or suppressing lint/type-check
  directives to force green — an authority question, not an evidence
  question, and POL-10.2 only covers the latter.
- Nothing addresses git-level branch protection (force-push, direct commits
  to the default branch) for application code generally — POL-9.1 covers
  only infrastructure changes.

## Changes

### POL-10.7 Agent Tooling: Structural Navigation Over Blind Search (new, v1.0)
**Owner roles:** software-engineer · **Enforcement:** role
An agent prefers language-server-backed navigation (go-to-definition,
find-references, diagnostics) over blind text search for symbol-level
questions, where an LSP is available.

### POL-10.8 No Autonomous Release or Gate Bypass (new, v1.0)
**Owner roles:** software-engineer, devops · **Enforcement:** role
An agent never autonomously merges, releases, or mutates production, and
never bypasses or suppresses a quality gate, without the human's explicit
instruction for that specific action.

### POL-6.6 Branch Protection and Direct-Push Discipline (new, v1.0)
**Owner roles:** devops, quality · **Enforcement:** automated
Protected branches reject force-pushes and direct pushes at the hosting
platform; all changes land through a reviewed pull request, with exceptions
only on explicit human instruction.

### POL-6.2 Quality Gates Are Inviolable (v1.0 → v1.1)
**Before:** "No change merges unless every quality gate is green: lint,
type-check, full test suite, coverage floors, format check, and security
scan. There is no override path — not for administrators, not for hotfixes,
not for deadlines. ..."
**After:** Same, plus: "A local pre-commit or pre-push hook is a convenience
copy of this gate, not the gate itself: a human may deliberately bypass a
local hook for a single push ... without that constituting an override of
this policy — the merge gate still runs in CI with zero exceptions and still
blocks the merge. An agent never bypasses a local hook on its own judgment;
doing so requires the human's explicit instruction for that specific push
(POL-10.8)."
This is a clarification of scope (local hook vs. merge gate), not a
weakening — the merge gate's zero-override guarantee is restated, not
relaxed.

### POL-3.2 Coverage Floors (v1.0 → v1.1)
**Before:** Statement silent on *when* the floor is enforced.
**After:** Adds: "The floor is a merge gate, not a commit gate: local commits
may land below it while iterating, and a local pre-commit/pre-push hook may
run the same check early as a convenience — but the floor's one unconditional
enforcement point is CI on the merge gate (POL-6.2)." The 80/100/70 numbers
are unchanged.

### POL-5.5 Dependency Hygiene (v1.0 → v1.1)
**Before:** Silent on PR-level disclosure of new dependencies.
**After:** Adds: "A new dependency is named explicitly in the pull request
description — not left for the reviewer to notice in a diff of
package.json."

## Impact Analysis

- **Projects affected:** none yet installed with these — additive/clarifying,
  not behavior-breaking. No consuming project's CI config needs to change;
  `hooks/pre-commit` and `ci/github/quality.yml` already match the clarified
  model (lint/type-check locally, coverage only at the CI merge gate).
- **Configs/tooling:** none change. The PR template could optionally gain an
  explicit "new dependencies" line to operationalize POL-5.5's new clause —
  not required for this enactment, left as a follow-up.
- **Roles whose mandates change:** none lose or gain ownership; POL-10.7/10.8
  are owned by existing roles (software-engineer, devops), POL-6.6 by
  existing roles (devops, quality).
- **Training app:** not updated in this pass (no new domain, no new role/
  workflow catalog entries) — these are existing-domain additions and
  within-policy clarifications; a future propagation pass can add lesson
  coverage if desired.

## Review Record

| Role | Reviewer | Verdict | Date | Notes |
|---|---|---|---|---|
| software-engineer | Claude (AI-assisted) | APPROVE | 2026-12-03 | POL-10.7/10.8 describe agent conduct this role already executes under POL-10.1/10.2; no new obligation conflicts with existing craft policies. |
| quality | Claude (AI-assisted) | APPROVE | 2026-12-03 | Confirmed the POL-6.2/3.2 clarification does not touch the CI-enforced merge gate's zero-override guarantee — verified against `hooks/pre-commit` and `ci/github/quality.yml` directly rather than asserted. |
| devops | Claude (AI-assisted) | APPROVE | 2026-12-03 | POL-6.6 is enforceable today via existing GitHub/Azure DevOps branch-protection settings — no new tooling required to adopt it. |
| security | Claude (AI-assisted) | APPROVE | 2026-12-03 | POL-5.5's new disclosure clause strengthens visibility; does not alter the existing scan/patch/pin obligations. |

## Decision

Approved by: Pramod Polkampalli
Date: 2026-12-03
Rationale: Closes three real gaps surfaced by comparing against a client
onboarding template, and resolves what looked like a conflict with POL-6.2
once the local-hook-vs-merge-gate distinction was verified against this
repository's own hook and CI config rather than assumed — the merge gate's
zero-override guarantee is unchanged, only its scope is now stated
explicitly.
