<!-- shared: goldvalleysolutions/gvs-factory standards/bot-architecture.md @ 1914b1e0a6a559eee6b82b7e7751e9d584e70253. Change it at the source; /factory-reinitialize refreshes it. -->
# Gold Valley Bots: architecture and Core packaging

Standing rules for every bot. Check them on every plan, PR, and review. Each rule has an ID; the factory's reviewer cites it. IDs are never renumbered: a retired rule keeps its ID with "(retired)".

## Architecture (Mike, Nov 1 2026)

1. **BOT-001 One image per bot.** Each bot ships as a single Docker Hub image. No compose file, no sidecar services, no separate database server, no complex config.
2. **BOT-002 Pull and run.** The user's whole setup is `docker pull` then `docker run`. Nothing is needed beyond Docker running: no cloning, no building, no exotic setup.
3. **BOT-003 Built on Core.** Every bot is `FROM` the common Bot Core (`gvs-core-bot` / `goldvalleysolutions/core-bot`) image.
4. **BOT-004 Core + job layer.** A bot adds only what its job needs: role prompt, skills, tools, and the third-party integrations its job requires. Anything generic (chat, approvals, memory, admin, scheduling, storage, logging) belongs in Core.
5. **BOT-005 Same shape everywhere.** All bots share the same structure and patterns (the `bot/` pack: `role.md`, `bot.yaml`, `skills/`, `tools/`, theme). There are no one-off architectures.

Known gap: Resident Front Desk (an 8-container compose stack) must be rebuilt to meet these rules. Record it as debt, not an exception.

## Core packaging and security

Distilled from current `gvs-core-bot` `AGENTS.md` on `test`. These supersede older Oct 17 box documents wherever they disagree.

- **BOT-010 Pin Core.** Pin by `X.Y` / `X.Y.Z` (and `sha-*` where GHCR is used). Never tag or build from `latest` (never `latest`). Never publish `:latest`.
- **BOT-011 MCP only.** MCP (`/mcp`) is the only general external interface. No general REST API and no `/openapi.json`, `/docs`, or `/redoc`. The web UI session routes and `/health` are the other allowed routes. A bot may add a signature-verified inbound webhook under `/r/<slug>/` only when that integration needs one.
- **BOT-012 One DB.** One SQLite DB (`/data/bot.db`) plus `/data/bot.key`. Secrets encrypted at rest. Never commit keys, tokens, passwords, or `.env` files.
- **BOT-013 Setup.** Unconfigured boxes open `/setup`. Keys are write-only and masked. Root/GVS operator login is GVS-only (short-lived signed token); self-hosters get box admin only.
- **BOT-014 Stub default.** Default configuration and CI use the stub model and stub connectors: no network and no paid provider calls.
- **BOT-015 Approvals.** Tools in a bot's `approval_required` list never run straight from chat.
- **BOT-016 Git flow.** PRs go to `test`; only Mike merges `test` into `main`. A merge to `main` is the publish switch.
- **BOT-017 License.** Apache 2.0 with `NOTICE`.

Bot README shape: see `standards/readme-template.md`.
