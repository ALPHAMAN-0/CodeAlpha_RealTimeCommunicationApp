# 10. Quality requirements

This section ranks the quality goals from [§1](01-introduction-and-goals.md) and gives a scenario for each one. A measure is written only where the repository states one. Otherwise the scenario says `Target not defined`.

## Quality tree

```mermaid
flowchart LR
    Q["Quality"]
    Q --> C["Confidentiality"]
    Q --> I["Integrity and authorisation"]
    Q --> R["Reliability"]
    Q --> S["Security hardening"]
    Q --> M["Maintainability"]
    Q --> D["Installability"]
    C --> C1["Server cannot read content (QS-01)"]
    I --> I1["Every socket event checked (QS-02, QS-05)"]
    I --> I2["Forged group messages rejected (QS-02)"]
    R --> R1["Retried send stored once (QS-03)"]
    R --> R2["Messages shown in order (NFR-09)"]
    S --> S1["Argon2id passwords (QS-08)"]
    S --> S2["Rotating refresh tokens (FR-11)"]
    S --> S3["Truncated file fails to open (QS-04)"]
    M --> M1["Shared contract and schemas (NFR-04)"]
    D --> D1["One container, one origin (QS-07)"]
```

## Quality scenarios

| ID | Quality | Scenario | Measure in the code | Related requirement | Evidence |
|----|---------|----------|---------------------|---------------------|----------|
| QS-01 | Confidentiality | A database administrator reads a message document | The document holds an envelope, a sequence number and a sender id, with no plaintext | NFR-01 ([RTM](../05-rtm/README.md#non-functional-requirements)) | `apps/server/src/__tests__/chat.integration.test.ts` (test "stores only ciphertext") |
| QS-02 | Integrity | A group member tries to send a message as another member | The message is rejected, because its signature does not match the sender | NFR-02 ([RTM](../05-rtm/README.md#non-functional-requirements)) | `packages/crypto/src/messaging.test.ts` (test "stops one member forging a message as another") |
| QS-03 | Reliability | A client retries a send after a timeout, twice at once | One stored row and one broadcast | NFR-03 ([RTM](../05-rtm/README.md#non-functional-requirements)) | `apps/server/src/__tests__/chat.integration.test.ts` (test "collapses CONCURRENT retries of the same clientMsgId") |
| QS-04 | Security | A caller sends a file with a truncated or reordered chunk | Decryption fails | FR-08 ([RTM](../05-rtm/README.md#functional-requirements)) | `packages/crypto/src/file.test.ts` |
| QS-05 | Authorisation | A fifth participant joins a call | The server refuses the join with `ROOM_FULL` when the cap of 4 is reached. Target: 4 by default, 2 to 8 by setting | FR-06 ([RTM](../05-rtm/README.md#functional-requirements)) | `apps/server/src/__tests__/realtime.integration.test.ts` (test "enforces the mesh participant cap") |
| QS-06 | Scalability | Two server instances run behind a load balancer | Not met. Socket registries and rate limits are in memory, so a Redis adapter is needed. Target not defined | Not applicable: not a stated requirement | `README.md`, [§11](11-risks-and-technical-debt.md) R-04 |
| QS-07 | Installability | The Render free instance sleeps | The first request takes 30 to 50 seconds after a cold start, per `README.md`. Target not defined | Not applicable: no stated requirement yet (see the [RTM gaps](../05-rtm/README.md#gaps)) | `render.yaml` |
| QS-08 | Security | A login is tried many times | 10 attempts per IP and 5 per account in 15 minutes | NFR-05 ([RTM](../05-rtm/README.md#non-functional-requirements)) | `apps/server/src/http/security.ts` |

## Limits that act as quality measures

| Limit | Value | Source |
|-------|-------|--------|
| Upload size | 25 MiB by default | `MAX_UPLOAD_BYTES` in `apps/server/src/config/env.ts` |
| Message text | 4,000 characters | `packages/shared/src/constants.ts` |
| Access token lifetime | 600 seconds by default | `apps/server/src/config/env.ts` |
| Refresh token lifetime | 14 days idle, 30 days absolute | `apps/server/src/config/env.ts` |
| Socket frame | 1 MiB | `packages/shared/src/constants.ts` |
| Whiteboard operations kept per board | 10,000 | `packages/shared/src/constants.ts` |

**Evidence:** `apps/server/src/http/security.ts`, `apps/server/src/config/env.ts`, `packages/shared/src/constants.ts`, `apps/server/src/__tests__/realtime.integration.test.ts`, `apps/server/src/__tests__/chat.integration.test.ts`, `packages/crypto/src/messaging.test.ts`, `packages/crypto/src/file.test.ts`, `render.yaml`
