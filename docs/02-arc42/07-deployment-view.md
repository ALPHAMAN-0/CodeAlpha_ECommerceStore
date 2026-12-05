# 7. Deployment view

This section describes how the parts run locally and in production, from the repository files.

## Local development

Source: `README.md`, `docker-compose.yml`, `server/.env.example`, `client/.env.example`.

```mermaid
flowchart LR
  browser["Browser"] -->|"http localhost 5173"| vite["Vite dev server, client"]
  vite -->|"http localhost 5001 api"| node["Node dev server, nodemon server.js"]
  node -->|"mongodb localhost 27017"| mongo["MongoDB 7 in Docker"]
```

Steps, as the README gives them:

1. Start the database with Docker Compose. The compose file runs one `mongo:7` container on port 27017.
2. In `server/`, copy `server/.env.example` to a local env file, install packages, run the seed script, and start the dev server on port 5001.
3. In `client/`, copy `client/.env.example` to a local env file, install packages, and start Vite on port 5173.

## Production

Source: `DEPLOY.md`, `client/vercel.json`. The C4 version is on the
[deployment diagram page](../03-c4-model/05-deployment.md).

```mermaid
flowchart TD
  user["Shopper browser"] -->|"HTTPS static files"| vercel["Vercel static client from the client folder"]
  user -->|"HTTPS JSON under api"| render["Render web service from the server folder"]
  render -->|"TLS connection"| atlas["MongoDB Atlas M0 cluster"]
  vercel -.->|"VITE_API_URL is set at build time"| render
  render -.->|"CLIENT_URL sets the CORS origin"| vercel
```

| Service | Root folder | Build | Start | Notes |
|---------|-------------|-------|-------|-------|
| Vercel | `client/` | `npm run build` (Vite), output `dist` | Static files | `client/vercel.json` rewrites all paths to `index.html` |
| Render | `server/` | `npm install` | `npm start` (runs `node server.js`) | Free tier, cold start after idle |
| MongoDB Atlas | Not in the repo | Not applicable: managed service | Not applicable: managed service | Free M0 cluster. The guide allows access from any IP address (see [R-14](11-risks-and-technical-debt.md)). |

Order of work, from `DEPLOY.md`: database, seed, backend, frontend, then set the backend
`CLIENT_URL` to the frontend URL.

## Container images

Not applicable: the repository has no Dockerfile. Docker Compose runs only the database.

## Build and run commands

As the manifests and the README give them. Nothing here was run for this document.

| Package | Command | What it does |
|---------|---------|--------------|
| server | `npm start` | `node server.js` |
| server | `npm run dev` | `nodemon server.js` |
| server | `npm run seed` | `node seed.js`: replaces the product catalog |
| client | `npm run dev` | Vite dev server |
| client | `npm run build` | Vite production build into `dist/` |
| client | `npm run lint` | oxlint |
| client | `npm run preview` | Serves the built client |

## Configuration

Names only. Set the values in local env files or in the hosting dashboards, never in the repo.

| Environment variable | Purpose | Required |
|----------------------|---------|----------|
| `PORT` | API port. Render sets it. Default 5001 in code. | No |
| `MONGODB_URI` | Database connection string | Yes |
| `JWT_SECRET` | Signs and checks tokens. Not checked at startup (see [R-05](11-risks-and-technical-debt.md)). | Yes, in practice |
| `JWT_EXPIRES_IN` | Token lifetime. Default `7d`. | No |
| `CLIENT_URL` | Allowed browser origin for CORS. Default `http://localhost:5173`. | Yes in production |
| `NODE_ENV` | `production` on Render. `development` adds stack traces to error bodies. | No |
| `VITE_API_URL` | API base URL, read at client build time | Yes for a production build |

**Evidence:** `README.md`, `DEPLOY.md`, `docker-compose.yml`, `client/vercel.json`, `server/.env.example`, `client/.env.example`, `server/package.json`, `client/package.json`, `server/server.js`, `server/config/db.js`, `server/utils/generateToken.js`, `server/app.js`, `client/src/api/axiosClient.js`
