# 11. Risks and technical debt

This section lists the risks and shortcuts seen in the code, the config files and the guides.
Severity is the author's judgement from reading the code. Highest priority first within each group.

| ID | Risk or debt | Evidence | Severity | Suggested mitigation |
|----|--------------|----------|----------|----------------------|
| R-01 | Environment files are not ignored by git | The root `.gitignore` has an empty "Env files" heading and no rule. `client/.gitignore` has no env rule. The server folder has no `.gitignore` file at all. Only the example env files are tracked. | High | Add ignore rules for local env files, keep the example files tracked, and scan for secrets before publishing |
| R-03 | Seed script removes the whole catalog | `server/seed.js` calls `deleteMany` on products before inserting. `DEPLOY.md` tells the reader to run it against Atlas. | High | Require a flag or confirmation before deleting, or switch to upserts |
| R-06 | No automated tests | Neither `server/package.json` nor `client/package.json` has a test script. No test files exist. | High | Add API tests for auth and order rules, and a basic client test |
| R-18 | Injected code appeared in earlier commits | Commit `0f0f8a8` removed a hidden loader in `client/tailwind.config.js` and a stray `.gitignore` rule. Commit `43d573a` removed an auto-run VS Code task, loader files named init in the client and server folders, a font payload, and the hooks that ran them from the package files. A grep of the current source for `eval(`, `child_process`, `createRequire` and `new Function` found no match. Lock files and installed packages were not reviewed. | Medium | Reinstall from the lock files in a clean environment and review lock-file changes since the first affected commit (2026-10-31). Check that the deployed build matches the current source. |
| R-02 | Stock rollback is not transactional | `server/controllers/orderController.js` decrements each line and rolls back in separate writes | Medium | Use a MongoDB transaction (needs a replica set; inferred) or a compensating job that reconciles stock |
| R-04 | JWT kept in browser storage | `client/src/context/AuthContext.jsx` and `client/src/api/axiosClient.js` read the token from `localStorage`. Any script running in the page can read it. | Medium | Consider an HTTP-only cookie with CSRF protection (inferred), and keep a strict content security policy |
| R-05 | No check for `JWT_SECRET` at startup | `server/utils/generateToken.js` and `server/middleware/authGuard.js` use it without a check. A missing value fails only when a token is made or checked. | Medium | Check required variables in `server/server.js` before listening |
| R-08 | Payment section looks real but is not processed | `client/src/pages/CheckoutPage.jsx` shows card fields. Nothing is sent, and a note says so. | Medium | Keep the demo note, or remove the card fields before any real use |
| R-10 | No rate limiting or security headers | `server/package.json` has no rate limit or helmet package. `server/app.js` sets only CORS, JSON parsing and logging. | Medium | Add security headers and rate limits on the auth routes |
| R-14 | Atlas network access open to all addresses | `DEPLOY.md` tells the reader to allow access from anywhere | Medium | Restrict access when a fixed host or private link is available |
| R-07 | Order status never changes | `server/models/Order.js` has a status enum, but no route updates it | Low | Add a status update route with role checks when fulfilment is needed |
| R-09 | Node version mismatch in the docs | `README.md` says Node.js 18+. Both `package.json` files say `20.x`. | Low | Make the README match the `engines` field |
| R-11 | Phone number checked on the client only | `client/src/utils/validators.js` requires a phone number. `server/routes/orderRoutes.js` does not check it. | Low | Decide whether phone is required and check it on the server |
| R-12 | Order totals are only item totals | `server/controllers/orderController.js` sets `totalPrice` equal to `itemsPrice`. No tax or shipping cost exists in the code. | Low | Document this as a limit, or add tax and shipping rules |
| R-13 | Free hosting cold starts | `DEPLOY.md` notes about 50 seconds after about 15 minutes idle | Low | Accept for a demo, or use a paid tier |
| R-15 | Product images come from one external host | Seed data uses `picsum.photos` image URLs. Images fail if that host is down. | Low | Store images in the project or in object storage |
| R-16 | Order detail API has no page that calls it | `client/src/api/ordersApi.js` exports `fetchOrderById`, but no page calls it | Low | Add a detail view or remove the unused function |
| R-17 | Shopper-facing claim with no feature behind it | `client/src/pages/HomePage.jsx` shows "Free returns within 30 days". The code has no returns feature. | Low | Remove the text or add the process |

**Evidence:** `.gitignore`, `client/.gitignore`, `server/seed.js`, `server/controllers/orderController.js`, `server/models/Order.js`, `server/middleware/authGuard.js`, `client/src/context/AuthContext.jsx`, `client/src/pages/CheckoutPage.jsx`, `client/src/pages/HomePage.jsx`, `client/src/utils/validators.js`, `DEPLOY.md`, git history (`0f0f8a8`, `43d573a`)
