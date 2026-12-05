---
status: accepted
date: 2026-08-20
decision-makers: project maintainers
---

# Register every Socket.IO event through one typed wrapper

## Context and Problem Statement

The real-time API has many events: messages, receipts, typing, presence, calls, files, the whiteboard and epochs. Each needs the same checks: rate limit, payload validation, token freshness, room membership and the joined room. If each handler wrote these checks itself, one handler could skip one of them without anyone noticing. How should the server make sure every event gets the same checks?

## Decision Drivers

* Every socket event must pass the same authorisation checks, in the same order.
* A new event should be hard to add without the checks.
* Validation rules should be the same for client and server.

## Considered Options

* One wrapper, `defineHandler`, that every event is registered through
* Each handler performs its own checks inline
* Socket.IO middleware (`socket.use`) that checks every incoming event

## Decision Outcome

Chosen option: "One wrapper, `defineHandler`, that every event is registered through", because one code path applies the checks in a fixed order, and a handler that bypasses it is easy to spot in review.

The wrapper, in `apps/server/src/realtime/handler.ts`, runs in this order: rate limit, Zod validation, token not expired, membership in the database, joined room in memory, optional serialisation, the handler, error shaping, and the acknowledgement. Every client-to-server event takes `(payload, ack)` and uses a `.strict()` schema.

### Consequences

* Good, because the order of checks is written once, and it is the same for every event.
* Good, because a test fails if a declared event is not registered through the wrapper.
* Bad, because every new event must go through the wrapper, which adds a little ceremony.
* Bad, because the wrapper is a single point of failure: a bug in it affects every event.

### Confirmation

`apps/server/src/__tests__/realtime.integration.test.ts` checks that every event in the shared event list is registered through `defineHandler`. The event names and payload types are in `packages/shared/src/events/`.

## Pros and Cons of the Options

### Each handler performs its own checks inline

* Good, because each handler is self-contained.
* Bad, because a check can be forgotten in one handler, and the order can differ between handlers.

### Socket.IO middleware that checks every incoming event

* Good, because one hook covers all events.
* Neutral, because it runs before the per-event schema and membership checks are known, so the per-event logic would still need a second place (inferred).

## More Information

Backfilled on 2026-12-06 from the code. Evidence: `apps/server/src/realtime/handler.ts`, `apps/server/src/realtime/handlers/index.ts`, `apps/server/src/__tests__/realtime.integration.test.ts`, `packages/shared/src/events/client-to-server.ts`. `handler.ts` was added in commit `a993aa1` on 2026-08-20. The original reasoning was not recorded; points marked (inferred) are reconstructed. This record was not in the earlier set; it was added because the code shows a decision that the architecture text described but no record covered.
