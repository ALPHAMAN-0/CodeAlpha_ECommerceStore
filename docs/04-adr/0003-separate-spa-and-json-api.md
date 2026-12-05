---
status: accepted
date: 2026-08-08
decision-makers: project maintainers
---

# Separate the React app and the JSON API

## Context and Problem Statement

The client and the server live in two folders (`client/` and `server/`), each with its own
`package.json`. The client is a single page app that uses client-side routes such as `/orders`.
The API lives under `/api`. `DEPLOY.md` deploys the two parts to different hosts. The server must
therefore accept requests from a different origin, and the client needs the API address at build
time. How should the client and the API be split?

## Decision Drivers

* The two parts deploy to different hosts (`DEPLOY.md`).
* Client-side cart and sign-in logic should stay in the browser (inferred).

## Considered Options

* Server-rendered pages from Express
* Express serves the built client from the same host
* A React single page app that calls a separate JSON API

## Decision Outcome

Chosen option: "A React single page app that calls a separate JSON API", because the two parts can
then be deployed separately, and the API can be used by other clients without change.

### Consequences

* Good, because the client and the server can be deployed separately.
* Good, because the API can be used by other clients without change.
* Bad, because CORS must be set. `server/app.js` reads the allowed origin from `CLIENT_URL`.
* Bad, because `VITE_API_URL` is fixed at build time. Changing the API address needs a new client build (`client/src/api/axiosClient.js`).

### Confirmation

`client/src/api/axiosClient.js` sends requests to `VITE_API_URL`. `server/app.js` mounts the
routers under `/api` and sends no HTML. A change that puts the pages back on the server needs a
new ADR.

## Pros and Cons of the Options

### Server-rendered pages from Express

* Good, because one host and no CORS setup.
* Bad, because the server renders each page, and client-side cart and sign-in logic would be harder to keep (inferred).
* Neutral, because the repository does not say why it was not chosen (inferred).

### Express serves the built client from the same host

* Good, because one deploy and one origin.
* Bad, because the API and the static files share one process and one release cycle (inferred).
* Neutral, because the repository does not say why the split was chosen; `DEPLOY.md` hosts the two parts on separate services (inferred).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence:
`client/package.json`, `server/package.json`, `server/app.js`, `client/src/api/axiosClient.js`,
`DEPLOY.md`. The first commit that adds both packages is dated 2026-08-08. The original reasoning
was not recorded; points marked (inferred) are reconstructed.

Risk: a wrong `CLIENT_URL` on the server blocks the browser from calling the API. `DEPLOY.md`
tells the reader to set it last.
