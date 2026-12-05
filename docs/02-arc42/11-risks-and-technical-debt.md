# 11. Risks and technical debt

This section lists the real risks and debt found in the code and the repository, highest priority first. Items marked `(from README)` are limits the repository already states. Nothing here gives a secret's value.

## Risks

| ID | Risk or debt | Evidence | Impact | Suggested mitigation |
|----|--------------|----------|--------|----------------------|
| R-01 | A real `.env` file could be committed by mistake. `.gitignore` ignores `.env.*.local` and allows `.env.example`, but it has no rule for a plain `.env` file | `.gitignore` | High: a secret could reach the history | Add a `.env` line to `.gitignore`. Check `git status` and the staged files before each commit |
| R-02 | Demo accounts with a publicly documented password are enabled in the hosting blueprint. The server has a default for the demo password (`SEED_PASSWORD`) | `render.yaml` sets `DEMO_MODE` to `true`. `README.md` documents the demo logins. `apps/server/src/config/env.ts` gives `SEED_PASSWORD` a default | High for any deployment with real accounts | Set `DEMO_MODE` to `false` for any deployment that holds real accounts. Set `SEED_PASSWORD` to a private value |
| R-16 | The commit history contains injected code that was later removed. Commit `d954982` removes a remote-code loader. Commit `e858816` removes injected files: an `init` script at the root and in `apps/web` and `apps/server`, and a `.vscode/tasks.json` file. Both commits also changed `package.json` scripts. The current tree has no such files, and `package.json` has no install-time lifecycle script | Git history (`git show --stat e858816 d954982`); `package.json` in the current tree | High: anyone who cloned or ran earlier versions may have run that code | Check the history before running any clone. Install with lifecycle scripts disabled. Review `package.json` scripts before each `pnpm` run |
| R-03 | The user directory lists every account to any signed-in user (from README) | `apps/server/src/http/routes/users.routes.ts` | Medium: account existence is visible to every member | Add invitations or a scoped search before real use |
| R-04 | Single server instance. Socket registries and rate limits are in memory | `apps/server/src/realtime/buckets.ts`, `README.md` | Medium: a second instance breaks presence, calls and limits | Add the Redis Socket.IO adapter and a Redis-backed rate limit store |
| R-05 | Calls cap at four participants, and the cap differs between client and server. The server reads `MAX_CALL_PARTICIPANTS`, which accepts 2 to 8. The client reads `CALL.MAX_PARTICIPANTS`, which is 4 | `apps/server/src/config/env.ts`, `packages/shared/src/constants.ts`, `apps/web/src/rtc/MeshManager.ts` | Medium: a setting above 4 breaks the client's assumptions | Send the cap from the server in the call description and use it on the client, or limit the env range to 4 |
| R-06 | Without TURN, some calls fail behind symmetric NAT. `README.md` estimates 10 to 20 percent of real-world calls (from README) | `README.md`, `docker-compose.yml` | Medium: calls fail for some users | Deploy the `coturn` profile with a secret, and check relay mode |
| R-07 | Calls reveal each participant's IP address to the others (from README) | `docs/WEBRTC.md` | Medium: privacy for call participants | Offer relay-only mode as the default for sensitive calls. Relay-only mode exists in `apps/web/src/rtc/PeerLink.ts` |
| R-08 | MongoDB runs standalone, so there are no transactions and sequence numbers can have gaps (from README) | `docker-compose.yml`, `docs/RELIABILITY.md` | Low: the protocol tolerates gaps | Run a replica set if transactions are needed |
| R-09 | The server serves the JavaScript, so a compromised server could change the client code (from README) | `apps/server/src/app.ts` | High in theory, limited by the design | Publish hashes of the built assets, or use a separate verified distribution channel |
| R-10 | No forward secrecy within a key epoch, and one identity key per account (from README) | `docs/SECURITY.md` | Medium: a stolen key exposes the epoch's messages | Rekey on membership change (already done). Consider a double ratchet or MLS later |
| R-11 | Trusted Types run in report-only mode | `apps/server/src/http/security.ts` | Low: DOM XSS sinks are not blocked | Move to enforcement after the reports are clean |
| R-12 | No CI workflow is in the repository, so tests run only when a developer runs them | Repository listing (no `.github` folder) | Medium: regressions are caught late | Add a workflow that runs `pnpm typecheck`, `pnpm lint` and `pnpm test` |
| R-13 | The README test count (178) does not match the static count of test cases (165). The count was not run | `README.md`, test files | Low: documentation accuracy | Update the README after running `pnpm test` |
| R-14 | The free hosting tier sleeps after about 15 minutes idle (from README) | `render.yaml`, `README.md` | Low: a slow first request | Use a paid plan or a keep-alive, if the demo needs fast first responses |
| R-15 | Root-level documents outside `docs/` overlap with the documents in `docs/` (for example the root `ARCHITECTURE.md`, `CLAUDE.md`, and the short `Server-*`, `Web-*`, `Shared.md` and `Crypto.md` files). The root files were not read for this update | Repository listing | Low: two sources can disagree | Decide which set is the source of truth and link the other from it |

## Technical debt

- The `CALL.MAX_PARTICIPANTS` constant and the environment setting are two sources for one limit (R-05).
- Tests use an in-memory MongoDB. This is fast, but it may hide index behaviour that shows only at volume. `docs/ARCHITECTURE.md` describes the boot-time index log as the guard against this.
- The `docs/` reference documents and these arc42 pages describe the same design. Keep the facts in one place and link them.

**Evidence:** `.gitignore`, `render.yaml`, `README.md`, `docker-compose.yml`, `package.json`, `apps/server/src/config/env.ts`, `apps/server/src/http/security.ts`, `apps/server/src/http/routes/users.routes.ts`, `apps/server/src/realtime/buckets.ts`, `packages/shared/src/constants.ts`, `apps/web/src/rtc/MeshManager.ts`, `docs/WEBRTC.md`, `docs/SECURITY.md`
