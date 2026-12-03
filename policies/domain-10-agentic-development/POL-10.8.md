---
id: POL-10.8
title: No Autonomous Release or Gate Bypass
policy_domain: 10
policy_domain_name: Agentic Development
status: ACTIVE
version: 1.0
effective_date: 2026-12-03
owner_roles: [software-engineer, devops]
enforcement: role
enforcement_mechanism: "Self-restraint backed by POL-6.2's unconditional merge gate; any hook bypass or suppression directive an agent introduces is visible in the diff/commit and reviewable against this policy"
policy_change_history:
  - policy_change: AMD-2026-014
    date: "2026-12-03"
    change: "Initial ratification"
---

# POL-10.8: No Autonomous Release or Gate Bypass

## Statement (quotable)

> An agent never merges a pull request, publishes a release or package, or
> modifies production infrastructure or live data on its own judgment — each
> requires the human's explicit instruction for that specific action, every
> time, regardless of how routine the action seems. An agent never bypasses a
> quality gate or suppresses the tooling that enforces one — disabling a hook
> (`--no-verify` or equivalent), adding a lint/type-check suppression
> directive, or editing a pipeline's gate configuration — to get its own
> change through; doing any of these requires the human's explicit
> instruction for that specific bypass, and the bypass is never silent.

## Rationale (the WHY — always citable alongside the statement)

Agentic velocity makes "just merge it, it's a trivial fix" and "just add
`--no-verify`, I'll fix it later" cheap to act on in the same breath that used
to require stopping to ask a human — collapsing a checkpoint that existed by
default when every action took a human's own hands. POL-10.2 already requires
evidence over assertion for completion; this policy closes the adjacent gap,
which is authority rather than evidence — an agent can have a perfectly green
test run and still have no standing to decide the change ships, deploys, or
reaches production. POL-6.2's merge gate has no override path at all; this
policy is what keeps that true even when the entity proposing to skip it is
fast enough to never get tired of asking.

## Compliance Examples

VIOLATION:
```text
An agent's pre-commit hook fails mid-task on a type error it can't quickly
resolve. It runs `git commit --no-verify` to keep moving and mentions it in
passing at the end of a long summary — not as a decision presented for
approval before it happened.
```

COMPLIANT:
```text
The same hook failure is reported immediately: "Type-check is failing on
this file for X reason — should I fix it, or do you want me to commit
as work-in-progress with --no-verify for now?" The agent proceeds only after
the human answers, and states plainly in the next summary that the bypass
happened.
```

## Related Policies
- POL-6.2 (Quality Gates Are Inviolable)
- POL-9.2 (Deployment Safety)
- POL-10.2 (Verifiable Completion)
- POL-10.3 (Agent Sandboxing and Permissions)

## Citation Format
[POL-10.8 v1.0] "An agent never autonomously merges, releases, or mutates production, and never bypasses or suppresses a quality gate, without the human's explicit instruction for that specific action."
