# Cipher: documentation

Cipher is an end-to-end encrypted team chat with multi-user video calls, screen sharing,
encrypted file sharing and a collaborative whiteboard. A Node.js server (Express 5, Socket.IO,
MongoDB) stores and orders content it cannot read; a React app in the browser does the encryption.

## The five pillars

| # | Pillar | What it answers | Start here |
|---|--------|-----------------|------------|
| 1 | Docs as Code | How these docs are written, reviewed and kept current | [01-docs-as-code](01-docs-as-code/README.md) |
| 2 | arc42 | The whole architecture, in 12 standard sections | [02-arc42](02-arc42/README.md) |
| 3 | C4 model | Architecture diagrams: context → containers → components → code | [03-c4-model](03-c4-model/README.md) |
| 4 | ADR (MADR) | Why each significant technical decision was made | [04-adr](04-adr/README.md) |
| 5 | RTM | Requirement → design → code → test, and the gaps | [05-rtm](05-rtm/README.md) |

## Where to start

| You are… | Read |
|----------|------|
| New to the project | [arc42 §1 Introduction](02-arc42/01-introduction-and-goals.md), then [C4 Level 1](03-c4-model/01-system-context.md) and [Level 2](03-c4-model/02-container.md) |
| About to change the code | [Docs as Code guide](01-docs-as-code/README.md) and [ADR index](04-adr/README.md) |
| Reviewing or testing | [Traceability matrix](05-rtm/README.md) |
| Running or deploying it | [arc42 §7 Deployment view](02-arc42/07-deployment-view.md) |

## Other documentation

The project's own design documents. They were written before the five pillars and are kept as they are. The arc42 pages and the ADRs link to them.

- [ARCHITECTURE.md](ARCHITECTURE.md): the system shape, the data model, and the two schema decisions that carry the weight.
- [SECURITY.md](SECURITY.md): the threat model, what end-to-end encryption does not give you, and the security features deliberately not built.
- [RELIABILITY.md](RELIABILITY.md): delivery guarantees, ordering and reconnect behaviour.
- [WEBRTC.md](WEBRTC.md): the mesh call arithmetic, perfect negotiation and the DTLS fingerprint caveat.
- [FEATURE_MAP.md](FEATURE_MAP.md): each required feature mapped to the file that implements it.
- [DEMO_SCRIPT.md](DEMO_SCRIPT.md): a walkthrough of the demo, which also works as manual QA.

## Status

| Generated | Commit | Scope |
|-----------|--------|-------|
| 2026-12-06 | `bc3364c` | Whole repository. Migrated from the 2026-12-05 layout: arc42 pages, ADRs and RTM moved to the numbered pillars, C4 model added, ADR-0007 added, RTM rows FR-15 to FR-19 and NFR-10 added |
