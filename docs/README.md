# CodeAlpha E-Commerce Store: documentation

The E-Commerce Store is a full-stack MERN demo: a React single page app calls a JSON API built
with Express and MongoDB. It was built for the CodeAlpha Full Stack Development internship
(Task 1). Shoppers browse a product catalog, add items to a cart, check out with shipping
details (no payment is processed), and view their order history.

## The five pillars

| # | Pillar | What it answers | Start here |
|---|--------|-----------------|------------|
| 1 | Docs as Code | How these docs are written, reviewed and kept current | [01-docs-as-code](01-docs-as-code/README.md) |
| 2 | arc42 | The whole architecture, in 12 standard sections | [02-arc42](02-arc42/README.md) |
| 3 | C4 model | Architecture diagrams: context → containers → components → code | [03-c4-model](03-c4-model/README.md) |
| 4 | ADR (MADR) | Why each significant technical decision was made | [04-adr](04-adr/README.md) |
| 5 | RTM | Requirement → design → code → test, and the gaps | [05-rtm](05-rtm/README.md) |

## Where to start

| You are… | Read |
|----------|------|
| New to the project | [arc42 §1 Introduction](02-arc42/01-introduction-and-goals.md), then [C4 Level 1](03-c4-model/01-system-context.md) and [Level 2](03-c4-model/02-container.md) |
| About to change the code | [Docs as Code guide](01-docs-as-code/README.md) and [ADR index](04-adr/README.md) |
| Reviewing or testing | [Traceability matrix](05-rtm/README.md) |
| Running or deploying it | [arc42 §7 Deployment view](02-arc42/07-deployment-view.md) |

## Other documentation

These files were written by the project and are not part of the five pillars. They are left as
they are.

- [../README.md](../README.md): project overview and local setup.
- [../DEPLOY.md](../DEPLOY.md): step-by-step hosting guide (MongoDB Atlas, Render, Vercel).
- [../ARCHITECTURE.md](../ARCHITECTURE.md): short architecture note.
- [../CLAUDE.md](../CLAUDE.md): command and rule notes for the coding assistant.
- [../Instruction.md](../Instruction.md): the original task instructions.
- [../client/README.md](../client/README.md): the client package's README.
- Area notes at the repository root: `ClientApp.md`, `ClientAPI.md`, `ClientComponents.md`,
  `ClientPages.md`, `ClientState.md`, `ServerApp.md`, `ServerControllers.md`,
  `ServerMiddleware.md`, `ServerModels.md`, `ServerRoutes.md` and `MongoDB.md`.

## Status

| Generated | Commit | Scope |
|-----------|--------|-------|
| 2026-12-06 | `8015475` | Whole repository. Migrated from the 2026-12-05 layout (`docs/architecture`, `docs/adr`, `docs/requirements`) to the five pillars. |
