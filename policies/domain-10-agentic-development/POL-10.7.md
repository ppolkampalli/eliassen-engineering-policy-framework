---
id: POL-10.7
title: "Agent Tooling: Structural Navigation Over Blind Search"
policy_domain: 10
policy_domain_name: Agentic Development
status: ACTIVE
version: 1.0
effective_date: 2026-12-03
owner_roles: [software-engineer]
enforcement: role
enforcement_mechanism: "Self-check at session start: a language server is configured for the repo's major languages where available; the agent prefers go-to-definition/find-references/diagnostics over grep for symbol-level questions"
policy_change_history:
  - policy_change: AMD-2026-014
    date: "2026-12-03"
    change: "Initial ratification"
---

# POL-10.7: Agent Tooling — Structural Navigation Over Blind Search

## Statement (quotable)

> When a language server (LSP) is available for a file's language, an agent
> uses it — go-to-definition, find-references, symbol search, and live
> diagnostics — in preference to blind text search (grep/ripgrep across the
> repo) for understanding or navigating code. Blind text search remains the
> right tool for cross-cutting string/pattern searches an LSP doesn't model
> (comments, config values, naming conventions); it is not the right tool for
> "where is this symbol defined or used."

## Rationale (the WHY — always citable alongside the statement)

A grep match cannot tell a real reference from a comment, a string literal, or
a shadowed name in a different scope — and large codebases return dozens of
false positives for any common identifier. An LSP-backed go-to-definition or
find-references call answers the same question exactly once, correctly,
because it understands the language's actual binding rules instead of
pattern-matching text. This is not a style preference: an agent that greps for
a renamed function and misses call sites reached through a destructured
import or a re-export has made exactly the kind of confidently-wrong edit
POL-7.5 exists to prevent — the search looked complete and wasn't.

## Compliance Examples

VIOLATION:
```text
Agent renames `calculateTotal` to `computeTotal`. It greps for
"calculateTotal" across the repo, updates the matches, and reports done.
Two call sites that imported it under a local alias (`import { calculateTotal
as calcTotal }`) are never found — the grep matched the string, not the
binding.
```

COMPLIANT:
```text
Agent uses the configured language server's find-references on the symbol
being renamed. Every real reference — including aliased imports and
re-exports — is returned by the tool that understands the binding, not
guessed at via string matching.
```

## Related Policies
- POL-7.5 (Mandatory Escalation on Uncertainty)
- POL-10.2 (Verifiable Completion)

## Citation Format
[POL-10.7 v1.0] "An agent prefers language-server-backed navigation (go-to-definition, find-references, diagnostics) over blind text search for symbol-level questions."
