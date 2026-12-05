# 1. Introduction and goals

This section says what Cipher is for, what it must do, and which qualities matter most.

## Requirements overview

Cipher was built as the CodeAlpha Full Stack Internship, Task 4, "Real-Time Communication App" (from `README.md`). A small team uses it to:

- send and receive messages in one-to-one and group conversations,
- make multi-user video calls of up to four participants,
- share screen and encrypted files,
- draw together on a collaborative whiteboard.

The full list of requirements, with IDs, sources and status, is in the [RTM](../05-rtm/README.md).

| Feature | Summary | Requirement |
|---------|---------|-------------|
| Real-time chat | Typing indicators, presence, read receipts, optimistic send, offline queue, reconnect backfill, delete by author | FR-01 to FR-05, FR-15 |
| Video calling | WebRTC mesh for up to four participants, perfect negotiation, ICE restart, adaptive bitrate | FR-06 |
| Screen sharing | Switches the outgoing track without renegotiation | FR-07 |
| File sharing | Chunked client-side AES-256-GCM, streamed download after a membership check | FR-08 |
| Whiteboard | Encrypted, totally ordered operation log, per-author undo, late-join replay, live cursors | FR-09 |
| Accounts | Argon2id password hashing, rotating refresh tokens with reuse detection, CSRF protection, recovery codes, password change, sign out everywhere | FR-10, FR-11, FR-16, FR-17 |
| Encryption | ECDH P-256, HKDF, AES-256-GCM, per-sender ECDSA signatures, group key epochs | FR-12, FR-14, NFR-01, NFR-02 |

## Quality goals

The five goals below are inferred from the code and from the design statements in
`README.md`, `docs/SECURITY.md` and `docs/RELIABILITY.md`. Each goal names the ISO/IEC 25010 characteristic it belongs to. The measures are in [§10](10-quality-requirements.md).

| Priority | Quality goal | Motivation |
|----------|--------------|------------|
| 1 | Security: confidentiality. The server cannot read message text, attachments, whiteboard strokes or group titles. NFR-01 ([RTM](../05-rtm/README.md#non-functional-requirements)) | The product promise, stated in `README.md` and `docs/SECURITY.md` |
| 2 | Security: integrity and authorisation. Every socket event and every HTTP route checks the caller, and socket events check membership in the database. NFR-04, NFR-06, NFR-02 ([RTM](../05-rtm/README.md#non-functional-requirements)) | Encodes the "forged group messages are rejected" design in `README.md` (inferred for the wider scope) |
| 3 | Reliability: a retried send never creates a duplicate message, and messages are shown in order. NFR-03, NFR-09 ([RTM](../05-rtm/README.md#non-functional-requirements)) | `docs/RELIABILITY.md` (inferred motivation: users retry on bad networks) |
| 4 | Security: account and session. Passwords are hashed with Argon2id, sessions rotate, cookies use strict settings. NFR-05, NFR-07 ([RTM](../05-rtm/README.md#non-functional-requirements)) | `README.md` and `docs/SECURITY.md` (inferred motivation) |
| 5 | Portability: installability. One container and one origin run the whole app. No NFR ID yet; see [ADR-0003](../04-adr/0003-single-origin-deployment.md) | The quickstart in `README.md`; `Dockerfile` and `render.yaml` (inferred motivation: a course review with one command) |

## Stakeholders

| Role | Expectation |
|------|-------------|
| End user (team member) | Private messages, reliable calls, and files that work |
| Maintainer | A clear design that can be changed safely |
| Reviewer or course instructor (inferred from the quickstart in `README.md`) | Run the app with one command and find the evidence for each feature |
| Operator (inferred) | Configure secrets, database and hosting from the documented environment variables |

## Scope notes

- The seed script creates demo accounts, and `DEMO_MODE` shows one-click demo logins. See [§11](11-risks-and-technical-debt.md), R-02.
- `README.md` describes the app as a course task and a demo. It names its own limits, and those limits are part of the design.

**Evidence:** `README.md`, `docs/FEATURE_MAP.md`, `docs/SECURITY.md`, `docs/RELIABILITY.md`, `apps/server/src/scripts/seed.ts`, `render.yaml`
