---
status: accepted
date: 2026-12-06
decision-makers: project maintainers
---

# Use Markdown Architectural Decision Records

## Context and Problem Statement

Architectural decisions in this project were not written down, so the reasons behind the
current design are hard to recover. The root folder holds short notes (`ARCHITECTURE.md`,
`DEPLOY.md`, `CLAUDE.md`), but none of them records why a decision was made. How should
decisions be recorded so they stay next to the code and are easy to review?

## Considered Options

* MADR (Markdown Architectural Decision Records) in `docs/04-adr/`
* Nygard-style ADRs
* A wiki page outside the repository
* No written records

## Decision Outcome

Chosen option: "MADR in `docs/04-adr/`", because it is plain Markdown that lives in the
repository, is reviewed with the code, and has a well-known structure that records options and
trade-offs, not only the result.

### Consequences

* Good, because every significant decision has a dated, reviewable record.
* Good, because new contributors can read why the design is the way it is.
* Bad, because each significant change needs a short extra document.

### Confirmation

A change to the architecture includes a new ADR in the same commit as the code change (or in the
same pull request), and the [ADR index](README.md) lists every record.

## More Information

Decisions made before this ADR were backfilled from the code on 2026-12-06. See the
[ADR index](README.md). MADR: https://adr.github.io/madr/

This record replaces the 2026-12-05 Nygard-format record `0001-record-architecture-decisions.md`.
The file was renamed to this name and its content was replaced; the number is unchanged.
