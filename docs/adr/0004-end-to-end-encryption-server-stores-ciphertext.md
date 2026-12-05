# ADR-0004: Encrypt content in the browser; the server stores ciphertext

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

## Context
The product promise is that the server can read none of the content it
handles. Messages, attachment filenames, whiteboard strokes and group titles
are the content in question. `docs/ARCHITECTURE.md` and `docs/SECURITY.md`
describe this promise, and `packages/crypto/` implements it with WebCrypto.
The server still needs routing data such as members, sequence numbers and
sender ids to order and authorise messages.

## Decision
The browser seals content with `@rtc/crypto`. It uses ECDH P-256 for key
agreement, HKDF-SHA256 for key derivation, AES-256-GCM for encryption and
per-sender ECDSA signatures for authorship. The server stores each result as a
`CipherEnvelope` and never interprets it. The shared algorithm label is `RTC/v1`.

## Alternatives Considered
### Alternative 1: Encrypt at rest with server-held keys
- **Pros**: The server can search and show previews.
- **Cons**: The server and its operators can read all content.
- **Why not**: The product promise is that they cannot. `apps/server/src/crypto/sealedField.ts` protects only some stored fields, with server keys.

### Alternative 2: Searchable or deterministic encryption
- **Pros**: Allows server-side search.
- **Cons**: Leaks word frequency. `docs/ARCHITECTURE.md` says it is broken by frequency analysis.
- **Why not**: The repository chose client-side search over a decrypted local index.

### Alternative 3: Server-side antivirus on attachments
- **Pros**: Catches malware in uploaded files.
- **Cons**: The server would need to read the file.
- **Why not**: `README.md` says the team chose end-to-end encrypted files over server-side antivirus.

### Alternative 4: Hand-rolled double ratchet or MLS
- **Pros**: Forward secrecy within a conversation.
- **Cons**: Hand-rolled protocols are risky. MLS is complex.
- **Why not**: `README.md` lists a double ratchet as deliberately not built, and names MLS as the upgrade path.

## Consequences
### Positive
- A database leak exposes ciphertext and routing metadata, not message text.
- Tests check that the server stores only ciphertext and that a group member cannot forge another member's messages.

### Negative
- No server-side search and no message previews on the conversation list.
- A forgotten password loses history unless the user kept the recovery code.
- The server still serves the JavaScript, so a compromised server could change the code the browser runs. `README.md` names this limit.

### Risks
- Routing metadata (members, timestamps, sender ids) stays visible to the server.
- Keys are one per account, not per device, so a lost device forces a rekey.
