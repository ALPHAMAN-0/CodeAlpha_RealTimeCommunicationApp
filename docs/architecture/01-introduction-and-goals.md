# 1. Introduction and goals

## Purpose

Cipher is an end-to-end encrypted team chat. It was built as the
CodeAlpha Full Stack Internship, Task 4, "Real-Time Communication App" (from
`README.md`). It lets a small team:

- send and receive messages in one-to-one and group conversations,
- make multi-user video calls of up to four participants,
- share screen and encrypted files,
- draw together on a collaborative whiteboard.

## Key features

These come from the "What is built" table in `README.md` and from
`docs/FEATURE_MAP.md`. The full requirement list is in
[../requirements/traceability-matrix.md](../requirements/traceability-matrix.md).

| Feature | Summary |
|---------|---------|
| Real-time chat | Typing indicators, presence, read receipts, optimistic send, offline queue, reconnect backfill, delete by author |
| Video calling | WebRTC mesh for up to four participants, perfect negotiation, ICE restart, adaptive bitrate |
| Screen sharing | Switches the outgoing track without renegotiation |
| File sharing | Chunked client-side AES-256-GCM, streamed download after a membership check |
| Whiteboard | Encrypted, totally ordered operation log, per-author undo, late-join replay, live cursors |
| Encryption | ECDH P-256, HKDF, AES-256-GCM, per-sender ECDSA signatures, group key epochs |
| Accounts | Argon2id password hashing, rotating refresh tokens with reuse detection, CSRF protection, recovery codes |

## Quality goals

The top five goals below are inferred from the code and from the design
statements in `README.md`, `docs/SECURITY.md` and `docs/RELIABILITY.md`.
The details are in [10-quality-requirements.md](10-quality-requirements.md).

1. **Confidentiality.** The server cannot read message text, attachments, whiteboard strokes or group titles.
2. **Authorisation.** Every socket event and every HTTP route checks the caller, and socket events check membership in the database.
3. **Reliable delivery.** A retried send never creates a duplicate message, and messages are shown in order.
4. **Account security.** Passwords are hashed with Argon2id, sessions rotate, and cookies use strict settings.
5. **Simple deployment.** One container and one origin run the whole app.

## Stakeholders

| Stakeholder | Interest |
|-------------|----------|
| Team members who use the chat | Private messages, reliable calls, files that work |
| Repository maintainers | A clear design they can change safely |
| Reviewers and graders (inferred from the quickstart in `README.md`) | Run the app with one command and find the evidence for each feature |
| Operators of a deployment (inferred) | Configure secrets, database and hosting from the documented environment variables |

## Scope notes

- The seed script creates three demo accounts, and `DEMO_MODE` shows one-click demo logins. See [11-risks-and-technical-debt.md](11-risks-and-technical-debt.md).
- `README.md` describes the app as a course task and a demo. It names its own limits, and those limits are part of the design.
