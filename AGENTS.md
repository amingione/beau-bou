# beau-bou: Be-YOU-tiful Boutique Shopify theme

Layers on `~/AGENTS.md` and the GitHub root `AGENTS.md`. Shopify Online Store
2.0 theme for Be-YOU-tiful Boutique by Michele (Punta Gorda, FL), forked from
Dawn 16.0.0. Setup and commands are in `README.md`.

- **Pushes reach the connected theme, not the live store.** Remote
  `amingione/beau-bou`, branch `main`. Shopify's GitHub integration is connected
  to `main`: a push updates that theme in the client's theme library (it is not
  the published storefront; Amber, 2026-11-26), and Shopify writes theme-editor
  saves back as commits. Commit locally; do not push without Amber's say-so;
  pull first.
- **Stores** (`shopify.theme.toml`): dev `v0m0hb-x3`, client `xapm2f-fr`.
- **Env:** `.env.local` is a symlink to
  `~/.env-store/BE_YOU_TIFUL/beau-bou/.env.local`.
- **Client material:** `~/LocalStorm/Work/Be-YOU-tiful Boutique/`.
  `docs/images/` holds gitignored links into it.
- **Outputs:** `Claude outputs/` is gitignored scratch for this repo; durable
  deliverables go to `~/Claude/Artifacts/`.
- **Sister repo:** `../beau-bou-app`, the boutique's Shopify app on Railway.
- This client is unrelated to House of Rose. Do not fold this repo into House
  of Rose work unless Amber asks.
