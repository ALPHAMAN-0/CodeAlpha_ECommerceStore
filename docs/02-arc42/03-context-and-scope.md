# 3. Context and scope

This section shows who and what the store talks to, from the business and the technical side.

## Business context

| Actor / partner | What it sends to the system | What it gets back |
|-----------------|-----------------------------|-------------------|
| Shopper | Searches, product choices, registration, sign-in, shipping details | Product pages, cart, order confirmation message, order history |
| Maintainer (developer or operator) | The seed command, environment variables, deploy steps | A seeded catalog, a running API and client |

## Technical context

| Interface | Protocol / format | Channel and detail |
|-----------|-------------------|--------------------|
| Browser to Web Client | HTTPS, HTML, JavaScript | Client build served by Vercel in production, or Vite on port 5173 in development |
| Web Client to API Server | HTTP, JSON, Bearer token in the `Authorization` header | Base URL from `VITE_API_URL`. API on port 5001 by default (`PORT`) |
| API Server to Database | MongoDB wire protocol through Mongoose | Connection string from `MONGODB_URI` |
| Seed Script to Database | MongoDB wire protocol through Mongoose | `server/seed.js` writes the catalog directly, without the API |
| Browser to API (CORS) | Cross-origin requests | Allowed origin read from `CLIENT_URL` (default `http://localhost:5173`) |
| Browser to Image Host | HTTPS | Product images from `picsum.photos`, named in the seed data |

## Diagram

The system context diagram is on its own page:
[C4 Level 1: System Context](../03-c4-model/01-system-context.md).

## Scope

In scope: the catalog, cart, checkout (order creation with stock update), authentication, and
order history.

Out of scope: payment processing, email, password reset, admin tools (there are no admin
endpoints) and order fulfilment. The order status can be set in the database, but no route
changes it (see [R-07 in §11](11-risks-and-technical-debt.md)).

**Evidence:** `client/src/api/axiosClient.js`, `server/app.js`, `server/config/db.js`, `server/seed.js`, `server/data/products.seed.js`, `README.md`, `DEPLOY.md`
