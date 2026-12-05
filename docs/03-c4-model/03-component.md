# C4 Level 3: Components, API Server and Web Client

This level zooms into the two containers that have internal structure. It is for developers.

No component diagram for the Database: it is a MongoDB instance with no code of its own.
No component diagram for the Seed Script: it is one file (`server/seed.js`).

## API Server

```mermaid
flowchart TB
    web["<b>Web Client</b><br/>[Container: React]"]
    db[("<b>Database</b><br/>[Container: MongoDB]")]
    subgraph apiBoundary ["API Server [Container]"]
        bootstrap["<b>Server Bootstrap</b><br/>[Component: Node.js]<br/>Loads env, connects the database, listens, shuts down"]
        app["<b>Express App</b><br/>[Component: Express 4]<br/>CORS, JSON parsing, health routes, mounts routers"]
        authR["<b>Auth Routes</b><br/>[Component: Express Router]<br/>Register, login, current user"]
        prodR["<b>Product Routes</b><br/>[Component: Express Router]<br/>Catalog, categories, product detail"]
        ordR["<b>Order Routes</b><br/>[Component: Express Router]<br/>Create and read orders"]
        guard["<b>Auth Guard</b><br/>[Component: Middleware]<br/>Checks the Bearer token and loads the user"]
        authC["<b>Auth Controller</b><br/>[Component: Express handler]<br/>Registration, login, session check"]
        prodC["<b>Product Controller</b><br/>[Component: Express handler]<br/>Filtered and paged product queries"]
        ordC["<b>Order Controller</b><br/>[Component: Express handler]<br/>Reads prices, decrements stock, saves orders"]
        errs["<b>Error Handlers</b><br/>[Component: Express middleware]<br/>JSON errors and 404 for unknown routes"]
        models["<b>Data Models</b><br/>[Component: Mongoose]<br/>User, Product and Order schemas"]
        token["<b>Token Helper</b><br/>[Component: jsonwebtoken]<br/>Signs the session token"]
    end

    web -->|"Calls under /api<br/>[JSON/HTTPS]"| app
    bootstrap -->|"Starts listening with"| app
    bootstrap -->|"Connects using MONGODB_URI<br/>[Mongoose]"| db
    app -->|"Mounts under /api/auth"| authR
    app -->|"Mounts under /api/products"| prodR
    app -->|"Mounts under /api/orders"| ordR
    app -->|"Passes errors to"| errs
    authR -->|"Guards /me with"| guard
    ordR -->|"Guards every route with"| guard
    authR -->|"Delegates to"| authC
    prodR -->|"Delegates to"| prodC
    ordR -->|"Delegates to"| ordC
    authC -->|"Signs tokens with"| token
    guard -->|"Loads the user through"| models
    authC -->|"Reads and writes users through"| models
    prodC -->|"Reads products through"| models
    ordC -->|"Updates stock and saves orders through"| models
    models -->|"Reads and writes<br/>[MongoDB protocol]"| db

    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4component fill:#85bbf0,stroke:#5d82a8,color:#000000
    class web,db c4container
    class bootstrap,app,authR,prodR,ordR,guard,authC,prodC,ordC,errs,models,token c4component
    style apiBoundary fill:none,stroke:#444444,stroke-dasharray:5 5
```

### Elements

| Element | Type | Technology | Responsibility | Source path |
|---------|------|------------|----------------|-------------|
| Server Bootstrap | Component | Node.js | Loads env, connects the database, listens, handles SIGINT and SIGTERM | `server/server.js` |
| Express App | Component | Express 4, cors, morgan | CORS from `CLIENT_URL`, JSON parsing, `/` and `/api/health`, mounts routers | `server/app.js` |
| Auth Routes | Component | Express Router | `POST /api/auth/register`, `POST /api/auth/login`, `GET /api/auth/me` | `server/routes/authRoutes.js` |
| Product Routes | Component | Express Router | `GET /api/products`, `GET /api/products/categories`, `GET /api/products/:id` | `server/routes/productRoutes.js` |
| Order Routes | Component | Express Router | `POST /api/orders`, `GET /api/orders/mine`, `GET /api/orders/:id`, all behind the guard | `server/routes/orderRoutes.js` |
| Auth Guard | Component | Middleware, jsonwebtoken | Verifies the Bearer token, loads the user for each protected request | `server/middleware/authGuard.js` |
| Auth Controller | Component | Express handler, bcryptjs | Registers users, checks passwords, returns the current user | `server/controllers/authController.js` |
| Product Controller | Component | Express handler | Filters by category and name, pages results (max 100) | `server/controllers/productController.js` |
| Order Controller | Component | Express handler | Reads prices from the database, decrements stock, rolls back on failure | `server/controllers/orderController.js` |
| Error Handlers | Component | Express middleware | JSON error bodies, 404 for unknown routes | `server/middleware/errorHandler.js`, `server/middleware/notFound.js` |
| Data Models | Component | Mongoose 8 | Schemas for User, Product and Order | `server/models/` |
| Token Helper | Component | jsonwebtoken | Signs a token that holds the user id | `server/utils/generateToken.js` |

### Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Web Client | Express App | Calls the API under `/api` | JSON over HTTP |
| Server Bootstrap | Database | Connects with `MONGODB_URI` | Mongoose |
| Order Controller | Data Models | Updates product stock and saves orders | Mongoose |
| Auth Guard | Data Models | Loads the user for each protected request | Mongoose |

**Evidence:** `server/server.js`, `server/app.js`, `server/routes/`, `server/controllers/`, `server/middleware/`, `server/models/`, `server/utils/`

## Web Client

```mermaid
flowchart TB
    api["<b>API Server</b><br/>[Container: Express]"]
    subgraph webBoundary ["Web Client [Container]"]
        entry["<b>Entry and Routes</b><br/>[Component: React Router]<br/>Mounts providers and the six routes"]
        guardUI["<b>Route Guard</b><br/>[Component: React]<br/>Sends signed-out users to the sign-in page"]
        pages["<b>Pages</b><br/>[Component: React]<br/>Catalog, product, cart, checkout, sign-in, orders"]
        authCtx["<b>Auth Context</b><br/>[Component: React Context]<br/>Session state, sign in, sign out"]
        cartCtx["<b>Cart Context</b><br/>[Component: React Context]<br/>Cart lines kept in local storage"]
        apiMods["<b>API Modules</b><br/>[Component: axios]<br/>Calls the API and attaches the token"]
    end

    entry -->|"Renders routes to"| pages
    entry -->|"Guards checkout and orders with"| guardUI
    guardUI -->|"Reads the session from"| authCtx
    pages -->|"Reads and updates the cart in"| cartCtx
    pages -->|"Signs in and out through"| authCtx
    pages -->|"Calls the API through"| apiMods
    authCtx -->|"Calls auth endpoints through"| apiMods
    apiMods -->|"JSON over HTTPS with Bearer token"| api

    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4component fill:#85bbf0,stroke:#5d82a8,color:#000000
    class api c4container
    class entry,guardUI,pages,authCtx,cartCtx,apiMods c4component
    style webBoundary fill:none,stroke:#444444,stroke-dasharray:5 5
```

### Elements

| Element | Type | Technology | Responsibility | Source path |
|---------|------|------------|----------------|-------------|
| Entry and Routes | Component | React Router 7 | Mounts the router and providers, defines the routes | `client/src/main.jsx`, `client/src/App.jsx` |
| Route Guard | Component | React | Redirects signed-out users from `/checkout` and `/orders` | `client/src/components/layout/ProtectedRoute.jsx` |
| Pages | Component | React | Catalog, product detail, cart, checkout, sign-in, order history, not found | `client/src/pages/` |
| Auth Context | Component | React Context | Session user and token, restores the session on load | `client/src/context/AuthContext.jsx` |
| Cart Context | Component | React Context | Cart lines, quantity limits by stock, local storage | `client/src/context/CartContext.jsx` |
| API Modules | Component | axios | One module per API area, Bearer token, 401 handling | `client/src/api/` |

### Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Entry and Routes | Route Guard | Guards `/checkout` and `/orders` | React Router |
| Auth Context | API Modules | Calls login, register and `/me` | axios |
| Pages | API Modules | Loads products, creates orders, lists orders | axios |
| API Modules | API Server | Sends JSON requests | HTTPS, `VITE_API_URL` |

**Evidence:** `client/src/main.jsx`, `client/src/App.jsx`, `client/src/context/`, `client/src/api/axiosClient.js`, `client/src/components/layout/ProtectedRoute.jsx`
