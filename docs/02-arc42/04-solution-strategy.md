# 4. Solution strategy

This section lists the main technology choices and how they meet the quality goals in §1.

| Goal or problem | Approach | Decision |
|-----------------|----------|----------|
| Stack | MERN: React, Express, MongoDB, Node.js. One language on both sides (inferred). | [ADR-0002](../04-adr/0002-use-mern-stack.md) |
| Structure | Separate single page app and JSON API, each in its own package and deploy target | [ADR-0003](../04-adr/0003-separate-spa-and-json-api.md) |
| Authentication | Stateless JWT with bcrypt password hashes (`jsonwebtoken`, `bcryptjs`) | [ADR-0004](../04-adr/0004-jwt-bearer-auth-with-bcrypt.md) |
| Order integrity (quality goal 1) | Server reads prices and decrements stock with conditional updates, with best-effort rollback | [ADR-0005](../04-adr/0005-server-derived-prices-and-stock-rollback.md) |
| Account protection (quality goal 2) | Bcrypt hashing with 10 salt rounds; `authGuard` checks the token on every protected request | [ADR-0004](../04-adr/0004-jwt-bearer-auth-with-bcrypt.md) |
| Deployment and portability (quality goal 3) | Three hosted services, configured by environment variables | [ADR-0006](../04-adr/0006-env-driven-deployment-atlas-render-vercel.md) |
| Client state | React Context for auth and cart, no state library | Not recorded as an ADR: a small, common choice. Source: `client/src/context/` and `client/package.json` (no Redux or similar). |
| Styling | Tailwind CSS with a custom warm palette | Not recorded as an ADR: a styling choice. Source: `client/tailwind.config.js`. |
| Maintainability (quality goal 4) | Layers: routes call controllers, controllers use models, middleware in between | See [§5](05-building-block-view.md) |

## How the choices fit together

- The client keeps the state it needs in Context. It sends the cart as product ids and
  quantities. The server recalculates prices.
- The server is built in layers: routes call controllers, controllers use models, and
  middleware runs in between. See [§5](05-building-block-view.md).
- Errors flow to one handler. Async controllers are wrapped so that a rejected promise reaches
  Express error handling (`server/utils/asyncHandler.js`).
- Configuration is read from environment variables at the point of use. Nothing is hard-coded
  except local development defaults (for example `http://localhost:5173` for `CLIENT_URL`).

**Evidence:** `server/package.json`, `client/package.json`, `client/tailwind.config.js`, `server/controllers/orderController.js`, `server/utils/asyncHandler.js`, `DEPLOY.md`
