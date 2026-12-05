---
status: accepted
date: 2026-08-08
decision-makers: project maintainers
---

# Use the MERN stack

## Context and Problem Statement

The store is an internship task for a full-stack e-commerce site. It needs a browser catalog,
a cart and a checkout, a JSON API and a database. The README names React with Vite and Tailwind
CSS on the client, Node.js with Express on the server, and MongoDB with Mongoose for data. Both
packages are plain JavaScript with ES modules. Which stack should the store use?

## Decision Drivers

* One language on both sides (inferred)
* A document store that fits products and orders (inferred)
* A local setup that is easy to run (inferred)

## Considered Options

* MERN: React with Vite, Express, and MongoDB with Mongoose
* A full-stack framework such as Next.js
* A relational database such as PostgreSQL in place of MongoDB
* TypeScript on both sides

## Decision Outcome

Chosen option: "MERN", because the code and the README use it throughout, it keeps one language
on both sides, and Docker Compose runs the database with one command.

### Consequences

* Good, because one language and one package manager cover both packages.
* Good, because Mongoose schemas document the shape of each collection in code (`server/models/`).
* Good, because Docker Compose runs the database with one command (`docker-compose.yml`).
* Bad, because there are no compile-time type checks.
* Bad, because a document database needs care for changes across several documents. See [ADR-0005](0005-server-derived-prices-and-stock-rollback.md).

### Confirmation

`server/package.json` and `client/package.json` list Express, Mongoose, React and Vite. The source
files are JavaScript (`.js` and `.jsx`), with no TypeScript files. A move to another stack needs a
new ADR.

## Pros and Cons of the Options

### A full-stack framework such as Next.js

* Good, because one project and one deploy cover pages and API.
* Bad, because more framework concepts to learn (inferred).
* Neutral, because the repository does not say why it was not chosen (inferred). The code keeps the client and the API separate.

### A relational database such as PostgreSQL

* Good, because stronger rules for orders and stock, including transactions on one server.
* Bad, because it needs a schema and migrations, which is more setup for a local course project (inferred).
* Neutral, because the code and the README use MongoDB throughout (inferred).

### TypeScript on both sides

* Good, because type checks run at build time.
* Bad, because it needs more configuration (inferred).
* Neutral, because the code is JavaScript and the repository does not explain the choice (inferred).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence:
`README.md`, `server/package.json`, `client/package.json`, `docker-compose.yml`,
`server/models/Order.js`. The first commit that adds both manifests is dated 2026-08-08. The
original reasoning was not recorded; points marked (inferred) are reconstructed.
