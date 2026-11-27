# ADR-0001: Record architecture decisions

* **Status:** Proposed
* **Date:** 2026-11-27
* **Deciders:** All four team roles

## Context

BlindConsent is security-critical and is built by four students with different specialisations, over several months. Faculty and industry reviewers will want to know *why* each design choice was made, not only *what* was chosen. Decisions made in chat or in meetings get lost.

## Decision

* Each architecturally significant decision gets a Markdown ADR in `docs/adr/`, numbered sequentially, using [`template.md`](template.md). The format follows Michael Nygard's ADR style, lightly extended with an alternatives table.
* ADRs are immutable once `Accepted`. To change a decision, write a new ADR that supersedes the old one.
* Pull requests that change a decision MUST reference or add an ADR. CODEOWNERS requests review from the owning role.

## Alternatives considered

| Option | Pros | Cons |
|--------|------|------|
| Wiki / Google Docs | Easy editing | Not versioned with the code; drifts |
| Decisions only in the design doc | One place | Loses the history and the rejected alternatives |

## Consequences

* A small amount of writing overhead per decision.
* The ADR set becomes part of the capstone report appendix.
