---
status: accepted
date: 2026-08-20
decision-makers: project maintainers
---

# Serve the API and the web app from one origin

## Context and Problem Statement

The app uses a refresh cookie, a CSRF cookie and a Content Security Policy that allows only `'self'`. Cookies named with the `__Host-` prefix need the `Secure` attribute, a root path and no `Domain` attribute. Cross-site cookies need `SameSite=none`. Should the API and the web app run on one origin, or on two hosts?

## Decision Drivers

* Strict cookie settings without exceptions.
* A Content Security Policy that stays `'self'` only.
* A simple deployment with one container and one port.

## Considered Options

* One Express process serves the REST API, the Socket.IO endpoint and the built single-page app, on one origin
* Static web app on a separate host, API on another host
* Vercel for the front end and the backend together

## Decision Outcome

Chosen option: "One Express process serves the REST API, the Socket.IO endpoint and the built single-page app, on one origin", because strict cookies and a self-only policy then work without exceptions, and one container serves everything.

The process serves the built app when `SERVE_STATIC=true`, and the Docker image sets that value. `COOKIE_SAMESITE` defaults to `strict`.

### Consequences

* Good, because cookies use the strictest settings without exceptions.
* Good, because the production CSP stays `'self'` only.
* Good, because one container and one port serve everything.
* Bad, because the API process must also serve static files, so a CDN cannot sit in front of the HTML without extra work.
* Bad, because a split deployment needs a different cookie policy and HTTPS.

### Confirmation

`apps/server/src/app.ts` mounts the API and the static files in one Express app, and `apps/server/src/http/security.ts` sets the CSP. `apps/server/src/config/env.ts` refuses `COOKIE_SAMESITE=none` unless the origin is `https`. The `Dockerfile` sets `SERVE_STATIC=true`.

## Pros and Cons of the Options

### Static web app on a separate host, API on another host

* Good, because the front end can use a CDN and the API can scale on its own.
* Bad, because cookies become cross-site, so `SameSite=none`, `Secure` and partitioned cookies are needed, and the CSP needs exceptions for the API origin.
* Neutral, because the code can support this split as a configuration change, but the documented default avoids it.

### Vercel for the front end and the backend together

* Good, because it is simple hosting for static pages.
* Bad, because Vercel serverless functions have no long-lived WebSocket connections, and its rewrites do not proxy an HTTP upgrade. Socket.IO cannot run there (`README.md`, `render.yaml`).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `apps/server/src/app.ts`, `apps/server/src/http/security.ts`, `apps/server/src/config/env.ts`, `Dockerfile`, `render.yaml`. The first of these files was added in commit `a993aa1` on 2026-08-20. The original reasoning was not recorded; points marked (inferred) are reconstructed.
