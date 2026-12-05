# ADR-0002: Use a pnpm monorepo with shared packages consumed as source

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

## Context
The browser and the server must agree on one wire contract: event names, Zod
schemas, limits and the cryptographic algorithms. The same crypto code also
runs in the seed script on the server. Keeping these in separate copies would
let them drift apart. The root `package.json` pins `pnpm@10.5.1`, and
`pnpm-workspace.yaml` lists the workspace packages.

## Decision
We use a pnpm workspace with four packages: `apps/server`, `apps/web`,
`packages/shared` and `packages/crypto`. Internal packages depend on each other
with `workspace:*`, and `@rtc/shared` and `@rtc/crypto` export their
entry files directly (`packages/shared/src/index.ts` and `packages/crypto/src/index.ts`), with no build step in between.

## Alternatives Considered
### Alternative 1: Separate repositories with published packages
- **Pros**: Each part versions on its own.
- **Cons**: Every shared change needs a release and a version bump before the other side can use it.
- **Why not**: (inferred) The two sides change together, and the project is a single course deliverable.

### Alternative 2: Shared packages built to `dist` before use
- **Pros**: Consumers see compiled output and ordinary package exports.
- **Cons**: Build order must be managed, and stale `dist` folders can hide changes.
- **Why not**: `docs/ARCHITECTURE.md` states this trade-off directly and avoids it by importing source.

### Alternative 3: npm or yarn workspaces
- **Pros**: Familiar to most JavaScript developers.
- **Cons**: The repository's own rules require pnpm.
- **Why not**: The `CLAUDE.md` rules say pnpm only, and the Dockerfile enables pnpm through corepack.

## Consequences
### Positive
- Client and server import one schema and one crypto implementation.
- Type errors across the wire show up in `pnpm typecheck`.

### Negative
- Consumers must run TypeScript or a bundler that reads `.ts` source. Vite, `tsx` and `tsup` do this.
- Each package must keep its import specifiers as `.js` extensions because of ESM.

### Risks
- A change to `packages/shared` affects both apps at once. The shared schema tests in `packages/shared/src/schemas/schemas.test.ts` cover the contract.
