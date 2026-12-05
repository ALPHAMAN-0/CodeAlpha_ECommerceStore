# 10. Quality requirements

This section lists the quality goals as a tree, with the scenarios that show each one in the code.

## Quality tree

```mermaid
flowchart LR
  q["Quality of the store"] --> sec["Security"]
  q --> rel["Reliability"]
  q --> dep["Deployability"]
  q --> perf["Performance"]
  q --> maint["Maintainability"]
  sec --> sec1["Prices come from the database"]
  sec --> sec2["Passwords are hashed"]
  sec --> sec3["Query input is checked"]
  rel --> rel1["No stock lost on a failed order, best effort"]
  rel --> rel2["Clean shutdown on SIGINT and SIGTERM"]
  rel --> rel3["Startup fails fast without database settings"]
  dep --> dep1["Configuration through environment variables"]
  dep --> dep2["Deep links work on the hosted client"]
  perf --> perf1["Paged product list, at most 100 per page"]
  perf --> perf2["Indexes on user email, product fields and order user"]
  maint --> maint1["Layers for routes, controllers, models"]
  maint --> maint2["Architecture docs and ADRs"]
```

The tree is inferred from the code. The repository does not define a quality model.

## Quality scenarios

No targets (response times, availability or volumes) are written in the repository, so each
measure says so. None of the scenarios is covered by an automated test. The related requirement
is listed in the [RTM](../05-rtm/README.md#non-functional-requirements).

| ID | Quality | Scenario (source → stimulus → response) | Measure | Related requirement |
|----|---------|------------------------------------------|---------|---------------------|
| QS-01 | Security | Shopper's browser → sends an order with its own price → the server reads the price from the product document and ignores price fields in the body | Target not defined | NFR-02 |
| QS-02 | Reliability | Two shoppers → order the last units at once → each line uses a conditional update that succeeds only when enough stock is left | Target not defined | NFR-04 |
| QS-03 | Reliability | Order → a later line has no stock → stock already taken for earlier lines is put back, and the request returns 409 | Target not defined | NFR-04 |
| QS-04 | Reliability | Operator → starts the server without `MONGODB_URI` → the process logs an error and exits with code 1 | Target not defined | NFR-05 |
| QS-05 | Reliability | Operator → sends SIGINT or SIGTERM → the HTTP server closes, then the process exits with code 0 | Target not defined | NFR-06 |
| QS-06 | Performance | Browser → asks for 500 products in one page → the server caps the page size at 100 | Limit: 100 per page | NFR-08 |
| QS-07 | Deployability | Maintainer → builds the client with no `VITE_API_URL` → the production build fails with a clear message | Target not defined | NFR-05 |
| QS-08 | Usability | Shopper → refreshes the checkout or order page → the session is restored from storage and the cart is kept | Target not defined | FR-06, FR-10 |

## Known gaps against these qualities

- Stock rollback is best effort. A crash between steps can leave stock lower than it should be. See [R-02 in §11](11-risks-and-technical-debt.md).
- No automated test checks any scenario above. See [R-06 in §11](11-risks-and-technical-debt.md).

**Evidence:** `server/controllers/orderController.js`, `server/controllers/productController.js`, `server/config/db.js`, `server/server.js`, `client/src/api/axiosClient.js`, `client/src/context/AuthContext.jsx`, `client/src/context/CartContext.jsx`
