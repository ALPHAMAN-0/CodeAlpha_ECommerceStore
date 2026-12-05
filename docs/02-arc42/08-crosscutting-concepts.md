# 8. Crosscutting concepts

This section describes the concepts that cut across the code: security, validation, errors,
persistence and configuration.

## Authentication and authorisation

- Register and login return a signed JWT. The payload holds only the user id (`server/utils/generateToken.js`).
- The token lifetime comes from `JWT_EXPIRES_IN`, with a default of `7d`. The code has no way to revoke a token early.
- Protected routes use `server/middleware/authGuard.js`. It reads the `Authorization: Bearer` header, verifies the token with `JWT_SECRET`, and loads the user from the database on every request.
- All order routes apply the guard, and so does `GET /api/auth/me`. Product routes are public.
- An order can be read only by its owner. `GET /api/orders/:id` returns 403 for another user (`server/controllers/orderController.js`).
- In the client, the token is stored in `localStorage`. A 401 response from the API clears the session (`client/src/api/axiosClient.js`).

## Passwords

- Passwords are hashed with bcrypt, using a generated salt of 10 rounds (`server/models/User.js`).
- The password field is excluded from queries by default. Login selects it explicitly.
- The minimum length is 6 characters, checked by the route validator and the schema.

## Validation

Validation happens in three places:

| Layer | What | Where |
|-------|------|-------|
| Server routes | Request body rules using express-validator (required fields, email format, positive integers, valid ids) | `server/routes/authRoutes.js`, `server/routes/orderRoutes.js` |
| Server models | Mongoose schema rules (required, minimum values, enums) | `server/models/` |
| Client forms | Form rules that mirror the server rules | `client/src/utils/validators.js` |

The checkout form requires a phone number, but the server does not check it. The server accepts an
order without one. See [R-11 in §11](11-risks-and-technical-debt.md).

## Error handling

- Controllers are wrapped by `server/utils/asyncHandler.js`, so thrown errors reach Express.
- `server/middleware/errorHandler.js` turns errors into JSON with `success: false` and a `message`. Validation problems also include `details`.
- Mongoose validation errors and malformed ids return 400. Duplicate keys return 409. Other errors use the status already set on the response, or 500.
- The stack trace is included only when `NODE_ENV` is `development`.
- Unknown routes return 404 through `server/middleware/notFound.js`.
- The client reads error text with `extractErrorMessage` in `client/src/api/axiosClient.js` and shows it in forms or toast messages.

## Logging

- The server uses `morgan` in `dev` format for request lines. It is off when `NODE_ENV` is `test`.
- Startup, shutdown and database errors are written with `console.log` and `console.error`.
- No log shipping or structured logging is configured.

## Persistence

- Three Mongoose models: `User`, `Product`, `Order` (see [C4 Level 4](../03-c4-model/04-code.md)).
- Timestamps (`createdAt`, `updatedAt`) are on all three.
- Indexes: a unique index on the user email; indexes on product name and category; an index on order user and creation time.
- Orders keep a copy of each item's name and price at purchase time, so later price changes do not change past orders.
- The app does not use database transactions. Stock changes and order creation are separate writes. See [ADR-0005](../04-adr/0005-server-derived-prices-and-stock-rollback.md).

## Configuration

Environment variables are read where they are used. Names are listed in
[§7](07-deployment-view.md#configuration). The API does not check at startup that `JWT_SECRET`
is set.

## Security measures seen in the code

- CORS allows one origin, from `CLIENT_URL` (default `http://localhost:5173`). Credentials are not allowed.
- Query parameters are checked for type, so operator objects cannot reach the database filter (`server/controllers/productController.js`).
- Search text is escaped before it is used in a regular expression.
- Prices and names are read from the database when an order is placed.
- No rate limiting, no security header middleware, and no input size limit beyond Express defaults are configured.

## Internationalisation

Not applicable: no i18n library is listed in the package files. The interface strings are in English.

## Caching

Not applicable: no cache layer or HTTP caching headers are set in the server code.

## Background jobs

Not applicable: no scheduled or queued jobs exist in the repository.

**Evidence:** `server/middleware/authGuard.js`, `server/utils/generateToken.js`, `server/models/User.js`, `server/models/Order.js`, `server/models/Product.js`, `server/middleware/errorHandler.js`, `server/controllers/productController.js`, `server/controllers/orderController.js`, `server/routes/orderRoutes.js`, `server/app.js`, `client/src/api/axiosClient.js`
