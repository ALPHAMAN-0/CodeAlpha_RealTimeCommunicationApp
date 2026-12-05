# arc42: the architecture of Cipher

Cipher is an end-to-end encrypted team chat with multi-user video calls, screen
sharing, encrypted file sharing and a collaborative whiteboard. The server
authenticates, authorises, orders and stores data, and it cannot decrypt the
content it handles. A React single-page app runs in the browser and does the
encryption. The server is one Node.js process (Express 5 and Socket.IO) backed by
MongoDB. Calls use WebRTC, and media travels directly between browsers.

The twelve sections below follow the [arc42](https://arc42.org) template. The
diagrams live in [03-c4-model](../03-c4-model/README.md) and are linked, not copied.

| § | Section | Summary for Cipher |
|---|---------|--------------------|
| 1 | [Introduction and goals](01-introduction-and-goals.md) | The chat, calls, files and whiteboard; five quality goals, led by confidentiality |
| 2 | [Architecture constraints](02-architecture-constraints.md) | Node.js 22.12 or later, pnpm, TypeScript, MongoDB, WebCrypto, single instance, no Vercel backend |
| 3 | [Context and scope](03-context-and-scope.md) | Browsers, the server, MongoDB, STUN and TURN; calls are peer to peer |
| 4 | [Solution strategy](04-solution-strategy.md) | The server routes and stores, and never reads content; one origin; mesh calls |
| 5 | [Building block view](05-building-block-view.md) | Four workspace packages; server modules; web app modules; crypto modules |
| 6 | [Runtime view](06-runtime-view.md) | Send a message, sign in, join a call, upload and download a file |
| 7 | [Deployment view](07-deployment-view.md) | Docker image, compose stack, Render blueprint, environment variables |
| 8 | [Crosscutting concepts](08-crosscutting-concepts.md) | Sessions, authorisation, validation, errors, logging, headers, cryptography, persistence |
| 9 | [Architecture decisions](09-architecture-decisions.md) | Seven accepted ADRs in the [ADR index](../04-adr/README.md) |
| 10 | [Quality requirements](10-quality-requirements.md) | Quality tree, scenarios with measures, and the limits the code sets |
| 11 | [Risks and technical debt](11-risks-and-technical-debt.md) | Secrets handling, demo mode, single instance, call cap mismatch, TURN, supply-chain history |
| 12 | [Glossary](12-glossary.md) | Terms of the encryption, the calls and the real-time layer |

## Quick tour

For a ten-minute overview, read:

1. [§1 Introduction and goals](01-introduction-and-goals.md) for what Cipher does.
2. [§3 Context and scope](03-context-and-scope.md) for the outside world.
3. [§4 Solution strategy](04-solution-strategy.md) for the main choices.
4. [§5 Building block view](05-building-block-view.md) for the code layout.

The requirements behind these sections are in the [RTM](../05-rtm/README.md).

Existing design documents that the sections link to: [ARCHITECTURE.md](../ARCHITECTURE.md),
[SECURITY.md](../SECURITY.md), [RELIABILITY.md](../RELIABILITY.md),
[WEBRTC.md](../WEBRTC.md), [FEATURE_MAP.md](../FEATURE_MAP.md) and
[DEMO_SCRIPT.md](../DEMO_SCRIPT.md).

**Evidence:** `README.md`, `package.json`, `pnpm-workspace.yaml`, `apps/server/src/app.ts`, `apps/web/src/App.tsx`
