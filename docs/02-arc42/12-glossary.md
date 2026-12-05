# 12. Glossary

Terms in alphabetical order. Project terms and the acronyms used in these docs.

| Term | Definition |
|------|------------|
| ADR | Architecture Decision Record. See the [ADR index](../04-adr/README.md). |
| Atlas | MongoDB Atlas, the hosted database in production. The free tier is M0. |
| arc42 | The architecture documentation template used in this folder (https://arc42.org). |
| authGuard | Express middleware that checks the Bearer token and loads the user (`server/middleware/authGuard.js`). |
| Bearer token | The JWT sent in the `Authorization` header as `Bearer` followed by the token. |
| bcrypt | Password hashing function, used through the `bcryptjs` package. |
| C4 | A model of software architecture at four zoom levels. See the [C4 pages](../03-c4-model/README.md). |
| Cart | Items the shopper intends to buy. Stored in the browser under the local storage key `cart`. |
| Context (React) | Shared state provider. The app has an auth context and a cart context. |
| Controller | Function that handles one request after routing (`server/controllers/`). |
| CORS | Browser rule for requests across origins. The server allows the origin in `CLIENT_URL`. |
| Debounce | Waits for typing to pause before a search runs (`client/src/hooks/useDebounce.js`). |
| Deep link | A URL that opens a page directly, such as `/orders`. Vercel rewrites them to the app. |
| ESM | ECMAScript modules: `import` and `export` syntax. Both packages use it. |
| Express | Node.js web framework used for the API. |
| MADR | Markdown Architectural Decision Records, the ADR format used here (https://adr.github.io/madr/). |
| MERN | MongoDB, Express, React and Node.js. |
| Mongoose | Object model library for MongoDB, version 8. |
| Model | Mongoose schema and model for one collection (`server/models/`). |
| ObjectId | MongoDB identifier type used for document ids. |
| Order | A saved purchase with a copy of items, prices, shipping address and status. |
| Outpost Goods | The store name in the page title and footer (`client/index.html`, `client/src/components/layout/Footer.jsx`). The README calls the project CodeAlpha E-Commerce Store. |
| Product | A catalog item with name, description, price, image, category and stock. |
| Protected route | A client route that needs a signed-in user (`/checkout` and `/orders`). |
| Render | Hosting service for the API in the deployment guide. |
| RTM | Requirements traceability matrix: each requirement linked to its design, code and tests. See [§5 of the RTM](../05-rtm/README.md). |
| Seed | Replace the product catalog with the data in `server/data/products.seed.js`. |
| SPA | Single page app. The React client loads one HTML page and changes views in the browser. |
| Stock | Number of units available for a product. Decremented when an order is placed. |
| Stock rollback | Putting back the stock already taken for an order that failed part way (see [ADR-0005](../04-adr/0005-server-derived-prices-and-stock-rollback.md)). |
| Vercel | Hosting service for the static client build in the deployment guide. |
| Vite | Build tool and dev server for the client. |
| VITE_API_URL | Build-time variable with the API base URL for the client. |
