English | [繁體中文](README.zh-TW.md)

# PartsRadarTW

A Taiwan PC parts price tracking platform and an independent full-stack project by C6Yelan: design, implementation and deployment. It is an unofficial price lookup tool that collects publicly listed product data from CoolPC (原價屋), stores price history in PostgreSQL, and exposes the data through a Next.js web UI, a small public API and a Discord bot.

Project site: https://partsradar.net/


## Overview

- Search and filter products by keyword, category, brand, price and status.
- Show the current price, the 30-day change, and price history over 7 / 30 / 90 days or all recorded data.
- Link each product to its original CoolPC page.
- Build a parts list in the browser (no account), adjust quantities, print it or export it as an Excel file.
- Discord bot: price reports, a personal daily report, target-price alerts, and a public price-movement report configured by server managers.

The build list is stored only in the current browser. The site has no member accounts and does not provide ordering, automatic purchase, compatibility checks or cross-store price comparison.

## Project focus

The project turns a third-party public listing into a queryable data set: scheduled collection, validation before storage, append-only price history in PostgreSQL, a bounded public API, Discord notifications, and deployment on a single host.

## Architecture

PartsRadarTW is a pnpm TypeScript monorepo. The web app, the crawler/Discord/ops processes and the database package share a database contract but keep separate runtimes. There is no queue or event bus; processes coordinate through PostgreSQL and named volumes (see [docs/architecture.md](docs/architecture.md)).

```mermaid
flowchart LR
  CoolPC[CoolPC public pages] --> Crawler[Crawler daemon]
  Crawler --> Snapshots[(Raw snapshot volume)]
  Crawler --> Database[(PostgreSQL)]
  CoolPC --> ImageJobs[Image cache jobs]
  Database --> ImageJobs
  ImageJobs --> Images[(Product image volume)]
  Database --> Web[Next.js web and API]
  Images --> Web
  Web --> Browser[Browser]
  Database --> Bot[Discord bot]
  Bot --> DiscordAPI[Discord API]
```

| Path | Responsibility |
| --- | --- |
| `apps/web` | Next.js / React UI, public API, product image serving, browser-side build list. |
| `apps/crawler` | CoolPC fetch and parser, product writes, raw snapshots, ops CLI, smoke checks and the Discord bot. |
| `packages/db` | Prisma schema, migrations, seed and client for PostgreSQL. |
| `packages/shared` | Contracts that must stay identical across apps. |

### Data acquisition

1. The crawler fetches fixed CoolPC category URLs with a source URL allowlist, manual redirect handling (at most 3, no loops or cross-origin), a content-type check, and a configurable delay between categories (default 8 seconds; the daemon runs one pass every 1800 seconds by default).
2. Content validation separates a valid product page from invalid content and a suspected block. A fetch, validation or parse failure does not overwrite the last valid product and price data.
3. Raw HTML is stored as gzip files deduplicated by content hash, with a cleanup daemon. Response metadata is written to PostgreSQL.
4. Each category is written in one transaction. A new price snapshot is added only when the price changes; otherwise only freshness is updated.

### Price tracking and notifications

- `price_snapshots` keeps the price history; `current_prices` points at the current snapshot instead of copying the price.
- The Discord bot implements its own Gateway WebSocket client (identify, heartbeat, reconnect) and REST calls; it does not use discord.js.
- Commands: `/price-report`, `/watch`, `/public-report settings`, `/bot help`, with per-user cooldowns. The public report permission (Manage Guild / Administrator) is checked again on every interaction.
- Discord data retention and deletion flows are in `packages/db/src/discord-privacy/`. See [docs/discord.md](docs/discord.md).

### Public API limits

The API ([docs/api.md](docs/api.md)) serves the official web UI and its contract may change with the site.

- Rate limiting by scope (read, list, movement, image) through a shared wrapper on every route; in production only `CF-Connecting-IP` is trusted.
- Bounded queries: page size at most 100, bounded search string and facet counts, price history capped at 256 points and 64 KiB with a statement timeout of 2.5 seconds.

### Deployment and security

- Docker Compose on a single host; the web app and PostgreSQL bind to 127.0.0.1 by default; an optional Cloudflare Tunnel profile provides the public entry (see [docs/deployment/](docs/deployment/)).
- Migrations use an administrative database role; long-running services use a lower-privilege runtime role configured by `packages/db/prisma/configure-runtime-role.ts`.
- Containers run as a non-root user with `read_only` and `cap_drop`; the Cloudflare token is passed as a file secret.
- CI ([.github/workflows/ci.yml](.github/workflows/ci.yml)) runs quality checks (`pnpm audit --prod`, Prisma validate, typecheck, Biome, tests, build), PostgreSQL integration tests, Playwright smoke tests, and an image check that starts the images read-only and scans them with Trivy for HIGH/CRITICAL findings.

## Technology stack

TypeScript, Next.js 16, React 19, PostgreSQL 18, Prisma 7 (`@prisma/adapter-pg`), cheerio, iconv-lite, sharp, Vitest, Playwright, Biome, Docker Compose.

## Data source and third-party content

- Product data is collected from publicly accessible CoolPC pages. This project is not affiliated with CoolPC.
- Product information and images belong to their respective rights holders. Prices are for reference only; check the original CoolPC page before buying.
- Values may be stale or wrong because of update timing, source page changes or parsing state. They are not live stock or transaction prices.
- Product images are downloaded from allowlisted sources, converted to WebP and served by this project (`/api/product-images/{id}.webp`).
- The crawler identifies itself with its own User-Agent and uses delays between requests.

## Development

See [CONTRIBUTING.md](CONTRIBUTING.md) for local setup and [.env.example](.env.example) for configuration. Typical workspace checks are typecheck, Biome lint, Vitest (core / ops / discord / db configs) and Playwright. Operations and recovery: [docs/operations/](docs/operations/).

## Limitations

- Only CoolPC is supported as a source.
- The rate limiter keeps counters in the memory of a single process; counters reset on restart and are not shared between instances. Trusting only `CF-Connecting-IP` assumes the web app is not exposed directly.
- Filesystem locks only coordinate processes on the same host.

## Documentation

| Topic | Document |
| --- | --- |
| Development and local setup | [CONTRIBUTING.md](CONTRIBUTING.md) |
| Security reports | [SECURITY.md](SECURITY.md) |
| System components and data flow | [docs/architecture.md](docs/architecture.md) |
| Public API | [docs/api.md](docs/api.md) |
| Discord bot | [docs/discord.md](docs/discord.md) |
| Deployment | [docs/deployment/](docs/deployment/) |
| Operations | [docs/operations/](docs/operations/) |

## License

[MIT](LICENSE)
