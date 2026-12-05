# C4 Level 2: Container, E-Commerce Store

This diagram zooms into the store and shows its four containers: the web client, the API
server, the database and the seed script. It is for technical people.

```mermaid
flowchart TB
    shopper(["<b>Shopper</b><br/>[Person]"])
    maintainer(["<b>Maintainer</b><br/>[Person]"])
    images["<b>Image Host</b><br/>[External System]<br/>Serves product images"]
    subgraph boundary ["E-Commerce Store [Software System]"]
        web["<b>Web Client</b><br/>[Container: React, Vite, Tailwind CSS]<br/>Renders the store, keeps the cart and the session"]
        api["<b>API Server</b><br/>[Container: Express 4 on Node.js 20]<br/>Validates requests, applies order rules, serves JSON"]
        db[("<b>Database</b><br/>[Container: MongoDB 7 locally, MongoDB Atlas in production]<br/>Users, products and orders")]
        seed["<b>Seed Script</b><br/>[Container: Node.js command]<br/>Replaces the product catalog"]
    end

    shopper -->|"Uses<br/>[HTTPS]"| web
    shopper -->|"Loads product images from<br/>[HTTPS]"| images
    web -->|"Calls the JSON API with a Bearer token<br/>[JSON/HTTPS]"| api
    api -->|"Reads and writes users, products and orders<br/>[MongoDB protocol via Mongoose]"| db
    seed -->|"Deletes and inserts products<br/>[MongoDB protocol via Mongoose]"| db
    maintainer -->|"Runs npm run seed<br/>[Shell]"| seed

    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class shopper,maintainer c4person
    class web,api,db,seed c4container
    class images c4external
    style boundary fill:none,stroke:#444444,stroke-dasharray:5 5
```

## Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| Web Client | Container | React 19, Vite 8, Tailwind CSS 3 | Shows pages, keeps the cart in local storage and the session token in local storage |
| API Server | Container | Express 4 on Node.js 20 | Serves `/api`, checks tokens, sets order prices and stock |
| Database | Container | MongoDB 7 (Docker) or MongoDB Atlas | Stores users, products and orders |
| Seed Script | Container | Node.js, Mongoose | Clears the products collection and inserts the seed data |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Shopper | Web Client | Uses the store | HTTPS |
| Shopper | Image Host | Loads product images | HTTPS |
| Web Client | API Server | Calls the JSON API with a Bearer token | JSON over HTTP, `VITE_API_URL` |
| API Server | Database | Reads and writes users, products and orders | MongoDB protocol, `MONGODB_URI` |
| Seed Script | Database | Replaces the product catalog | MongoDB protocol, `MONGODB_URI` |
| Maintainer | Seed Script | Runs the seed command | `npm run seed` |

The component view of the API server and the web client is on
[C4 Level 3](03-component.md).

**Evidence:** `server/app.js`, `server/config/db.js`, `server/seed.js`, `client/src/api/axiosClient.js`, `docker-compose.yml`, `client/package.json`, `server/package.json`
