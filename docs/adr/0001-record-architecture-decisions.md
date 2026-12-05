# ADR-0001: Record architecture decisions

**Date**: 2026-12-05
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown; the date above is when this record was written.

## Context
The repository holds many design choices that are visible only in the code and
in long prose files such as `docs/ARCHITECTURE.md` and `docs/SECURITY.md`. Some
of these choices are easy to undo by accident, for example the single-origin
deployment or the rule that the server never decrypts content. Readers need a
short, dated record of each choice and of what was given up for it.

## Decision
We record architecture decisions as numbered Markdown files in `docs/adr/`, in
the Nygard format, and link them from `docs/adr/README.md`.

## Alternatives Considered
### Alternative 1: Keep decisions only in prose architecture documents
- **Pros**: One long document. No numbering rules to follow.
- **Cons**: Decisions are hard to find, and they do not show their status or whether they were replaced.
- **Why not**: The existing prose files already explain the trade-offs well. They do not give each decision a stable identifier that other documents can link to.

### Alternative 2: Record decisions in issues or pull request descriptions
- **Pros**: Written at the time of the change.
- **Cons**: Hard to search, and the record can be lost when a pull request is closed or the issue tracker changes.
- **Why not**: (inferred) The repository keeps its docs in Git, next to the code, so the ADRs follow the same rule.

## Consequences
### Positive
- Each major decision has a stable number and a short rationale.
- Reviewers can check whether a change conflicts with an accepted decision.

### Negative
- Every new decision needs an extra file and an index row.

### Risks
- ADRs go stale if contributors do not update them. The docs-as-code rules in [../README.md](../README.md) require the update in the same pull request.
