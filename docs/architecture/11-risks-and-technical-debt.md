# 11. Risks and technical debt

Each risk has a suggested mitigation. Items marked `(from README)` are limits
the repository already states. The rest were found by reading the code.

## Risks found in the code

| ID | Risk | Evidence | Suggested mitigation |
|----|------|----------|----------------------|
| R-01 | A real `.env` file could be committed by mistake. `.gitignore` ignores `.env.*.local` and allows `.env.example`, but has no rule for plain `.env` | `.gitignore` | Add a `.env` line to `.gitignore` before the next commit. Check `git status` before each commit |
| R-02 | Demo accounts with a publicly documented password are enabled in the hosting blueprint | `render.yaml` sets `DEMO_MODE` to `true`. `README.md` documents the demo logins. `apps/server/src/config/env.ts` gives `SEED_PASSWORD` a fixed default | Set `DEMO_MODE` to `false` for any deployment that holds real accounts, and set `SEED_PASSWORD` to a private value |
| R-03 | The user directory lists every account to any signed-in user (from README) | `apps/server/src/http/routes/users.routes.ts` | Add invitations or scoped search before real use |
| R-04 | Single server instance. Socket registries and rate limits are in memory | `apps/server/src/realtime/buckets.ts`, `README.md` | Add the Redis Socket.IO adapter and a Redis-backed rate limit store |
| R-05 | Calls cap at four participants, and the cap differs between client and server. The server reads `MAX_CALL_PARTICIPANTS`, which accepts 2 to 8. The client reads `CALL.MAX_PARTICIPANTS`, which is 4 | `apps/server/src/config/env.ts`, `packages/shared/src/constants.ts`, `apps/web/src/rtc/MeshManager.ts` | Send the cap from the server in the call description and use it on the client, or limit the env range to 4 |
| R-06 | Without TURN, some calls fail behind symmetric NAT. `README.md` estimates 10 to 20 percent of real-world calls (from README) | `README.md`, `docker-compose.yml` | Deploy the `coturn` profile with a secret, and check relay mode |
| R-07 | Calls reveal each participant's IP address to the others (from README) | `docs/WEBRTC.md` | Offer relay-only mode as the default for sensitive calls. Relay-only mode exists in `apps/web/src/rtc/PeerLink.ts` |
| R-08 | MongoDB runs standalone, so there are no transactions and sequence numbers can have gaps (from README) | `docker-compose.yml`, `docs/RELIABILITY.md` | Run a replica set if transactions are needed. The protocol is gap-tolerant |
| R-09 | The server serves the JavaScript, so a compromised server could change the client code (from README) | `apps/server/src/app.ts` | Publish hashes of the built assets, or use a separate verified distribution channel |
| R-10 | There is no forward secrecy within a key epoch, and one identity key per account (from README) | `docs/SECURITY.md` | Rekey on membership change (already done). Consider a double ratchet or MLS later |
| R-11 | Trusted Types run in report-only mode | `apps/server/src/http/security.ts` | Move to enforcement after the reports are clean |
| R-12 | No CI workflow is in the repository, so tests run only when a developer runs them | Repository listing (no `.github` folder) | Add a workflow that runs `pnpm typecheck`, `pnpm lint` and `pnpm test` |
| R-13 | The README test count (178) does not match the static count of test cases (165). The count was not run | `README.md`, test files | Update the README after running `pnpm test` |
| R-14 | The free hosting tier sleeps after about 15 minutes idle (from README) | `render.yaml`, `README.md` | Use a paid plan or a keep-alive, if the demo needs fast first responses |
| R-15 | Root-level documents outside `docs/` (for example `ARCHITECTURE.md`, `CLAUDE.md` and short `Server-*.md` and `Web-*.md` files) overlap with `docs/`. They were not read in full for this work | Repository listing | Decide which set is the source of truth and link the other from it |

## Technical debt

- The `CALL.MAX_PARTICIPANTS` constant and the environment setting are two sources for one limit (R-05).
- Tests use an in-memory MongoDB. This is fast but may hide index behaviour that only shows at volume. `docs/ARCHITECTURE.md` describes the boot-time index log as the guard against this.
