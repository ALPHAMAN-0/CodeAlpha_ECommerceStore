# arc42 architecture documentation

The E-Commerce Store is a full-stack MERN application. A React single page app (in `client/`)
calls a JSON API built with Express (in `server/`). The API stores data in MongoDB through
Mongoose. Shoppers browse a product catalog, add items to a cart, check out, and view their
order history. The checkout takes shipping details only. No real payment is processed.

This folder follows the arc42 template (https://arc42.org), one file per section.

| § | Section | Summary for this project |
|---|---------|--------------------------|
| 1 | [Introduction and goals](01-introduction-and-goals.md) | Store purpose, key features, four quality goals, stakeholder roles |
| 2 | [Architecture constraints](02-architecture-constraints.md) | Node 20 and ES modules, MongoDB 7, browser storage, no payment gateway, no tests |
| 3 | [Context and scope](03-context-and-scope.md) | Shopper, operator, the React-to-API and API-to-MongoDB channels, the image host |
| 4 | [Solution strategy](04-solution-strategy.md) | MERN stack, separate SPA and API, JWT with bcrypt, server-side prices and stock |
| 5 | [Building block view](05-building-block-view.md) | Client folders, server layers (routes, controllers, models, middleware) |
| 6 | [Runtime view](06-runtime-view.md) | Place an order, browse and search, restore the session, sign in |
| 7 | [Deployment view](07-deployment-view.md) | Local Docker and Node setup; Vercel, Render and MongoDB Atlas in production |
| 8 | [Crosscutting concepts](08-crosscutting-concepts.md) | Authentication, validation, error handling, persistence, configuration |
| 9 | [Architecture decisions](09-architecture-decisions.md) | Index of the six ADRs |
| 10 | [Quality requirements](10-quality-requirements.md) | Quality tree and eight scenarios seen in the code |
| 11 | [Risks and technical debt](11-risks-and-technical-debt.md) | Known gaps, from the env file ignore rules to the lack of tests |
| 12 | [Glossary](12-glossary.md) | Project and technical terms |

## Quick tour

For a ten-minute overview, read §1, §3, §4 and §5. Then open the
[C4 diagrams](../03-c4-model/README.md) for the picture, and the [ADR index](../04-adr/README.md)
for the reasons.

**Evidence:** `README.md`, `server/app.js`, `client/src/main.jsx`, `DEPLOY.md`
