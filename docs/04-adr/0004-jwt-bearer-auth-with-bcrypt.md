---
status: accepted
date: 2026-08-08
decision-makers: project maintainers
---

# Use JWT bearer tokens with bcrypt passwords

## Context and Problem Statement

Shoppers register and sign in with an email and a password. Checkout and order history need a
signed-in user. The API is on a different origin from the client. The README lists "JWT + bcrypt"
for authentication. The server signs tokens with `JWT_SECRET` and sets their lifetime with
`JWT_EXPIRES_IN`. How should the API know who is signed in?

## Decision Drivers

* The API should keep no session state (inferred).
* The API is on a different origin from the client, so cookies need extra setup (inferred).
* Passwords must never be stored in plain text.

## Considered Options

* JWT bearer tokens with bcrypt password hashes
* Server-side sessions with a session cookie
* JWT in an HTTP-only cookie
* A third-party sign-in provider

## Decision Outcome

Chosen option: "JWT bearer tokens with bcrypt password hashes", because the API then holds no
session state, works across origins without cookie setup, and the README asks for email and
password sign-in only.

### Consequences

* Good, because the API holds no session state, so any instance can serve each request.
* Good, because passwords are never stored in plain text. The `password` field is hidden from normal queries.
* Bad, because a token stays valid until it expires. The code has no way to revoke one early.
* Bad, because a token in `localStorage` can be read by any script that runs on the page.

### Confirmation

`server/models/User.js` hashes passwords with bcryptjs (`genSalt(10)`). `server/middleware/authGuard.js`
verifies the token on each protected request, and `server/routes/orderRoutes.js` applies it to
every order route. A move to cookies or sessions needs a new ADR.

## Pros and Cons of the Options

### Server-side sessions with a session cookie

* Good, because the server can end a session at once.
* Bad, because the server must store sessions, and cross-origin cookies need extra setup.
* Neutral, because the repository has no session store package and no cookie code (inferred).

### JWT in an HTTP-only cookie

* Good, because scripts on the page cannot read the token.
* Bad, because it needs cookie settings for cross-origin use and protection against cross-site request forgery.
* Neutral, because the repository does not say why it was not chosen. The cookie option is not in the code (inferred).

### A third-party sign-in provider

* Good, because less password handling.
* Bad, because it needs a provider account and configuration.
* Neutral, because the README lists email and password only.

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence:
`server/models/User.js`, `server/utils/generateToken.js`, `server/middleware/authGuard.js`,
`server/controllers/authController.js`, `client/src/context/AuthContext.jsx`,
`client/src/api/axiosClient.js`. The first commit that adds the auth code is dated 2026-08-08. The
original reasoning was not recorded; points marked (inferred) are reconstructed.

Risks:

* `JWT_SECRET` is not checked at startup. A missing secret fails only when a token is used (see [R-05 in §11](../02-arc42/11-risks-and-technical-debt.md)).
* The API has no rate limit on login, so password guessing is not slowed down (see [R-10 in §11](../02-arc42/11-risks-and-technical-debt.md)).
