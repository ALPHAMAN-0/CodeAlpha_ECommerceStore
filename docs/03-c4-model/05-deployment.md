# C4 Deployment diagram: production hosting

This supplementary diagram shows where the containers run in production, as the deployment
guide describes it. It is for developers and operators.

The guide (`DEPLOY.md`) is the only source. The hosts were not checked against the live
services. Local development runs the containers on one machine instead: the Vite dev server,
the Node dev server and MongoDB in Docker (see [arc42 §7](../02-arc42/07-deployment-view.md)).

```mermaid
flowchart TB
    shopper(["<b>Shopper</b><br/>[Person]<br/>Uses the store in a browser"])
    subgraph vercel ["Vercel [Deployment node: static hosting]"]
        webI["<b>Web Client</b><br/>[Container: static Vite build]<br/>Built from the client folder"]
    end
    subgraph render ["Render [Deployment node: web service, free tier]"]
        apiI["<b>API Server</b><br/>[Container: Node.js 20, npm start]<br/>Built from the server folder"]
    end
    subgraph atlas ["MongoDB Atlas [Deployment node: managed database, M0 free cluster]"]
        dbI[("<b>Database</b><br/>[Container: MongoDB]")]
    end

    shopper -->|"Loads the app over<br/>[HTTPS]"| webI
    shopper -->|"Calls the API under /api over<br/>[HTTPS]"| apiI
    apiI -->|"Connects using MONGODB_URI<br/>[MongoDB protocol, TLS (inferred)]"| dbI

    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    class shopper c4person
    class webI,apiI,dbI c4container
    style vercel fill:none,stroke:#444444
    style render fill:none,stroke:#444444
    style atlas fill:none,stroke:#444444
```

## Elements

| Element | Type | Technology | Hosting | Source |
|---------|------|------------|---------|--------|
| Web Client | Container | Static files from Vite | Vercel, root folder `client/` | `DEPLOY.md`, `client/vercel.json` |
| API Server | Container | Express on Node.js 20 | Render web service, root folder `server/` | `DEPLOY.md`, `server/package.json` |
| Database | Container | MongoDB | MongoDB Atlas free M0 cluster | `DEPLOY.md` |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Shopper | Web Client | Loads the app | HTTPS |
| Shopper | API Server | Calls the API | HTTPS |
| API Server | Database | Reads and writes data | MongoDB protocol, `MONGODB_URI` |

The client's `VITE_API_URL` is set at build time, and the API's `CLIENT_URL` sets the allowed
browser origin. Both are described in [arc42 §7](../02-arc42/07-deployment-view.md).

**Evidence:** `DEPLOY.md`, `client/vercel.json`, `server/package.json`, `server/app.js`, `client/src/api/axiosClient.js`
