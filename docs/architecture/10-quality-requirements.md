# 10. Quality requirements

## Quality tree

```mermaid
flowchart LR
    Q["Quality"]
    Q --> C["Confidentiality"]
    Q --> I["Integrity and authorisation"]
    Q --> R["Reliability"]
    Q --> S["Security hardening"]
    Q --> M["Maintainability"]
    Q --> D["Deployability"]
    C --> C1["Server cannot read content"]
    I --> I1["Every socket event checked"]
    I --> I2["Forged group messages rejected"]
    R --> R1["Retried send stored once"]
    R --> R2["Messages shown in order"]
    S --> S1["Argon2id passwords"]
    S --> S2["Rotating refresh tokens"]
    M --> M1["Shared contract and schemas"]
    D --> D1["One container, one origin"]
```

## Quality scenarios

Each scenario uses a number from the code or the docs. Where the repository
gives no target, the scenario says so.

| ID | Quality | Scenario | Measure in the code | Evidence |
|----|---------|----------|---------------------|----------|
| QS-01 | Confidentiality | A database administrator reads a message document | The document holds an envelope, a sequence number and a sender id, with no plaintext | `apps/server/src/__tests__/chat.integration.test.ts` (test "stores only ciphertext") |
| QS-02 | Integrity | A group member tries to send a message as another member | The message is rejected because its signature does not match the sender | `packages/crypto/src/messaging.test.ts` (test "stops one member forging a message as another") |
| QS-03 | Reliability | A client retries a send after a timeout, twice at once | One stored row and one broadcast | `apps/server/src/__tests__/chat.integration.test.ts` (test "collapses CONCURRENT retries of the same clientMsgId") |
| QS-04 | Security | A caller sends a file with a truncated or reordered chunk | Decryption fails | `packages/crypto/src/file.test.ts` |
| QS-05 | Performance | A call with a fifth participant joins | The server refuses the join with `ROOM_FULL` when the cap of 4 is reached | `apps/server/src/__tests__/realtime.integration.test.ts` (test "enforces the mesh participant cap") |
| QS-06 | Scalability | Two server instances run behind a load balancer | Not met. Socket registries and rate limits are in memory, so a Redis adapter is needed. Target not set in the repository | `README.md`, [11-risks-and-technical-debt.md](11-risks-and-technical-debt.md) |
| QS-07 | Availability | The Render free instance sleeps | The first request takes 30 to 50 seconds after a cold start, per `README.md`. No target set | `render.yaml` |
| QS-08 | Security | A login is tried many times | 10 attempts per IP and 5 per account in 15 minutes. Account limit uses the blind index | `apps/server/src/http/security.ts` |

## Limits that act as quality measures

| Limit | Value | Source |
|-------|-------|--------|
| Upload size | 25 MiB by default | `MAX_UPLOAD_BYTES` in `apps/server/src/config/env.ts` |
| Message text | 4,000 characters | `packages/shared/src/constants.ts` |
| Access token lifetime | 600 seconds by default | `apps/server/src/config/env.ts` |
| Refresh token lifetime | 14 days idle, 30 days absolute | `apps/server/src/config/env.ts` |
| Socket frame | 1 MiB | `packages/shared/src/constants.ts` |
| Whiteboard operations kept per board | 10,000 | `packages/shared/src/constants.ts` |
