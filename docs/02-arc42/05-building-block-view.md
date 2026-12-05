# 5. Building block view

This section shows the main parts of the code and what each one is responsible for.

## Level 1: whole system

Short description: the store has two packages and one database. The client is a single page app
in `client/`. The API server is in `server/`. The database is MongoDB, in Docker locally and in
MongoDB Atlas in production. The seed script is a one-off command in `server/`.

See [C4 Level 2: Container](../03-c4-model/02-container.md) for the picture.

| Building block | Responsibility | Source path |
|----------------|----------------|-------------|
| Web Client | Renders pages, keeps the cart and the session, calls the API | `client/` |
| API Server | Validates requests, applies business rules, reads and writes data | `server/` |
| Database | Stores users, products and orders. Not in the repo: MongoDB 7 locally (`docker-compose.yml`), MongoDB Atlas in production (`DEPLOY.md`) | `docker-compose.yml` |
| Seed Script | Replaces the product catalog with the seed data | `server/seed.js`, `server/data/products.seed.js` |

## Level 2: API Server

See [C4 Level 3: Components](../03-c4-model/03-component.md#api-server) for the diagram.

| Building block | Responsibility | Source path |
|----------------|----------------|-------------|
| Server bootstrap | Loads the environment, connects to the database, starts listening, handles shutdown | `server/server.js` |
| Express app | Sets CORS, JSON parsing, request logging, the health routes, and mounts the routers | `server/app.js` |
| Database connection | Connects with `MONGODB_URI` and exits the process on failure | `server/config/db.js` |
| Auth routes | `POST /api/auth/register`, `POST /api/auth/login`, `GET /api/auth/me` | `server/routes/authRoutes.js` |
| Product routes | `GET /api/products`, `GET /api/products/categories`, `GET /api/products/:id` | `server/routes/productRoutes.js` |
| Order routes | `POST /api/orders`, `GET /api/orders/mine`, `GET /api/orders/:id`, all behind the auth guard | `server/routes/orderRoutes.js` |
| Auth controller | Registration, login, current user | `server/controllers/authController.js` |
| Product controller | Filtered and paged product list, categories, product by id | `server/controllers/productController.js` |
| Order controller | Creates orders, decrements stock, rolls back on failure, lists and reads orders | `server/controllers/orderController.js` |
| Auth guard | Checks the Bearer token and loads the user | `server/middleware/authGuard.js` |
| Error handler and not found | JSON error responses; 404 for unknown routes | `server/middleware/errorHandler.js`, `server/middleware/notFound.js` |
| Models | Mongoose schemas for users, products and orders | `server/models/` |
| Utilities | Token signing and the async error wrapper | `server/utils/generateToken.js`, `server/utils/asyncHandler.js` |

## Level 2: Web Client

See [C4 Level 3: Components](../03-c4-model/03-component.md#web-client) for the diagram.

| Building block | Responsibility | Source path |
|----------------|----------------|-------------|
| Entry and routes | Mounts the router and providers, defines the six app routes and the catch-all route | `client/src/main.jsx`, `client/src/App.jsx` |
| Pages | Home (catalog), product detail, cart, checkout, sign in and register, order history, not found | `client/src/pages/` |
| Components | Layout (navbar, footer, route guard), product list parts, cart rows, order cards, shared UI | `client/src/components/` |
| Context | Auth session and cart state | `client/src/context/AuthContext.jsx`, `client/src/context/CartContext.jsx` |
| Hooks | Thin wrappers for context, and a debounce hook | `client/src/hooks/` |
| API modules | One module per API area, plus the shared axios instance | `client/src/api/` |
| Utilities | Form validators, currency formatting, image fallback | `client/src/utils/` |

Client routes: `/`, `/products/:id`, `/cart`, `/checkout` (signed in only), `/auth`, `/orders`
(signed in only), and a catch-all page for other paths.

## Important interfaces

| Interface | Shape | Source |
|-----------|-------|--------|
| Product list | `GET /api/products?category=&search=&page=&limit=` returns `products`, `page`, `pages`, `total`, `hasMore`. `limit` is capped at 100. | `server/controllers/productController.js` |
| Create order | `POST /api/orders` with `items[].productId`, `items[].quantity` and `shippingAddress`. Returns 201 with the order. | `server/controllers/orderController.js`, `client/src/api/ordersApi.js` |
| Health | `GET /api/health` returns `{ success, status: "ok" }`. `GET /` returns a short message. | `server/app.js` |

**Evidence:** `server/app.js`, `server/routes/`, `server/controllers/`, `server/middleware/`, `server/models/`, `client/src/main.jsx`, `client/src/App.jsx`, `client/src/pages/`, `client/src/context/`, `client/src/api/`
