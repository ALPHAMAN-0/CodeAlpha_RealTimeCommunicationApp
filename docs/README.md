# Documentation index

**Last updated:** 2026-12-05

This folder holds the design documentation for Cipher, the end-to-end encrypted
team chat in this repository. The code is the source of truth. Every document
here describes what the code, configuration and README show.

## What is in this folder

| Folder or file | What it holds |
|----------------|---------------|
| [architecture/](architecture/README.md) | The architecture, in the 12 arc42 sections. Start here for the big picture. |
| [adr/](adr/README.md) | Architecture Decision Records. One file per decision, with its context and trade-offs. |
| [requirements/traceability-matrix.md](requirements/traceability-matrix.md) | Requirements traceability matrix. Maps each requirement to its design, code and tests. |

### Existing reference documents

These six files were in `docs/` before the arc42 set was added. They are kept
as they are. The arc42 sections link to them rather than repeat them.

| File | What it covers |
|------|----------------|
| [ARCHITECTURE.md](ARCHITECTURE.md) | System shape, data model, and the two schema decisions that carry the weight. |
| [SECURITY.md](SECURITY.md) | Threat model, what end-to-end encryption does not give you, and the security features deliberately not built. |
| [RELIABILITY.md](RELIABILITY.md) | Delivery guarantees, ordering and reconnect behaviour. |
| [WEBRTC.md](WEBRTC.md) | Mesh call maths, perfect negotiation and the DTLS fingerprint caveat. |
| [FEATURE_MAP.md](FEATURE_MAP.md) | Each required feature mapped to the file that implements it. |
| [DEMO_SCRIPT.md](DEMO_SCRIPT.md) | A walkthrough of the demo, which also works as manual QA. |

## Docs as code

These rules apply to every change in this repository.

- **The docs live in the repo.** They sit next to the code they describe.
- **The format is Markdown.** Diagrams are Mermaid, so they render on GitHub.
- **Docs change in the same pull request as the code.** A change that alters
  behaviour, structure or configuration updates the matching docs in that pull
  request.
- **A new architectural decision gets a new ADR.** Use [adr/template.md](adr/template.md)
  and the next free number.
- **Accepted ADRs are never rewritten.** To change a decision, write a new ADR
  that supersedes the old one, and update the old ADR's status to
  `superseded by ADR-NNNN`.
- **Every new requirement gets a row in the traceability matrix.** The row
  links to its design, its code and its tests, or says that a test is missing.

## Keeping these docs true

When you change code, check these places:

- [architecture/05-building-block-view.md](architecture/05-building-block-view.md) when a folder or module is added, moved or removed.
- [architecture/07-deployment-view.md](architecture/07-deployment-view.md) when an environment variable, Dockerfile, compose file or `render.yaml` entry changes.
- [architecture/09-architecture-decisions.md](architecture/09-architecture-decisions.md) when a new ADR is added.
- [requirements/traceability-matrix.md](requirements/traceability-matrix.md) when a requirement is added or its status changes.
