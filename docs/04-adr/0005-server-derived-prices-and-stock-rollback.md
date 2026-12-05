---
status: accepted
date: 2026-08-08
decision-makers: project maintainers
---

# Derive prices on the server and roll back stock on failure

## Context and Problem Statement

A cart lives in the browser, so the shopper can change the prices in it. The store must not sell a
product below its price or sell more units than are in stock. An order has several lines, and any
line can fail after earlier lines have already reduced the stock. The comments in
`server/controllers/orderController.js` describe these concerns. How should the server price and
reserve the stock of an order?

## Decision Drivers

* A shopper must not be able to set a price (`client/src/api/ordersApi.js`).
* Two orders must not both take the last unit of a product.
* Orders should not need a database replica set to work (inferred).

## Considered Options

* Trust the client's prices
* One database transaction for the whole order
* Check the stock first, then update it in a separate step
* Read the price on the server, reduce the stock with one conditional update per line, and add the stock back on failure

## Decision Outcome

Chosen option: "Read the price on the server, reduce the stock with one conditional update per
line, and add the stock back on failure", because it stops price changes by the client and stops
overselling, and it works on a single MongoDB node.

### Consequences

* Good, because two orders cannot both take the last unit of a product.
* Good, because prices in old orders do not change when a product price changes.
* Bad, because stock is updated line by line, so the rollback is not atomic.
* Bad, because `totalPrice` equals `itemsPrice`. No tax, shipping or discount is calculated.

### Confirmation

`server/controllers/orderController.js` reads each product's name and price from the database, and
its `findOneAndUpdate` call includes `stock: { $gte: quantity }`. `client/src/api/ordersApi.js`
sends only items and the shipping address. A change that trusts client prices needs a new ADR.

## Pros and Cons of the Options

### Trust the client's prices

* Good, because less work on the server.
* Bad, because a shopper can change a price in the request.
* Neutral, because it was rejected in the code: `client/src/api/ordersApi.js` states that prices are never sent, and the controller reads only `items` and `shippingAddress`.

### One database transaction for the whole order

* Good, because all stock changes and the order are saved together, or not at all.
* Bad, because MongoDB transactions need a replica set, and the local database in `docker-compose.yml` is one container.
* Neutral, because the repository does not say why it was not chosen. The compensating updates work on a single node (inferred).

### Check the stock first, then update in a separate step

* Good, because it is simple to read.
* Bad, because two requests can both pass the check and both sell the last unit.
* Neutral, because the code uses a single conditional update to avoid this, as its comment says.

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence:
`server/controllers/orderController.js`, `server/models/Order.js`, `client/src/api/ordersApi.js`,
`docker-compose.yml`. The first commit with the rollback code is dated 2026-08-08; the rollback on
a failed order save was hardened on 2026-08-20. The original reasoning was not recorded; points
marked (inferred) are reconstructed.

Risk: if the process stops between a stock update and the rollback, stock stays lower than it
should be. This is open risk R-02 in [11-risks-and-technical-debt.md](../02-arc42/11-risks-and-technical-debt.md).
