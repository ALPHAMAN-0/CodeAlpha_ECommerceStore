# 1. Introduction and goals

This section says what the store does, what matters most to its quality, and who uses it.

## Requirements overview

The store is a full-stack e-commerce app. It was built for the CodeAlpha Full Stack Development
internship (Task 1), according to the [README](../../README.md). The key features are:

- Product catalog with category filter, name search and paging (load more). See FR-01 to FR-04 in the [RTM](../05-rtm/README.md#functional-requirements).
- Product detail pages (FR-05).
- A shopping cart that survives a page refresh, kept in the browser (FR-06, FR-07).
- Registration and sign-in with email and password (FR-08 to FR-10).
- Checkout with shipping details. Stock is decremented and the order is saved. No payment gateway is used; the payment section is for display only (FR-12, FR-13, FR-17).
- Order history for each signed-in user (FR-15).

The full list, with status and evidence, is in the [RTM](../05-rtm/README.md).

Out of scope, as the README states: password reset and email verification.

## Quality goals

The repository does not rank its quality goals. The ranking below is inferred from the code and
the README.

| Priority | Quality goal (ISO 25010) | Motivation | Evidence in the repo | Requirement |
|----------|--------------------------|------------|----------------------|-------------|
| 1 | Security: orders use trusted prices and stock | Prices and names must not come from the shopper (inferred) | `server/controllers/orderController.js` reads price and name from the database | NFR-02 ([RTM](../05-rtm/README.md#non-functional-requirements)) |
| 2 | Security: accounts are protected | Passwords and order data belong to one user (inferred) | `server/models/User.js` stores bcrypt hashes; `server/middleware/authGuard.js` checks a JWT | NFR-01, NFR-09 ([RTM](../05-rtm/README.md#non-functional-requirements)) |
| 3 | Portability: easy to deploy from configuration | The guide runs the parts on three hosts (inferred from `DEPLOY.md`) | `DEPLOY.md` and the example env files in `server/` and `client/` | NFR-05, NFR-07 ([RTM](../05-rtm/README.md#non-functional-requirements)) |
| 4 | Maintainability: clear, layered code a student can follow | It is a learning project (inferred) | `ARCHITECTURE.md` and the folder layout under `server/` and `client/src/` | Not in the RTM |

## Stakeholders

| Role | Expectation |
|------|-------------|
| Shopper (end user) | Finds products, checks out, and tracks orders |
| Developer and maintainer | Runs the app locally, changes features, deploys |
| Internship programme (CodeAlpha) | Assesses the project; the README names it as the reason the project exists |

No named people or teams are recorded in the repository. Roles are used instead.

**Evidence:** `README.md`, `DEPLOY.md`, `server/controllers/orderController.js`, `server/models/User.js`, `server/middleware/authGuard.js`, `client/src/pages/HomePage.jsx`
