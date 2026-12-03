---
id: POL-6.2
title: Quality Gates Are Inviolable
policy_domain: 6
policy_domain_name: Review & Documentation
status: ACTIVE
version: 1.1
effective_date: 2026-06-01
owner_roles: [quality]
enforcement: automated
enforcement_mechanism: "CI quality.yml + security.yml required status checks; no admin bypass; devops role owns pipeline integrity. Local pre-commit/pre-push hooks are a convenience copy of this gate, not the gate itself."
policy_change_history:
  - policy_change: AMD-2026-001
    date: 2026-06-01
    change: "Initial ratification"
  - policy_change: AMD-2026-012
    date: "2026-10-28"
    change: "Renamed id LAW-X.Y -> POL-X.Y as part of framework terminology
      realignment (v1.2.0 -> v2.0.0); residual law/laws wording in Statement/
      Rationale prose fixed as a same-amendment follow-up the initial sweep missed."
  - policy_change: AMD-2026-014
    date: "2026-12-03"
    change: "Clarified that a LOCAL pre-commit/pre-push hook is a convenience
      copy of the merge gate, not the gate itself — a human may deliberately
      bypass a local hook for a single push without that constituting an
      override of this policy, since the CI merge gate still runs with zero
      exceptions. An agent never makes that bypass call unilaterally. The
      merge gate's own zero-override guarantee is unchanged."
---

# POL-6.2: Quality Gates Are Inviolable

## Statement (quotable)

> No change merges unless every quality gate is green: lint, type-check,
> full test suite, coverage floors, format check, and security scan.
> There is no override path for the merge gate — not for administrators,
> not for hotfixes, not for deadlines. If a gate itself is defective, the
> gate is fixed through a reviewed change; it is never bypassed, disabled,
> or marked optional to let a build through.
>
> A local pre-commit or pre-push hook is a convenience copy of this gate, not
> the gate itself: a human may deliberately bypass a local hook for a single
> push (for example, `--no-verify` to back up work-in-progress) without that
> constituting an override of this policy — the merge gate still runs in CI
> with zero exceptions and still blocks the merge. An agent never bypasses a
> local hook on its own judgment; doing so requires the human's explicit
> instruction for that specific push (POL-10.8).

## Rationale (the WHY — always citable alongside the statement)

A gate with an override path is a suggestion, and every suggestion loses
to a deadline eventually. The first bypass becomes precedent; within a
quarter the gate is theater. Inviolability is also what makes gates
*kind*: no engineer can be pressured into shipping around a red build,
because no path exists — the argument ends at the machine (POL-1.5 makes
the same move for security findings). Hotfixes get no exemption because
production emergencies are precisely when discipline pays: a hotfix that
breaks type-checking is a second incident in flight. Every gate maps to
policies this policy framework already requires; the gate is merely where they
become physics.

Conflating a local convenience hook with the actual merge gate forces a false
choice: either disable local hooks entirely (losing the fast feedback during
iteration) or treat `--no-verify` as secretly weakening this policy. Naming
the two separately keeps the fast-feedback loop usable while keeping the only
gate that actually matters — the one blocking merge — absolutely
override-free, which is also why POL-10.8 closes the one way this distinction
could be abused: an agent deciding for itself that a given push qualifies.

## Compliance Examples

VIOLATION:
```text
"Tests are failing on the release branch — admin-merge it, we'll fix
after the demo."  /  CI edited in the same PR to add `continue-on-error:
true` to the test job.
```

COMPLIANT:
```text
Red build on the release branch → fix the failing test first (or revert
the breaking commit), gates go green, merge proceeds. Demo waits or
demos the previous build.
```

VIOLATION (local-hook confusion):
```text
An agent's local pre-commit hook fails and it runs `git commit --no-verify`
on its own to keep working, without the human knowing it happened.
```

COMPLIANT (local-hook confusion):
```text
A human intentionally pushes work-in-progress overnight with `git push
--no-verify` to back it up on a feature branch — the eventual PR into the
default branch still can't merge until CI's gates are green; nothing about
the merge gate was touched.
```

## Related Policies
- POL-3.2 (Coverage Floors)
- POL-1.5 (Security is Everybody's Responsibility)
- POL-9.2 (Deployment Safety)
- POL-10.8 (No Autonomous Release or Gate Bypass)

## Citation Format
[POL-6.2 v1.1] "No change merges unless lint, type-check, tests, coverage, format, and security gates are all green; no override path exists for the merge gate, for anyone."
