---
status: accepted
date: 2026-12-05
decision-makers: project maintainers
---

# Use Markdown Architectural Decision Records

## Context and Problem Statement

The reasons behind the design of Cipher are spread across long prose files, such as `docs/ARCHITECTURE.md` and `docs/SECURITY.md`, and some are visible only in the code. Some choices are easy to undo by accident, for example the single-origin deployment or the rule that the server never decrypts content. Readers need a short, dated record of each choice and of what was given up for it. How should these decisions be recorded so they stay next to the code and are easy to review?

## Decision Drivers

* Decisions must sit next to the code and change with it.
* Each decision needs a stable number that other documents can link to.
* A reader must see the status of a decision, and whether it was replaced.

## Considered Options

* MADR (Markdown Architectural Decision Records) in `docs/04-adr/`
* Nygard-style ADRs in `docs/adr/` (the format of the first record, written on 2026-12-05)
* Decisions kept only in prose architecture documents
* A wiki page outside the repository

## Decision Outcome

Chosen option: "MADR in `docs/04-adr/`", because it is plain Markdown that lives in the repository, is reviewed with the code, and has a known structure that records the options and trade-offs, not only the result.

This record replaces the 2026-12-05 Nygard-format record `0001-record-architecture-decisions.md`. The number and the decision (use Markdown records in the repository) are unchanged; only the format moved to MADR 4.0.

### Consequences

* Good, because every significant decision has a dated, reviewable record.
* Good, because new contributors can read why the design is the way it is.
* Good, because the status line shows when a decision was replaced.
* Bad, because each significant change needs a short extra document.

### Confirmation

A change to the architecture comes with a new ADR in the same commit (or pull request) as the code change, and the [ADR index](README.md) lists every record. The check is a review step; no tool enforces it.

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `docs/README.md`, `docs/ARCHITECTURE.md`, `docs/SECURITY.md`, and the git history of `docs/adr/` (first record in commit `07416ff`, 2026-12-05). The original reasoning was not recorded for the other decisions; this record's reasons are the ones written in the earlier record. Decisions made before this record were backfilled from the code. See the [ADR index](README.md). MADR: https://adr.github.io/madr/
