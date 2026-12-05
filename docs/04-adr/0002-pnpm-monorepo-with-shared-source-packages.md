---
status: accepted
date: 2026-08-20
decision-makers: project maintainers
---

# Use a pnpm monorepo with shared packages consumed as source

## Context and Problem Statement

The browser and the server must agree on one wire contract: event names, Zod schemas, limits and the cryptographic algorithms. The same crypto code also runs in the seed script on the server. Keeping these in separate copies would let them drift apart. How should the code be laid out so both sides share one contract?

## Decision Drivers

* One contract and one crypto implementation for the browser and the server.
* No release or build step between the packages during development.
* The repository rules require pnpm.

## Considered Options

* pnpm workspace with four packages, shared code consumed as source
* Separate repositories with published packages
* Shared packages built to `dist` before use
* npm or yarn workspaces

## Decision Outcome

Chosen option: "pnpm workspace with four packages, shared code consumed as source", because it keeps one schema and one crypto implementation for both sides, and needs no release or build step between the packages.

The four packages are `apps/server`, `apps/web`, `packages/shared` and `packages/crypto`. Internal packages depend on each other with `workspace:*`.

### Consequences

* Good, because the client and the server import one schema and one crypto implementation.
* Good, because type errors across the wire show up in `pnpm typecheck`.
* Bad, because consumers must run TypeScript or a bundler that reads `.ts` source. Vite, `tsx` and `tsup` do this.
* Bad, because each package keeps explicit `.js` extensions in its import specifiers, as ESM requires.
* Bad, because a change to `packages/shared` affects both apps at once.

### Confirmation

`pnpm-workspace.yaml` lists the workspace packages, the root `package.json` pins `pnpm@10.5.1`, and the entry files `packages/shared/src/index.ts` and `packages/crypto/src/index.ts` are exported directly. The shared schema tests in `packages/shared/src/schemas/schemas.test.ts` cover the contract.

## Pros and Cons of the Options

### Separate repositories with published packages

* Good, because each part can version on its own.
* Bad, because every shared change needs a release and a version bump before the other side can use it (inferred).
* Bad, because the two sides change together and the project is one course deliverable (inferred).

### Shared packages built to `dist` before use

* Good, because consumers see compiled output and ordinary package exports.
* Bad, because build order must be managed, and a stale `dist` folder can hide changes. `docs/ARCHITECTURE.md` states this trade-off.

### npm or yarn workspaces

* Good, because most JavaScript developers know them.
* Bad, because the repository rules require pnpm (`CLAUDE.md`). The `Dockerfile` enables pnpm through corepack.

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `pnpm-workspace.yaml`, `package.json`, `packages/shared/src/index.ts`, `packages/crypto/src/index.ts`, `Dockerfile`. The first of these files was added in commit `a993aa1` on 2026-08-20. The original reasoning was not recorded; points marked (inferred) are reconstructed.
