# 2. Architecture constraints

This section lists the limits the design must respect: technical, organisational and
conventions.

## Technical constraints

| Constraint | Background / evidence |
|------------|-----------------------|
| JavaScript with ES modules | Both packages set `"type": "module"`, so every file uses `import` and `export` (`server/package.json`, `client/package.json`) |
| Node.js 20 | Both `engines` fields say `20.x`. The README prerequisites say `Node.js 18+`, so the two do not match (`README.md`) |
| MongoDB 7 in development | The compose file runs the `mongo:7` image (`docker-compose.yml`) |
| Mongoose 8 | The object model layer (`server/package.json`) |
| Express 4 and React 19 | Versions from the manifests (`server/package.json`, `client/package.json`) |
| Browser storage | The cart, the JWT and the user record live in browser `localStorage` (`client/src/context/CartContext.jsx`, `client/src/context/AuthContext.jsx`) |
| Dotenv load order | `import 'dotenv/config'` must be the first import in `server/server.js` and `server/seed.js`, so the environment variables exist before other modules read them (code comments in both files) |
| Build-time API URL | `VITE_API_URL` is inlined when the client is built. A production build without it fails on purpose (`client/src/api/axiosClient.js`) |
| No payment gateway | The checkout payment section is display only, and nothing in it is sent to the server (`README.md`, `client/src/pages/CheckoutPage.jsx`) |
| No automated tests | Neither `package.json` has a test script, and the repository has no test files (`server/package.json`, `client/package.json`) |

## Organisational constraints

Not applicable: the repository does not record team size, process or review rules. It is an
internship project (inferred from the README).

## Hosting constraints

The hosting guide assumes free tiers (`DEPLOY.md`):

- MongoDB Atlas free M0 cluster.
- Render free web service. The first request after about 15 minutes idle takes about 50 seconds (the guide's own estimate).
- Vercel for the static client build.

## Convention constraints

| Convention | Evidence |
|------------|----------|
| Page components are named `*Page.jsx` and live in `client/src/pages/` | `client/src/pages/` |
| API routes are mounted under `/api` | `server/app.js` |
| Server code is split into `routes/`, `controllers/`, `models/`, `middleware/` and `utils/` | `server/` folder layout |
| Lint with oxlint | `client/package.json` (`lint` script), `client/.oxlintrc.json` |

**Evidence:** `server/package.json`, `client/package.json`, `docker-compose.yml`, `server/server.js`, `server/seed.js`, `client/src/api/axiosClient.js`, `DEPLOY.md`
