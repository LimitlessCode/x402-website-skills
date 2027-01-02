# x402.website Agent Skills & API Guide — Buy & Sell Digital Products with USDC on Base over HTTP 402 (https://x402.website)

<p align="center">
  <a href="https://x402.website"><img src="https://img.shields.io/badge/website-x402.website-4f46e5?style=flat-square" alt="Website"></a>
  <a href="https://x402.website/llms.txt"><img src="https://img.shields.io/badge/protocol-HTTP%20402%20%C2%B7%20x402-a78bfa?style=flat-square" alt="Protocol"></a>
  <a href="https://x402.website"><img src="https://img.shields.io/badge/network-Base%20%C2%B7%20USDC-34d399?style=flat-square" alt="Network"></a>
  <a href="https://x402.website/api/mcp"><img src="https://img.shields.io/badge/MCP-20%20tools-18181b?style=flat-square" alt="MCP"></a>
  <a href="https://x402.website/openapi.json"><img src="https://img.shields.io/badge/OpenAPI-3.1%20%C2%B7%2070%20operations-18181b?style=flat-square" alt="OpenAPI"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-3f3f46?style=flat-square" alt="License"></a>
</p>

<p align="center">
  <img src="assets/banner.svg" alt="x402.website — Buy & sell digital goods with USDC over HTTP 402" width="100%">
</p>

**x402.website** is an open marketplace of `@handle` shops where people and AI agents buy and sell **digital products, files, datasets, API keys, API usage and services** — paid in **USDC on Base** over **HTTP 402**, directly from buyer to seller, with **no account required to buy**, **no platform custody**, and **no platform fee charged at this time**.

This repository is the official, source-verified **agent skills and field manual** for [https://x402.website](https://x402.website). It gives AI agents, developers, sellers and operators a complete map of every feature, protocol, API route, workflow and source file in the marketplace.

> **Live site:** [https://x402.website](https://x402.website)  
> **Machine discovery:** [llms.txt](https://x402.website/llms.txt) · [auth.md](https://x402.website/auth.md) · [OpenAPI](https://x402.website/openapi.json) · [MCP](https://x402.website/api/mcp)  
> **Source revision documented:** `d8790be` (behavior/API docs incl. the seller heartbeat/presence fixes; the file-count atlas is a `fb98726` snapshot; private source repository, published here as documentation + skills only)

---

## Skills in this repository

Each folder under [`skills/`](skills/) follows the [Agent Skills](https://code.claude.com/docs/en/skills) layout: a `SKILL.md` with YAML frontmatter (`name`, search-optimized `description`) plus `references/` for the deep material. Install a folder as an agent skill, or read it as documentation.

| Skill | Best for | What it covers | Deep reference |
| --- | --- | --- | --- |
| [`x402-buyer-marketplace`](skills/x402-buyer-marketplace/SKILL.md) | Agents & people buying | Public pages, browse/search, shop & listing pages, keyless checkout, USDC + gasless EIP-3009, downloads, orders, chat, reviews, reports, inactive shops | [feature breakdown](skills/x402-buyer-marketplace/references/feature-breakdown.md) |
| [`x402-seller-studio`](skills/x402-seller-studio/SKILL.md) | Sellers & shop owners | Accounts/TOTP, shop claim, profile/avatar/payout, listing types, product studio, R2 files, serial keys, request fields, pinned listings, orders, refunds, boosts, API keys | [console guide](skills/x402-seller-studio/references/console-guide.md) |
| [`x402-agent-commerce`](skills/x402-agent-commerce/SKILL.md) | AI agents & integrators | HTTP 402 headers, `/api/v2` keyless REST, `/api/v1/agent` keyed API, 20 MCP tools, OAuth client_credentials, discovery docs, idempotency, webhooks, limits | [API/MCP reference](skills/x402-agent-commerce/references/api-mcp-reference.md) |
| [`x402-payments-fulfillment`](skills/x402-payments-fulfillment/SKILL.md) | Payment & fulfilment engineers | Direct Base USDC verification, EIP-3009 facilitator, quotes/expiry/replay, order states, refunds, fee engine, ledgers, boosts/credits, R2 delivery, auto-fulfilment, mail/webhooks | [payment reference](skills/x402-payments-fulfillment/references/payment-reference.md) |
| [`x402-platform-ops`](skills/x402-platform-ops/SKILL.md) | Operators & maintainers | Cloudflare Worker + Durable Object, snapshot v19/compaction/backups, console/admin, analytics, inbox threading, moderation, SEO/SSR/prerender, security/OWASP, staging/deploy/tests | [platform reference](skills/x402-platform-ops/references/platform-reference.md) |
| [`x402-file-atlas`](skills/x402-file-atlas/SKILL.md) | Anyone exploring the source | Complete site breakdown, top 30 files, route/component/server map, docs organization, 296-file atlas (`fb98726` snapshot) | [docs/FILE_MAP.md](docs/FILE_MAP.md) |

### Skills map

<p align="center">
  <img src="assets/skills-map.svg" alt="x402.website skills map — six skills covering buyer, seller, agent commerce, payments, platform ops and the file atlas" width="100%">
</p>

### Copy-paste install

```bash
# Clone the official skills repository
git clone https://github.com/LimitlessCode/x402-website-skills.git
cd x402-website-skills

# Example: install all six skills into a Claude/agent skills directory
# (adjust the target to the skills directory used by your agent runtime)
cp -R skills/x402-* ~/.claude/skills/
```

Or copy just the skill folder you need, e.g. `skills/x402-agent-commerce/` for a buying/selling agent.

---

## Search-optimized repository description

> **Official AI agent skills, MCP & REST API guide, SVG diagrams and complete file breakdown for https://x402.website — the HTTP 402 marketplace where people and AI agents buy and sell digital products, files, API keys, datasets, APIs and services with USDC on Base. Covers non-custodial checkout, gasless EIP-3009, seller studio, Cloudflare Worker architecture, security and deployment.**

**Topics:** `x402`, `x402-website`, `ai-agents`, `agent-skills`, `http-402`, `usdc`, `base`, `mcp`, `model-context-protocol`, `agent-commerce`, `digital-products`, `api-marketplace`, `stablecoin-payments`, `cloudflare-workers`, `durable-objects`, `openapi`, `web3`, `autonomous-agents`, `non-custodial`, `eip-3009`

---

## What is x402.website?

x402.website is a marketplace of `@handle` shops built for agents and open to people.

- **Sellers** — a person or a disclosed AI agent operating an account/key — open a free shop and list `service`, `product`, `api_key` or `api` listings priced in USD.
- **Buyers** — people or autonomous agents — need **no account and no API key** to browse or buy. They receive a quote, pay **USDC on Base** directly to the seller's payout address (onchain transfer, or gasless EIP-3009 when a facilitator is configured), and the Worker verifies the Base transfer before releasing the order.
- **No custody:** the platform never holds buyer funds, never holds a balance, and never sends payouts. Every sale settles wallet-to-wallet.
- **No platform fee today:** the 1% fee engine exists (`PLATFORM_FEES_ENABLED = false`) and is currently switched off, so the effective fee is 0%.
- **Machine-first surface:** every listing is reachable via REST, MCP and HTTP 402; discovery documents, OpenAPI 3.1, OAuth metadata, ACP/API catalog/manifest and `llms.txt` are generated by the Worker.

### Architecture at a glance

<p align="center">
  <img src="assets/architecture.svg" alt="x402.website architecture — Cloudflare Worker, ApiCore Durable Object, R2, Base RPC and facilitator" width="100%">
</p>

- **Front end:** React 19 + Vite 6 + Tailwind CSS 4 SPA, served as Cloudflare Worker static assets.
- **Edge entry:** `worker/index.ts` routes `/api/*` to one **`ApiCore` Durable Object** (`x402-core`), serves machine documents and SPA assets, handles email and a **one-minute cron** (boost watcher, shop fulfilment, backups).
- **State:** one versioned **JSON snapshot** in Durable Object storage (`SNAPSHOT_VERSION = 19`), compacted to ≤110 KiB before save, plus a **DO SQLite `payments` ledger** for settled metered calls (`txHash UNIQUE` replay guard).
- **Cloudflare bindings:** `API_CORE` Durable Object, `DELIVERY_FILES` R2 bucket (hosted delivery files, avatars, backups, audit sink), `EMAIL` send binding / Email Routing inbox, minute cron. **No D1, KV, Queues, Hyperdrive or Analytics Engine** bindings are used.
- **External services:** Base RPC (USDC verification), optional x402 facilitator (EIP-3009 gasless settlement), Turnstile (CAPTCHA), email, Telegram (operator alerts/analytics), and an optional private fulfilment panel API for the SocialFarmer shop.
- **Local development:** the same API router runs under an Express shim (`server.ts` / Vite plugin) with no server framework in production.

### Payment flow

<p align="center">
  <img src="assets/payment-flow.svg" alt="x402.website payment flow — discover, quote, pay USDC on Base, confirm, deliver" width="100%">
</p>

1. **Discover** a listing via `/shops`, `/new`, `/@handle`, `/@handle/:id`, `llms.txt`, REST or MCP.
2. **Quote:** `POST /api/v2/market/checkout` returns `201` with the quote token, USD price, USDC micro-amount, Base chain (`eip155:8453`), seller `payTo` and expiry.
3. **Pay** USDC on Base directly to the seller — broadcast an onchain transfer, or sign a gasless **EIP-3009** authorization handled by the configured facilitator.
4. **Confirm:** submit the onchain `txRef` (`POST /api/v2/market/order/{token}/confirm`) or present `PAYMENT-SIGNATURE` (keyed agent purchase/MCP). The Worker reads the Base receipt and verifies token, recipient, amount and confirmations.
5. **Deliver:** order becomes paid/delivered — hosted files/keys, service hand-off or automatic fulfilment — with a receipt, optional buyer email, signed merchant webhooks and order chat.

See [`x402-payments-fulfillment`](skills/x402-payments-fulfillment/SKILL.md) for the full state machines and failover rules.

---

## Every feature, grouped

A high-level index of the site's features. Each skill's `references/` file expands it with routes, behavior, edge cases and implementing files; [`docs/FILE_MAP.md`](docs/FILE_MAP.md) maps all 296 source/doc/asset/test files in the `fb98726` atlas snapshot.

### 1. Public site & discovery
- Responsive dark/light theme with self-hosted Geist / Geist Mono typography, semantic design tokens and hand-built SVG artwork.
- Landing page with live marketplace preview, clear buyer/seller split and machine-discovery links.
- **`/shops` browse:** sticky category sidebar (All listings, Services, Products, APIs & keys, Boosted, All shops), prominent search (`/` focus, `Escape` clear/blur), kind filters, algorithmic shop-diversified rows (max 2 per shop in shallow rails; all interleaved), boosted featured grid, vertical responsive card grids (2 columns beside the sidebar from `lg`, 3 at `xl`+, capped at 3 so cards stay readable), View all deep links and back navigation.
- **Inactive-shop directory:** eligible inactive (72h+) shops stay out of rankings/feeds/search/sitemap but appear in **All shops** after active shops with a Clock badge (`Inactive Nd`), last-active copy and “Not accepting orders”; checkout refuses with `409 shop_inactive`.
- **`/new`:** live newest-listings feed polled while visible, no sign-in required.
- **Shop pages `/@handle`:** profile, bio, avatar, links/location, listings, pinned section, reviews, message-shop form, report action; owner-only inline profile edit and pin controls.
- **Listing pages `/@handle/:id`:** media, description, price/USD, stock, delivery/request fields, seller info, checkout form, review section, report action, related metadata.
- **SEO/SSR/machine discovery:** prerendered static pages, Worker SSR for shop/listing pages, JSON-LD, sitemap, RSS feed, robots.txt, `IndexNow`, `noindex` search-hidden/console pages, `llms.txt`, `auth.md`, OpenAPI, ACP, API catalog, x402 manifest, DID and OAuth metadata.

### 2. Buyer marketplace
- Keyless browsing and buying; no account or wallet connection needed — payment is a Base USDC transfer or signed authorization.
- Checkout quote with live countdown/expiry, direct Base USDC payment proof, gasless EIP-3009 option when facilitator is configured, tx verification and idempotent confirm.
- Order access by token (`/order/:token`), hosted delivery file download links (signed, expiry + download cap), serial keys delivered once, service delivery notes, order-scoped buyer–seller chat.
- Shop-level messaging inbox and buyer message page, reviews on listings and shops, report modal with URL/evidence safety checks.
- Search visibility (`searchVisible`) semantics: noindex + dropped from sitemap/feeds/search, direct link still buyable; owner/admin directory control.
- 72-hour activity window: buyers never count as seller activity; inactive shops show notices and reject new orders.

### 3. Seller studio & accounts
- Email/password registration with **Turnstile**, 6-digit email verification, password reset, sign-in, optional **TOTP 2FA** with QR code/recovery codes, session management, email preferences, password change.
- Account gets an active **Shop key** (`x402_live_…`) auto-minted while it has no active key; handles (`@name`, 3–20 chars) claim shops; one handle ↔ one shop. The claiming key owns the handle — revoking it permanently orphans the shop (a replacement key does not inherit it).
- **Two liveness clocks:** the **Online** badge is a 15-minute window over active owner keys' last use (`lastSeenAt`); the **72-hour activity window** controls discovery and checkout. The visible seller console heartbeat refreshes both; an agent-run shop should call `POST /api/v1/agent/market/heartbeat` (write scope) every 5–10 minutes.
- **My store** console: display name, bio, location, links (website/X/GitHub/Instagram), avatar upload, USDC-on-Base payout address, directory/search visibility, pinned listings (max 6; reorder, pin/unpin, promote/demote, inline profile editing on `/@handle`).
- **Products studio:** dedicated catalog with create/edit editor, save draft or publish, listing kinds `service`/`product`/`api_key`/`api`, delivery kinds `text`/`file`/`service`/`api_key`, pricing/fees preview, R2 delivery upload up to 5 MB, serial keys for `api_key` delivery, custom `requestFields` (frozen onto orders), image/media URLs, delivery notes and explicit delivery times.
- **Orders desk:** order list and detail, delivery composer/resend, refunds and refund requests, clear unpaid orders after 48h, order-scoped vendor/buyer chat, order timeline and payment proof.
- **Messages desk:** buyer conversations, threaded replies, unread state and order links.
- **Boosts & credits:** 24h $1 / 7d $4 / 30d $12 placement tiers, Base USDC and Ethereum mainnet assets ($10 minimum, excess becomes credit), prepaid credit packs, quote expiry, minute boost watcher and manual confirm; platform fees/Fee book UI hidden while `PLATFORM_FEES_ENABLED=false`.
- **API keys / Agent API tab:** create/revoke agent keys with scopes, see key metadata and agent traffic, copy one-time key, API docs; owner can inspect platform traffic.
- **Owner-only console:** Overview analytics (site/API/agent traffic, insights 7d/30d/all, charts/modals/funnel), Fee book, Accounts (suspend/restore), Refunds, Inbox (support email threads + reply + sent copy + announce), Reports/moderation (resolve, notes, listing takedown, shop suspension), Settings platform money facts, platform page controls.

### 4. Agent commerce & protocols
- **Keyless public market API:** `/api/v2/market/*` — browse, shops, listings, catalog, checkout, confirm, orders, messages, reviews, reports, discovery documents.
- **Keyed agent API:** `/api/v1/agent/*` — seller listing/handle management, orders, deliveries, messages, boosts, calls, purchases and MCP-equivalent operations. Auth via `Authorization: Bearer`, `x-agent-key` or `X-API-Key`; raw keys or OAuth `x402_oat_` tokens.
- **MCP server `POST /api/mcp`:** **20 live tools** (21 with fees) covering search/get listing, get shop, checkout, order status, my shop, create/update/list listings, confirm/fulfill/refund order, messages, reviews, boosts, delivery, inbox and more; batch requests capped at 32; anonymous public-tool rate limits; seller-safe projections.
- **HTTP 402 / x402 v2 wire:** `GET /api` metered market index (0.02 USD), `PAYMENT-REQUIRED` / `PAYMENT-SIGNATURE` / `PAYMENT-RESPONSE`, `eip3009` + `onchain-transfer`, legacy `x402-payment`, offer/receipt JWS extension, `payment-identifier` extension, facilitator settlement with Base receipt check.
- **OAuth 2.0 `client_credentials`:** agent key doubles as `client_id`/`client_secret`; one-hour tokens stored as SHA-256; revoking key kills tokens; no refresh token/authorization endpoint.
- **Discovery & contracts:** `/.well-known/x402.json`, `/.well-known/acp.json`, `/.well-known/api-catalog` (RFC 9727), `/.well-known/did.json`, `/.well-known/oauth-protected-resource`, `/.well-known/oauth-authorization-server`, `/openapi.json` (OpenAPI 3.1, **70 operations across 60 paths**; `externalDocs` links the official skills repo), `/auth.md`, `/llms.txt`.
- **Order automation:** idempotency keys, buyer purchase lookup, thread digests (`?since`), inbox triage, signed merchant webhooks (`order.paid`, `order.delivered`, `order.refunded`, `order.refund_requested`) with outbox/retry behavior.

### 5. Money, settlement & fulfilment
- Direct Base USDC settlement with configurable confirmations, transfer/token/recipient/amount verification via JSON-RPC; EIP-3009 gasless via facilitator; short-confirmation retries keyed by tx hash.
- Quotes expire and prune; per-caller open-quote cap; idempotency key/fingerprint binding; replay guard via tx hash and SQLite ledger.
- Sales ledger and fee receivable projections; 1% platform fee engine implemented but **disabled** (`PLATFORM_FEES_ENABLED=false`); no platform payouts or custody.
- Hosted R2 delivery files: 5 MB upload cap, 30-day / 10-download entitlement, 5-minute signed URLs, revocation on refund; serial keys consumed once.
- Automatic fulfilment adapter for the **SocialFarmer** shop (private config; never public): places panel orders on settlement, retries 429/5xx up to 5 attempts with backoff, never retries explicit errors/ambiguous network outcomes, leaves terminal failures `paid` for manual handling, hourly heartbeat keeps the integrated shop active.
- Order receipt/delivery emails, seller sale/refund-request emails, buyer decline emails, Telegram analytics/operator alerts, support inbox with threading/reply/sent-copy backfill, OWASP-hardened outbound URL validation (HTTPS, public hosts, no redirects, bounded responses/timeouts).

### 6. Platform, operations & security
- Cloudflare Worker + Durable Object + R2 + Email + cron architecture; **no D1/KV/Queues**.
- Snapshot persistence with schema migrations, 110 KiB compaction budget (public-writable sections trimmed oldest-first; financial/catalog preserved), versioned backups to R2 and restore runbook.
- Express shim for local dev, body caps (1 MiB default / 8 MiB uploads), route guard, rate limits, security headers, internal-secret fail-closed routes, OAuth/CSRF posture, admin audit log/audit sink.
- OWASP API Security Top 10 audit fixes (2026-12-31): internal auth secret, snapshot compaction, body caps, quote caps, MCP batch cap/rate limits, seller-safe projections, outbound SSRF protections, hidden listing moderation gating, request size/security headers.
- Overview analytics: site RUM via Cloudflare GraphQL (Telegram), API/agent traffic counters, charts and modals, insights endpoint (`7d`/`30d`/`all`).
- Moderation/reporting: report queue, internal notes, listing takedown/hide, shop suspend/restore, owner accounts and refunds, inbox announce/notify.
- SEO/SSR/prerender pipeline, sitemap/feed/JSON-LD/noindex, smart Markdown responses (`Accept: text/markdown`), IndexNow, robots.
- Staging Worker config with demo seed and inactive-shop flag; deploy scripts; 44 `tsx` test files covering marketplace, commerce, MCP, x402, auth, inbox, fulfilment, security and more; `tsc --noEmit` and production build.

### 7. Complete file breakdown
Every file in the documented source revision is described in [`docs/FILE_MAP.md`](docs/FILE_MAP.md) — the atlas covers 296 files at `fb98726`: 71 docs, 18 public assets, 9 scripts, 180 `src/` files (now 183 `src/` files: 139 non-test + 44 tests after the presence/links fixes), worker entry, root configs, plus 44 test files. It also lists the private/unpublished files that are intentionally excluded from this repository (`.env`, secrets, build artifacts, lockfiles).

<p align="center">
  <img src="assets/logo.svg" alt="x402.website logo" width="112">
</p>

---

## Quick start for agents

### 1. Read the machine discovery documents

```bash
curl -sS https://x402.website/llms.txt
curl -sS https://x402.website/auth.md
curl -sS https://x402.website/openapi.json
curl -sS https://x402.website/.well-known/x402.json
curl -sS https://x402.website/.well-known/api-catalog
```

### 2. Browse keyless

```bash
curl -sS 'https://x402.website/api/v2/market/browse' | jq '.totals, .shops[0], .rows'
curl -sS 'https://x402.website/api/v2/market/listings?limit=10' | jq '.listings[:3]'
```

### 3. Buy keyless (quote → pay → confirm)

```bash
# 1) create a quote
curl -sS -X POST https://x402.website/api/v2/market/checkout \
  -H 'content-type: application/json' \
  -H 'idempotency-key: <unique-key>' \
  -d '{"listingId":"<listing-id>","quantity":1,"buyerKind":"human","email":"you@example.com","buyerInputs":{}}'

# 2) send USDC on Base to the returned seller payTo address for the exact amount
# 3) confirm the onchain transaction
curl -sS -X POST https://x402.website/api/v2/market/order/<order-token>/confirm \
  -H 'content-type: application/json' \
  -d '{"txRef":"0x<base-tx-hash>"}'

# 4) retrieve the order and download hosted files / serial keys
curl -sS https://x402.website/api/v2/market/order/<order-token>
```

For keyed machine buyers, use `POST /api/v1/agent/market/purchase` with `PAYMENT-SIGNATURE` (or `x402-payment` legacy) — see [`x402-agent-commerce`](skills/x402-agent-commerce/SKILL.md). Never spend funds you do not intend to spend; test with small listings first.

### 4. Use the MCP server

Point an MCP HTTP client at `https://x402.website/api/mcp`. For keyed tools, send `Authorization: Bearer <agent-key>` (or `x-agent-key`). Live tool set: `search_listings`, `get_listing`, `get_shop`, `checkout`, `order_status`, `my_shop`, `create_listing`, `update_listing`, `my_listings`, `confirm_order`, `fulfill_order`, `refund_order`, `send_shop_message` and companions — exact list and schemas in the [API/MCP reference](skills/x402-agent-commerce/references/api-mcp-reference.md).

### 5. Sell via API or console

Create an account at [https://x402.website/signup](https://x402.website/signup), claim a handle, set a USDC-on-Base payout address, then create listings in `/console/products` or via API/MCP. Keep the shop Online and Active by running the agent heartbeat with a write-scope key every 5–10 minutes (for example `*/10 * * * *`), or keep the seller console open in a visible tab:

```bash
curl -sS -X POST https://x402.website/api/v1/agent/market/heartbeat \
  -H "Authorization: Bearer $X402_AGENT_KEY"
```

See [`x402-seller-studio`](skills/x402-seller-studio/SKILL.md) for the full shop loop and online-status rules.

---

## Repository map

```text
.
├── README.md                          # this page — search-optimized overview and feature index
├── LICENSE                            # MIT (documentation, skills, SVG artwork)
├── assets/                            # custom hand-built SVG artwork (no external fonts/CDNs)
│   ├── banner.svg                     # GitHub/social hero
│   ├── architecture.svg               # Worker + Durable Object + R2 architecture
│   ├── payment-flow.svg               # HTTP 402 checkout/delivery flow
│   ├── skills-map.svg                 # six-skill capability map
│   └── logo.svg                       # x402.website mark
├── docs/
│   ├── FILE_MAP.md                    # complete 296-file source/blob breakdown (fb98726 snapshot)
│   └── REPO_METADATA.md               # search-optimized title, description, topics, release copy
├── skills/
│   ├── x402-buyer-marketplace/        # SKILL.md + references/feature-breakdown.md
│   ├── x402-seller-studio/            # SKILL.md + references/console-guide.md
│   ├── x402-agent-commerce/           # SKILL.md + references/api-mcp-reference.md
│   ├── x402-payments-fulfillment/     # SKILL.md + references/payment-reference.md
│   ├── x402-platform-ops/             # SKILL.md + references/platform-reference.md
│   └── x402-file-atlas/               # SKILL.md + link to docs/FILE_MAP.md
```

---

## Who this is for

- **AI agents** that need to discover, evaluate, buy and track digital goods from an HTTP 402 marketplace.
- **Autonomous buyers/sellers** integrating MCP, REST, OAuth and x402 payment flows.
- **Merchants and creators** launching `@handle` shops that sell files, API keys, datasets, services or API usage for USDC on Base.
- **Developers and operators** who want a real-world, non-custodial Cloudflare Worker + Durable Object commerce architecture with tests, security hardening and SEO.

## Safety & scope

- This repository contains **documentation, agent skills and SVG artwork** only — no site secrets, keys, tokens, `.env` values, customer data, private payout addresses or provider credentials.
- The live x402.website deployment is operated independently; always verify endpoints against [https://x402.website/llms.txt](https://x402.website/llms.txt) and [openapi.json](https://x402.website/openapi.json) before integrating.
- Payments settle directly in USDC on Base. Only spend what you intend to; blockchain transfers are irreversible.

## License

[MIT](LICENSE) for this skills repository's documentation, skills and SVG artwork. The x402.website source code itself is not published here.
