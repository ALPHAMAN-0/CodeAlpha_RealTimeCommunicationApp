# ADR-0003: Serve the API and the web app from one origin

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

## Context
The app uses a refresh cookie, a CSRF cookie and a Content Security Policy
that allows only `'self'`. Cookies named with the `__Host-` prefix need the `Secure` attribute,
a root path and no `Domain` attribute. Cross-site cookies need `SameSite=none`, which the
code avoids by default. `apps/server/src/http/security.ts` and
`apps/server/src/app.ts` both assume a single origin. `README.md` notes that
Vercel cannot host the Socket.IO backend.

## Decision
One Express process serves the REST API, the Socket.IO endpoint and the built
single-page app. It does this when `SERVE_STATIC=true`, and the Docker image
sets that value. The app runs at one origin, and `COOKIE_SAMESITE` defaults to `strict`.

## Alternatives Considered
### Alternative 1: Static web app on a separate host, API on another host
- **Pros**: The front end can use a CDN and the API can scale on its own.
- **Cons**: Cookies become cross-site, so `SameSite=none`, `Secure` and partitioned cookies are needed. The CSP needs exceptions for the API origin.
- **Why not**: The code supports this split as a configuration change, but the documented default avoids it. `env.ts` requires an `https` origin for `COOKIE_SAMESITE=none`.

### Alternative 2: Vercel for the front end and the backend together
- **Pros**: Simple hosting for static pages.
- **Cons**: Vercel serverless functions have no long-lived WebSocket connections, and its rewrites do not proxy an HTTP upgrade.
- **Why not**: Socket.IO cannot run there, as `README.md` and `render.yaml` explain.

## Consequences
### Positive
- Cookies use the strictest settings without exceptions.
- The CSP stays `'self'` only in production.
- One container and one port serve everything.

### Negative
- The API process must also serve static files. A CDN cannot be placed in front of the HTML without extra work.
- A split deployment needs a different cookie policy and HTTPS.

### Risks
- Misconfigured `APP_ORIGIN` or `ALLOWED_ORIGINS` breaks login. `env.ts` prints a warning when a production origin is not `https`.
