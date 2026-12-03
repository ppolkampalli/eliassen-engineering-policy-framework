---
id: POL-6.6
title: Branch Protection and Direct-Push Discipline
policy_domain: 6
policy_domain_name: Review & Documentation
status: ACTIVE
version: 1.0
effective_date: 2026-12-03
owner_roles: [devops, quality]
enforcement: automated
enforcement_mechanism: "Default/protected branches configured at the hosting platform (GitHub/Azure DevOps branch protection rules) to reject force-pushes and direct pushes; merge is only possible via a reviewed pull request"
policy_change_history:
  - policy_change: AMD-2026-014
    date: "2026-12-03"
    change: "Initial ratification"
---

# POL-6.6: Branch Protection and Direct-Push Discipline

## Statement (quotable)

> The default branch and any other protected branch reject force-pushes and
> direct pushes at the hosting platform, not by convention alone: all changes
> land through a reviewed pull request (POL-6.1). A force-push to a protected
> branch, or a direct commit to the default branch bypassing review, happens
> only on a named human's explicit instruction for that specific action —
> never as a default or a convenience, and never initiated unilaterally by an
> agent.

## Rationale (the WHY — always citable alongside the statement)

A reviewed-PR culture that relies on everyone remembering not to push
straight to the default branch survives exactly until someone is in a hurry —
which, in practice, is most incidents. Configuring the hosting platform to
reject the action mechanically is the same move POL-6.2 already makes for CI
gates: the rule stops depending on anyone's discipline the moment it becomes
platform configuration instead of etiquette. The explicit-instruction
exception exists because a human occasionally has a legitimate, narrow reason
(recovering a corrupted branch, an initial empty-repo scaffold commit) — the
exception is for a human making a deliberate, attributed call, not a default
an agent reaches for under time pressure.

## Compliance Examples

VIOLATION:
```text
An agent hits a merge conflict on a feature branch, decides a rebase is
taking too long, and pushes directly to main to "just get it in" without
asking.
```

COMPLIANT:
```text
Branch protection on main rejects the direct push outright — the agent
cannot do this even if it tried. Separately, an agent asked to recover a
corrupted branch confirms with the human before force-pushing, and the
force-push is to the named branch only, never main.
```

## Related Policies
- POL-6.1 (Two-Approval Review)
- POL-9.1 (Infrastructure as Code)
- POL-10.8 (No Autonomous Release or Gate Bypass)

## Citation Format
[POL-6.6 v1.0] "Protected branches reject force-pushes and direct pushes at the platform; all changes land through a reviewed pull request, with exceptions only on explicit human instruction."
