# 9. Architecture decisions

The decisions behind the design are recorded as ADRs in [../04-adr/](../04-adr/README.md), in
MADR format. Every ADR is listed here.

| ADR | Title | Status | Date |
|-----|-------|--------|------|
| [0001](../04-adr/0001-use-markdown-architectural-decision-records.md) | Use Markdown Architectural Decision Records | accepted | 2026-12-06 |
| [0002](../04-adr/0002-use-mern-stack.md) | Use the MERN stack | accepted | 2026-08-08 |
| [0003](../04-adr/0003-separate-spa-and-json-api.md) | Separate the React app and the JSON API | accepted | 2026-08-08 |
| [0004](../04-adr/0004-jwt-bearer-auth-with-bcrypt.md) | Use JWT bearer tokens with bcrypt passwords | accepted | 2026-08-08 |
| [0005](../04-adr/0005-server-derived-prices-and-stock-rollback.md) | Derive prices on the server and roll back stock on failure | accepted | 2026-08-08 |
| [0006](../04-adr/0006-env-driven-deployment-atlas-render-vercel.md) | Deploy with environment variables to Atlas, Render and Vercel | accepted | 2026-08-20 |

**Evidence:** `docs/04-adr/`, git history (`git log --diff-filter=A`)
