# Architecture (arc42)

This folder describes the architecture of Cipher using the arc42 template
(https://arc42.org). Each of the twelve sections is one file.

Cipher is an end-to-end encrypted team chat. It has multi-user video calls,
screen sharing, encrypted file sharing and a collaborative whiteboard. The
server authenticates, authorises, orders and stores data. It cannot decrypt the
content it handles. A React single-page app runs in the browser and does the
encryption. The server is one Node.js process built with Express 5 and
Socket.IO, backed by MongoDB. Calls use WebRTC, with media sent directly between
browsers.

## Sections

1. [Introduction and goals](01-introduction-and-goals.md)
2. [Architecture constraints](02-architecture-constraints.md)
3. [Context and scope](03-context-and-scope.md)
4. [Solution strategy](04-solution-strategy.md)
5. [Building block view](05-building-block-view.md)
6. [Runtime view](06-runtime-view.md)
7. [Deployment view](07-deployment-view.md)
8. [Crosscutting concepts](08-crosscutting-concepts.md)
9. [Architecture decisions](09-architecture-decisions.md)
10. [Quality requirements](10-quality-requirements.md)
11. [Risks and technical debt](11-risks-and-technical-debt.md)
12. [Glossary](12-glossary.md)

Existing design documents in `docs/` are linked from these sections:
[ARCHITECTURE.md](../ARCHITECTURE.md), [SECURITY.md](../SECURITY.md),
[RELIABILITY.md](../RELIABILITY.md), [WEBRTC.md](../WEBRTC.md),
[FEATURE_MAP.md](../FEATURE_MAP.md) and [DEMO_SCRIPT.md](../DEMO_SCRIPT.md).
