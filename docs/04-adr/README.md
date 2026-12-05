# Architecture Decision Records

This folder records the significant technical decisions of the CodeAlpha E-Commerce Store in the
[MADR](https://adr.github.io/madr/) format: one file per decision, numbered, never deleted.

| ADR | Title | Status | Date |
|-----|-------|--------|------|
| [0001](0001-use-markdown-architectural-decision-records.md) | Use Markdown Architectural Decision Records | accepted | 2026-12-06 |
| [0002](0002-use-mern-stack.md) | Use the MERN stack | accepted | 2026-08-08 |
| [0003](0003-separate-spa-and-json-api.md) | Separate the React app and the JSON API | accepted | 2026-08-08 |
| [0004](0004-jwt-bearer-auth-with-bcrypt.md) | Use JWT bearer tokens with bcrypt passwords | accepted | 2026-08-08 |
| [0005](0005-server-derived-prices-and-stock-rollback.md) | Derive prices on the server and roll back stock on failure | accepted | 2026-08-08 |
| [0006](0006-env-driven-deployment-atlas-render-vercel.md) | Deploy with environment variables to Atlas, Render and Vercel | accepted | 2026-08-20 |

ADR-0002 to ADR-0006 were backfilled from the code on 2026-12-05 and converted to MADR on
2026-12-06. Their dates are the earliest git evidence for each decision. The original reasoning
was not recorded, so points marked `(inferred)` are reconstructed. ADR-0001 replaces the earlier
Nygard-format record of the same number.

## Adding a decision

1. Copy [template.md](template.md) to the next free number: `NNNN-short-title.md`.
2. Fill it in with `status: proposed` while the change is under review, or with `status: accepted` when it is committed with the code change.
3. Set `status: accepted` once the decision is merged or committed, and add a row to this table and to [arc42 §9](../02-arc42/09-architecture-decisions.md).
4. To change an accepted decision, write a new ADR and set the old one to `superseded by ADR-NNNN`. Do not edit the old ADR's content.
