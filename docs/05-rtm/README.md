# Requirements Traceability Matrix

Traced on 2026-12-06 against commit `8015475` (the code at the head of the repository). The
requirements come from the written documents `README.md` and `DEPLOY.md`, and from behaviour the
code implements (source `Inferred from code`). No automated tests exist, so no row has a test
link. This version replaces the 2026-12-05 matrix. Its IDs are kept, and new IDs are added at the end.

**Status legend:** `Implemented` (code exists and does what the requirement says) ·
`Partial` (some of it exists) · `Not implemented` (stated but missing in code) ·
`Unverified` (code exists, but reading it cannot tell whether it works) · `Removed`
(dropped, kept for history).

## Functional requirements

| ID | Requirement | Source | Design | Implementation | Verification | Status |
|----|-------------|--------|--------|----------------|--------------|--------|
| FR-01 | Shopper can browse the product catalog | `README.md` | [§5](../02-arc42/05-building-block-view.md), [§6](../02-arc42/06-runtime-view.md) | `server/controllers/productController.js`, `client/src/pages/HomePage.jsx`, `client/src/api/productsApi.js` | None (no automated test) | Implemented |
| FR-02 | Shopper can filter products by category | `README.md` | [§6](../02-arc42/06-runtime-view.md) | `server/controllers/productController.js`, `client/src/components/product/CategoryFilter.jsx` | None (no automated test) | Implemented |
| FR-03 | Shopper can search products by name | `README.md` | [§6](../02-arc42/06-runtime-view.md) | `server/controllers/productController.js`, `client/src/components/product/SearchBar.jsx`, `client/src/hooks/useDebounce.js` | None (no automated test) | Implemented |
| FR-04 | Shopper can load more products in pages | `README.md` | [§6](../02-arc42/06-runtime-view.md) | `server/controllers/productController.js`, `client/src/components/product/LoadMoreButton.jsx` | None (no automated test) | Implemented |
| FR-05 | Shopper can open a product detail page | `README.md` | [§5](../02-arc42/05-building-block-view.md) | `client/src/pages/ProductDetailPage.jsx`, `server/controllers/productController.js` | None (no automated test) | Implemented |
| FR-06 | The cart is kept across page refreshes | `README.md` | [§5](../02-arc42/05-building-block-view.md), [C4 Level 3](../03-c4-model/03-component.md#web-client) | `client/src/context/CartContext.jsx`, `client/src/hooks/useCart.js` | None (no automated test) | Implemented |
| FR-07 | Shopper can change cart quantities and remove items, within stock | Inferred from code | [§5](../02-arc42/05-building-block-view.md) | `client/src/context/CartContext.jsx`, `client/src/components/cart/CartItemRow.jsx` | None (no automated test) | Implemented |
| FR-08 | Shopper can register with name, email and password | `README.md` | [§5](../02-arc42/05-building-block-view.md), [ADR-0004](../04-adr/0004-jwt-bearer-auth-with-bcrypt.md) | `server/controllers/authController.js`, `server/routes/authRoutes.js`, `client/src/pages/AuthPage.jsx` | None (no automated test) | Implemented |
| FR-09 | Shopper can sign in and sign out | `README.md` | [§6](../02-arc42/06-runtime-view.md), [ADR-0004](../04-adr/0004-jwt-bearer-auth-with-bcrypt.md) | `server/controllers/authController.js`, `client/src/context/AuthContext.jsx`, `client/src/components/layout/Navbar.jsx` | None (no automated test) | Implemented |
| FR-10 | A signed-in session is restored when the page loads | Inferred from code | [§6](../02-arc42/06-runtime-view.md) | `server/controllers/authController.js`, `client/src/context/AuthContext.jsx` | None (no automated test) | Implemented |
| FR-11 | Checkout and order history need a signed-in user | Inferred from code | [§5](../02-arc42/05-building-block-view.md), [ADR-0004](../04-adr/0004-jwt-bearer-auth-with-bcrypt.md) | `client/src/components/layout/ProtectedRoute.jsx`, `server/routes/orderRoutes.js`, `server/middleware/authGuard.js` | None (no automated test) | Implemented |
| FR-12 | Shopper enters a shipping address at checkout | `README.md` | [§6](../02-arc42/06-runtime-view.md) | `client/src/pages/CheckoutPage.jsx`, `client/src/utils/validators.js`, `server/routes/orderRoutes.js` | None (no automated test) | Implemented |
| FR-13 | Placing an order saves it and decrements stock | `README.md` | [§6](../02-arc42/06-runtime-view.md), [ADR-0005](../04-adr/0005-server-derived-prices-and-stock-rollback.md) | `server/controllers/orderController.js`, `server/models/Order.js` | None (no automated test) | Implemented |
| FR-14 | An order larger than the available stock is refused | Inferred from code | [ADR-0005](../04-adr/0005-server-derived-prices-and-stock-rollback.md) | `server/controllers/orderController.js` | None (no automated test) | Implemented |
| FR-15 | Shopper sees their own orders, newest first | `README.md` | [§6](../02-arc42/06-runtime-view.md) | `server/controllers/orderController.js`, `client/src/pages/OrderHistoryPage.jsx`, `client/src/components/orders/OrderCard.jsx` | None (no automated test) | Implemented |
| FR-16 | An order can be read by its owner only | Inferred from code | [§8](../02-arc42/08-crosscutting-concepts.md#authentication-and-authorisation) | `server/controllers/orderController.js` | None (no automated test) | Implemented |
| FR-17 | Checkout shows a payment section that is not processed | `README.md` | [§2](../02-arc42/02-architecture-constraints.md) | `client/src/pages/CheckoutPage.jsx` | None (no automated test) | Implemented |
| FR-18 | An order moves through statuses from pending to delivered | Inferred from code | [§11](../02-arc42/11-risks-and-technical-debt.md) | `server/models/Order.js` | None (no automated test) | Partial |
| FR-19 | The product catalog can be loaded with sample data | `README.md` | [§7](../02-arc42/07-deployment-view.md) | `server/seed.js`, `server/data/products.seed.js` | None (no automated test) | Implemented |
| FR-20 | The API has a health check for hosting | `DEPLOY.md` | [§7](../02-arc42/07-deployment-view.md) | `server/app.js` | None (no automated test) | Implemented |
| FR-21 | Registration refuses an email that already has an account | Inferred from code | [§8](../02-arc42/08-crosscutting-concepts.md#error-handling) | `server/controllers/authController.js` | None (no automated test) | Implemented |
| FR-22 | Sign-in gives the same error for an unknown email and for a wrong password | Inferred from code | [§6](../02-arc42/06-runtime-view.md) | `server/controllers/authController.js` | None (no automated test) | Implemented |

## Non-functional requirements

| ID | Requirement | Source | Design | Implementation | Verification | Status |
|----|-------------|--------|--------|----------------|--------------|--------|
| NFR-01 | Passwords are stored only as bcrypt hashes | Inferred from code | [§8](../02-arc42/08-crosscutting-concepts.md#passwords), [ADR-0004](../04-adr/0004-jwt-bearer-auth-with-bcrypt.md) | `server/models/User.js` | None (no automated test) | Implemented |
| NFR-02 | Order prices and names come from the database, never from the client | Inferred from code | [QS-01](../02-arc42/10-quality-requirements.md), [ADR-0005](../04-adr/0005-server-derived-prices-and-stock-rollback.md) | `server/controllers/orderController.js`, `client/src/api/ordersApi.js` | None (no automated test) | Implemented |
| NFR-03 | Search and filter input cannot inject query operators or break the regular expression | Inferred from code | [§8](../02-arc42/08-crosscutting-concepts.md#security-measures-seen-in-the-code) | `server/controllers/productController.js` | None (no automated test) | Implemented |
| NFR-04 | Stock is not lost when an order fails part way | Inferred from code | [QS-02, QS-03](../02-arc42/10-quality-requirements.md), [ADR-0005](../04-adr/0005-server-derived-prices-and-stock-rollback.md) | `server/controllers/orderController.js` | None (no automated test) | Partial |
| NFR-05 | Environment-specific settings come from environment variables | `DEPLOY.md` | [§7](../02-arc42/07-deployment-view.md), [ADR-0006](../04-adr/0006-env-driven-deployment-atlas-render-vercel.md) | `server/config/db.js`, `server/app.js`, `client/src/api/axiosClient.js`, `server/.env.example`, `client/.env.example` | None (no automated test) | Implemented |
| NFR-06 | The server shuts down cleanly on SIGINT and SIGTERM | Inferred from code | [QS-05](../02-arc42/10-quality-requirements.md) | `server/server.js` | None (no automated test) | Implemented |
| NFR-07 | Refreshing a deep link on the hosted client shows the app, not a 404 | `DEPLOY.md` | [§7](../02-arc42/07-deployment-view.md) | `client/vercel.json` | None (no automated test) | Implemented |
| NFR-08 | The product list returns at most 100 items per page | Inferred from code | [QS-06](../02-arc42/10-quality-requirements.md) | `server/controllers/productController.js` | None (no automated test) | Implemented |
| NFR-09 | Order endpoints reject requests without a valid bearer token | Inferred from code | [§8](../02-arc42/08-crosscutting-concepts.md#authentication-and-authorisation) | `server/routes/orderRoutes.js`, `server/middleware/authGuard.js` | None (no automated test) | Implemented |

## Coverage summary

| Measure | Count |
|---------|-------|
| Requirements | 31 (22 FR, 9 NFR) |
| With an automated test | 0 |
| Implemented / Partial / Not implemented / Unverified / Removed | 29 / 2 / 0 / 0 / 0 |

## Gaps

### No automated test

All 31 requirements have no automated test. The repository has no test files and no test script
(see [R-06 in §11](../02-arc42/11-risks-and-technical-debt.md)).

### Partial

- **FR-18:** `server/models/Order.js` lists the statuses. No route or page changes an order's status, and every order is created as `pending` (`server/controllers/orderController.js`).
- **NFR-04:** The stock rollback is a series of separate writes, not a transaction. See [ADR-0005](../04-adr/0005-server-derived-prices-and-stock-rollback.md).

### Stated or shown, but not backed by code

- **FR-16:** The endpoint `GET /api/orders/:id` checks ownership, but no page calls it. The client function `fetchOrderById` in `client/src/api/ordersApi.js` is exported and not used ([R-16 in §11](../02-arc42/11-risks-and-technical-debt.md)).
- **Order confirmation:** The README describes "order confirmation". The code shows a success message and redirects to order history. No separate confirmation page exists.
- **Returns:** `client/src/pages/HomePage.jsx` shows "Free returns within 30 days". No returns feature exists in the code ([R-17 in §11](../02-arc42/11-risks-and-technical-debt.md)).
- **Payment:** `README.md` says the payment section is illustrative only. This matches the code (FR-17), so it is not a gap.

**Evidence:** `README.md`, `DEPLOY.md`, `server/`, `client/src/`, `client/vercel.json`
