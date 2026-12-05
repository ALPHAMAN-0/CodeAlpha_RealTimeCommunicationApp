---
status: accepted
date: 2026-08-20
decision-makers: project maintainers
---

# Encrypt content in the browser; the server stores ciphertext

## Context and Problem Statement

The product promise is that the server can read none of the content it handles. Messages, attachment filenames, whiteboard strokes and group titles are that content. The server still needs routing data, such as members, sequence numbers and sender ids, to order and authorise messages. Where should content be encrypted, and who holds the keys?

## Decision Drivers

* The server and its operators must not be able to read content, even if the server is compromised.
* Authorship of group messages must be provable.
* Browsers must be able to do the cryptography with WebCrypto.

## Considered Options

* Encrypt content in the browser; the server stores ciphertext
* Encrypt at rest with server-held keys
* Searchable or deterministic encryption
* Server-side antivirus on attachments
* A hand-rolled double ratchet or MLS

## Decision Outcome

Chosen option: "Encrypt content in the browser; the server stores ciphertext", because it is the only option in which a database leak or a compromised server does not expose message text.

The browser seals content with `@rtc/crypto`. It uses ECDH P-256 for key agreement, HKDF-SHA256 for key derivation, AES-256-GCM for encryption and per-sender ECDSA signatures for authorship. The server stores each result as a `CipherEnvelope` and does not interpret it. The algorithm label shared by both sides is `RTC/v1`.

### Consequences

* Good, because a database leak exposes ciphertext and routing metadata, not message text.
* Good, because tests check that the server stores only ciphertext and that a group member cannot forge another member's messages.
* Bad, because there is no server-side search and no message previews on the conversation list.
* Bad, because a forgotten password loses history unless the user kept the recovery code.
* Bad, because the server still serves the JavaScript, so a compromised server could change the code the browser runs. `README.md` names this limit.
* Bad, because routing metadata (members, timestamps, sender ids) stays visible to the server.
* Bad, because keys are one per account, not per device, so a lost device forces a rekey.

### Confirmation

`packages/crypto/src/messaging.test.ts` tests that a group member cannot forge another member's message. `apps/server/src/__tests__/chat.integration.test.ts` tests that the stored message holds only the envelope. `packages/crypto/src/group.ts` and `packages/crypto/src/dm.ts` hold the sealing code. A change that stores plaintext content should fail these tests and fail review.

## Pros and Cons of the Options

### Encrypt at rest with server-held keys

* Good, because the server can search and show previews.
* Bad, because the server and its operators can read all content. The product promise rules this out.
* Neutral, because `apps/server/src/crypto/sealedField.ts` seals only some stored fields, with server keys.

### Searchable or deterministic encryption

* Good, because it allows server-side search.
* Bad, because it leaks word frequency. `docs/ARCHITECTURE.md` says it is broken by frequency analysis.

### Server-side antivirus on attachments

* Good, because it catches malware in uploaded files.
* Bad, because the server would need to read the file. `README.md` says the team chose encrypted files over server-side antivirus.

### A hand-rolled double ratchet or MLS

* Good, because it gives forward secrecy within a conversation.
* Bad, because hand-rolled protocols are risky, and MLS is complex. `README.md` lists a double ratchet as deliberately not built and names MLS as the upgrade path.

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `packages/crypto/src/aead.ts`, `packages/crypto/src/dm.ts`, `packages/crypto/src/group.ts`, `apps/server/src/crypto/sealedField.ts`, `apps/server/src/db/models/message.model.ts`, `docs/SECURITY.md`. The first of these files was added in commit `a993aa1` on 2026-08-20. The original reasoning was not recorded; points marked (inferred) are reconstructed.
