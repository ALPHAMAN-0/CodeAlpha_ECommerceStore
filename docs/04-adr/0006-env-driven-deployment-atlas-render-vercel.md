---
status: accepted
date: 2026-08-20
decision-makers: project maintainers
---

# Deploy with environment variables to Atlas, Render and Vercel

## Context and Problem Statement

The app has three parts: a database, an API and a static client. `DEPLOY.md` says the project
should run on free tiers. The API address, the allowed origin, the database address and the token
secret all differ between a laptop and a hosted setup. The guide says that deploying is
"configuration, not code changes". Where should each part run, and how is each one configured?

## Decision Drivers

* Free tiers only (`DEPLOY.md`).
* Changing a host should not need a code change.

## Considered Options

* One container image run on a single host
* A managed platform for the whole app
* Hard-coded deployment addresses
* MongoDB Atlas, a Render web service and Vercel, with every host-specific value read from environment variables

## Decision Outcome

Chosen option: "MongoDB Atlas, a Render web service and Vercel, with every host-specific value read
from environment variables", because all three have free tiers, and a move to another host needs
only configuration changes.

### Consequences

* Good, because local and hosted setups use the same code.
* Good, because each part can be moved to a different host by changing settings.
* Bad, because `VITE_API_URL` is set at build time, so a change to the API address needs a new client build.
* Bad, because free tiers have cold starts. `DEPLOY.md` says the first request can take about 50 seconds after idle.

### Confirmation

`server/config/db.js` reads `MONGODB_URI`, `server/app.js` reads `CLIENT_URL`, and
`client/src/api/axiosClient.js` reads `VITE_API_URL` and fails the production build when it is
missing. `client/vercel.json` and `DEPLOY.md` set the hosting. The repository has no Dockerfile.

## Pros and Cons of the Options

### One container image run on a single host

* Good, because one artifact and one place to run it.
* Bad, because it needs a container build and a host that runs containers.
* Neutral, because the repository has no Dockerfile, and Docker Compose is used only for the local database (inferred).

### A managed platform for the whole app

* Good, because fewer services to manage.
* Bad, because it is not named in the repository, and pricing and free-tier limits would need checking.
* Neutral, because the repository does not say why it was not chosen (inferred). The guide was written around free tiers.

### Hard-coded deployment addresses

* Good, because nothing to set.
* Bad, because code changes for every host.
* Neutral, because the code reads `CLIENT_URL`, `VITE_API_URL` and `MONGODB_URI` from the environment, so this was not chosen.

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `DEPLOY.md`,
`client/vercel.json`, `server/config/db.js`, `server/app.js`, `client/src/api/axiosClient.js`,
`server/.env.example`, `client/.env.example`. The guide and the Vercel file were added on
2026-08-20. The original reasoning was not recorded; points marked (inferred) are reconstructed.

Risks:

* `DEPLOY.md` tells the reader to allow database access from any IP address. This is a wide opening (see [R-14 in §11](../02-arc42/11-risks-and-technical-debt.md)).
* `npm run seed` removes all products before it inserts the seed data. `DEPLOY.md` runs it against the hosted database (see [R-03 in §11](../02-arc42/11-risks-and-technical-debt.md)).
