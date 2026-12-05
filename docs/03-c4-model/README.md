# C4 model: architecture diagrams

The C4 model (https://c4model.com, by Simon Brown) shows a software architecture as a set of
maps at different zoom levels, like Google Maps. These pages hold the diagrams of the
E-Commerce Store. The arc42 pages link here instead of copying the diagrams.

| Level | Diagram | Page | Shows | Audience |
|-------|---------|------|-------|----------|
| 1 | System Context | [01-system-context.md](01-system-context.md) | The store as one box, its people and external systems | Everyone |
| 2 | Container | [02-container.md](02-container.md) | The web client, the API server, the database and the seed script | Technical people |
| 3 | Component | [03-component.md](03-component.md) | The main parts inside the API server and the web client | Developers |
| 4 | Code | [04-code.md](04-code.md) | The data models (User, Product, Order) | Developers |
| + | Deployment | [05-deployment.md](05-deployment.md) | Where the parts run in production | Developers, operators |

## Legend

```mermaid
flowchart LR
    p(["<b>Person</b>"])
    s["<b>Software system</b><br/>this one"]
    c["<b>Container</b>"]
    k["<b>Component</b>"]
    x["<b>External system</b>"]
    d[("<b>Data store</b>")]
    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4system fill:#1168bd,stroke:#0b4884,color:#ffffff
    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4component fill:#85bbf0,stroke:#5d82a8,color:#000000
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class p c4person
    class s c4system
    class c,d c4container
    class k c4component
    class x c4external
```

## Notation rules

1. Every element shows its name, its type in brackets, its technology (containers and
   components) and a one-line responsibility.
2. Every arrow points one way and has a label: a verb phrase and the protocol or technology.
3. Every diagram has a heading that says its level and scope.
4. A diagram holds about 15 elements at most.
5. Names are the same on every page (see the list below).
6. Only what the code or its configuration shows is drawn. Platform behaviour that the code
   does not call directly is left out.

## Names used on every page

| Name | Type | Meaning |
|------|------|---------|
| Shopper | Person | A customer who browses, signs in and places orders |
| Maintainer | Person | Runs the seed command and sets up the hosting services |
| E-Commerce Store | Software system | The whole store described in these pages |
| Web Client | Container | The React single page app in `client/` |
| API Server | Container | The Express JSON API in `server/` |
| Database | Container | MongoDB: local in Docker, MongoDB Atlas in production |
| Seed Script | Container | The `server/seed.js` command that replaces the product catalog |
| Image Host | External system | The picsum.photos host that serves the seed product images |

**Evidence:** `docker-compose.yml`, `client/src/main.jsx`, `server/app.js`, `server/seed.js`, `server/data/products.seed.js`, `DEPLOY.md`
