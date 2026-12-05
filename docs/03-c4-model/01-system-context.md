# C4 Level 1: System context, E-Commerce Store

This diagram shows the store as one box, the people who use it and the external system its
pages load images from. It is for everyone.

```mermaid
flowchart TB
    shopper(["<b>Shopper</b><br/>[Person]<br/>Browses products, signs in and places orders"])
    maintainer(["<b>Maintainer</b><br/>[Person]<br/>Seeds the catalog and sets up the hosting"])
    shop["<b>E-Commerce Store</b><br/>[Software System]<br/>Sells products online with a catalog, cart, checkout and order history"]
    images["<b>Image Host</b><br/>[External System: picsum.photos]<br/>Serves the product images named in the seed data"]

    shopper -->|"Browses, signs in and orders using<br/>[HTTPS]"| shop
    maintainer -->|"Seeds the catalog and deploys using<br/>[npm run seed, hosting dashboards]"| shop
    shopper -->|"Loads product images from<br/>[HTTPS]"| images

    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4system fill:#1168bd,stroke:#0b4884,color:#ffffff
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class shopper,maintainer c4person
    class shop c4system
    class images c4external
```

## Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| Shopper | Person | Web browser | Uses the store |
| Maintainer | Person | Terminal and hosting dashboards | Seeds the catalog and deploys the parts |
| E-Commerce Store | Software system | React, Express, MongoDB | The store itself |
| Image Host | External system | picsum.photos (HTTPS) | Serves product images. Its URLs are in the seed data. |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Shopper | E-Commerce Store | Browses, signs in and orders | HTTPS |
| Maintainer | E-Commerce Store | Seeds the catalog and deploys | `npm run seed`, hosting dashboards |
| Shopper | Image Host | Loads product images | HTTPS |

The store takes no payment. The checkout payment section is for display only (see
[arc42 §2](../02-arc42/02-architecture-constraints.md)).

**Evidence:** `README.md`, `client/src/pages/CheckoutPage.jsx`, `server/data/products.seed.js`, `DEPLOY.md`
