---
name: x402-platform-ops
description: Platform engineering and operator manual for https://x402.website architecture — one Cloudflare Worker fronting a single ApiCore Durable Object, R2 bucket, EMAIL binding and every-minute cron for a React/Vite marketplace SPA. Covers Cloudflare Worker deliver() routing, Durable Object snapshot persistence (v19, 110 KiB compaction, R2 backups, restore), console admin and owner controls, admin audit, Overview analytics with insights, funnel and charts, Inbox threading and sent copies, Reports and moderation (suspend, takedown), SEO SSR prerender, sitemap, feed, JSON-LD, noindex, IndexNow and robots, security headers, OWASP API Top 10 fixes, rate limits, body caps, internal auth, OAuth and CSRF posture, email, Turnstile and Telegram bot, 72-hour heartbeat and inactive shops, staging deploy and demo seed, wrangler.jsonc, DESIGN.md system, testing and deploy commands. Use for x402.website ops, Worker debugging, Durable Object state, admin console, SEO/SSR regressions and security audits.
---

# x402.website Platform Ops (https://x402.website) — Cloudflare Worker, ApiCore Durable Object, Admin Console, SEO SSR, Security and Deploy

Operator and platform-engineering manual for **https://x402.website**, the x402 marketplace that sells
digital goods, services, API keys and metered APIs for USDC on Base. Everything here was verified
against the source in the x402.website source repository (revision `d8790be`, plus the presence/heartbeat fixes); where the long-form docs disagree with
the code, this skill says so and follows the code.

This skill is the platform/operator half of the repository. If you are buying, selling, or writing an
agent against x402.website instead of running it, jump to [Sibling skills](#22-links-sibling-skills-and-atlas).

## When to use this skill

- Deploying or rolling back the Worker (production `x402-shop` or staging `x402-shop-staging`).
- Debugging the Worker request ladder, `ApiCore` Durable Object behaviour, snapshot persistence, backups
  or a 503 `storage_unavailable`.
- Working on `/console` owner surfaces: Overview analytics, Inbox, Reports/moderation, Accounts, Audit,
  Refunds, Settings.
- Fixing SEO/SSR regressions (prerender, sitemap, JSON-LD, `noindex`, canonical, `Vary: Accept`, markdown
  negotiation, IndexNow, robots.txt).
- Security work: security headers, CSP hash, internal auth, rate limits, body caps, OWASP API Top 10
  follow-ups, SSRF posture.
- Answering "what does x402.website actually use on Cloudflare?" — and the answer is deliberately small.

## 0. Hard truths to state before anything else

- **No D1, no KV, no Queues, no Analytics Engine, no Hyperdrive.** Neither `wrangler.jsonc` nor the
  source declares any of them. Verified by grep. Do not invent them, do not "add a KV cache", and do not
  claim they exist in docs.
- **One Durable Object class, one instance.** `ApiCore` (`API_CORE` binding), instance name `x402-core`,
  created with `new_sqlite_classes`. Every `/api` request in the world funnels through it.
- **One versioned JSON snapshot is the whole mutable state** (`state` key in DO storage),
  `SNAPSHOT_VERSION = 19`, compacted to ≤ 110 KiB before `put` because the DO value limit is 128 KiB.
  Metered payment receipts are the one exception — they live in a DO SQLite table (`payments`).
- **One R2 bucket does four jobs**: hosted delivery files, hosted shop avatars, snapshot backups
  (`backups/`), and the admin audit sink (`audit/entries/`).
- **The cron calls two secret-guarded internal DO routes** (plus the DO's own `/__snapshot` for
  backups); there is no public cron trigger.

## 1. System at a glance

| Piece | Implementation | Notes |
| --- | --- | --- |
| Front end | React 19 + Vite 6 + Tailwind 4 SPA, built to `dist/` | Served as Worker **static assets** (`ASSETS`), `html_handling: "none"`, `run_worker_first: ["/*"]`, SPA fallback |
| Edge entry | `worker/index.ts` default export: `fetch`, `scheduled`, `email` | 803 lines; also exports `ApiCore` |
| API host | Durable Object `ApiCore`, one instance `x402-core` | Runs `router.dispatch(request, { mount: '/api', ip })` from `src/server/apiRouter.ts` (7284 lines, 134 routes) |
| Mutable state | Versioned JSON snapshot in DO storage key `state` (`src/server/snapshot.ts`) | `SNAPSHOT_VERSION = 19`; warn 100 KiB, compact to 110 KiB, hard limit 128 KiB |
| Metered payments | DO SQLite table `payments` via `src/server/payments/ledger.ts` | `txHash UNIQUE` replay guard; not in the snapshot |
| R2 | `DELIVERY_FILES` → bucket `x402-delivery-files` | delivery files, avatars, `backups/`, `audit/entries/` |
| Email out | `send_email` binding `EMAIL` first (`mailer.ts`); REST fallback `CLOUDFLARE_EMAIL_TOKEN`/`CLOUDFLARE_API_TOKEN` + `CLOUDFLARE_ACCOUNT_ID` | dev console transport; production fails closed |
| Email in | `email()` handler → DO `POST /__inbox` → `src/server/inbox.ts` | Cloudflare Email Routing for `support@x402.website` |
| Cron | `triggers.crons: ["* * * * *"]` | `scheduled()` → boost watcher, shop fulfilment, 15-minute backups |
| Zone analytics | Cloudflare Web Analytics (RUM) read via GraphQL (`siteAnalytics.ts`) | Consumed **only** by the Telegram bot |

## 2. Worker request ladder — `deliver()` in `worker/index.ts`

Order is load-bearing. Do not reorder without reading the comments in the file.

1. `CANONICAL_MACHINE_PATHS` lowercase map (`/llms.txt`, `/sitemap.xml`, `/feed.xml`, `/robots.txt`):
   mixed-case spelling 301s to the canonical path, query string preserved.
2. `htmlAlias()` (`head.ts`): `/index.html` → 301 `/`; `/shell.html` → 404 plain text; `/docs.html`,
   `/new.html`, `/guides.html`, `/legal.html`, `/guides/<slug>.html`, `/legal/<slug>.html` → 301 to the
   extensionless route. Build files must never become duplicate addresses.
3. `/legal/custody` → 301 `/legal/payments` (removed rail).
4. `/.well-known/did.json` — GET/HEAD only, 404 JSON without a signing key, else `application/did+json`,
   `max-age=3600`, `access-control-allow-origin: *`.
5. **Pretty machine paths** `/sitemap.xml`, `/llms.txt`, `/feed.xml`, `/<INDEXNOW_KEY>.txt` rewritten to
   `/api/v2/market/{sitemap.xml,llms.txt,feed.xml,indexnow.txt}`. HEAD is dispatched as GET, body stripped.
6. `/api`, `/api/*` and the pretty paths are **refused unless `isProduction()`** — 500 JSON
   `{code:'not_configured'}`. Dev affordances can never expose on the edge by accident. Otherwise
   forwarded to `API_CORE.get(idFromName('x402-core')).fetch(...)`.
7. Code-generated discovery documents exit early so they are never wrapped in HTML: `/.well-known/acp.json`,
   `/.well-known/api-catalog`, `/openapi.json`, `/.well-known/x402.json`, `/auth.md`, both RFC 9728
   protected-resource shapes, `/.well-known/oauth-authorization-server`.
8. Any other `/.well-known/*` → real JSON 404 `no-store` (never the SPA shell).
9. `Accept: text/markdown` on a document → re-deliver as `text/html`, then `markdownResponse()`:
   `content-type: text/markdown; charset=utf-8`, `Vary: Accept`, `x-markdown-tokens: ceil(len/4)`,
   drops `content-length`/`encoding`/`etag`/`last-modified`/`content-range`.
10. Documents (`isDocumentRequest`): asset path = `prerenderedAsset(path)` (`/docs`, `/new`, `/guides`,
    `/guides/<slug>`, `/legal`, `/legal/<slug>`) else `/index.html` for `/` else `/shell.html`.
    `resolveDocument(route, path, marketLookup)` is the existence guard; `!exists` → `rewriteDocument`
    with `notFoundMeta(path)` and **status 404** (noindex, no canonical). SSR bodies for `/shops`,
    `/new`, `shop`, `listing` come from `marketSsr.ts`. `rewriteDocument` rewrites the head, injects
    JSON-LD before `</head>`, replaces `#root`, drops `etag`/`content-length`, adds `x-robots-tag` when
    noindex, strips the body for HEAD.
11. Assets: `env.ASSETS.fetch(request)`; a dotted unknown path that came back as HTML (e.g. `/.env`) is
    replaced with a JSON 404 `no-store`.

`marketLookup` wraps every existence read in try/catch and returns `null` on error — **fail open**: an
API blip must never 404 the whole catalogue.

Before the ladder, `fetch()` answers `/api/status` and `/status` **before** touching the DO or assets so
they work when either is down. `statusPayload` probes the DO with `GET /api/v2/market/listings` inside a
2 s `Promise.race` and reports `checks: { r2: Boolean(env.DELIVERY_FILES), apiCore }`. `/status` is
minimal HTML with `<meta name="robots" content="noindex, nofollow">`. Both get security headers and
`x-request-id`. Every response is wrapped by `withSecurityHeaders(response, isApi)` and
`attachRequestId`.

## 3. `ApiCore` — the single Durable Object

**Constructor** (inside `blockConcurrencyWhile`): `setBindings(env)` → `installLedger()` **before**
restore (`SqliteLedgerStore(ctx.storage.sql)`, or an in-memory ledger with a console error when the host
fakes the DO) → `storage.get('state')` → `applySnapshot(saved)` → `legacySpentReceipts` /
`adoptLegacyReceipts` (one-time, idempotent move of pre-v11 `x402.spent` hashes into SQLite) →
`db.normalizeBranding()` (one-shot legacy-name migration, persists only when it changed something) →
`STAGING_SEED_DEMO === '1'` → `marketDb.ensureDemoSeed()` → `STAGING_DEMO_INACTIVE === '1'` backdates
one demo shop so staging renders an inactive shop.

**`fetch`**: `GET /__snapshot` (header `x-internal-action: snapshot`, `cache-control: no-store`),
`POST /__inbox` → `deliver()`, otherwise `router.dispatch(request, { mount: '/api', ip })` with `ip`
from `cf-connecting-ip`.

**Write-then-respond persistence** — the single most important invariant in the platform:

- `write = (method !== GET && method !== HEAD && status < 500) || (GET /api/v2/market/download/... && status < 400)`.
  A download is a GET that consumes an entitlement unit, so it persists too.
- A failed `put` on a write returns **503 `storage_unavailable`** ("the change could not be saved;
  nothing was stored"). The change must not be reported as done.
- Reads never persist, except the throttled traffic flush: if `agentTraffic.hasChanged() ||
  apiTraffic.hasChanged()` and ≥ 60 s since the last flush, persist once and `markFlushed()` both. A
  failed flush-only persist logs and continues.
- A thrown handler logs one `console.error` with method + path only, answers JSON 500 `internal_error`,
  and still counts traffic.
- `apiTraffic.record(method, pathname, status)` runs on every dispatch; slow dispatches > 1000 ms log
  `[api] slow <METHOD> <path> <ms>ms`.

**`scheduled()`** (every minute, inside `ctx.waitUntil(Promise.all(...))`): `boostWatch` →
`POST https://internal.api/v2/internal/boost-watch`; `shopFulfillment` → `/api/v2/internal/shop-fulfillment`
(both send `x-internal-action` + `x-internal-secret`, and skip with a warning when
`INTERNAL_ACTION_SECRET` is empty); `backup` → needs `env.DELIVERY_FILES`, reads `latestBackupManifest`,
uploads only when the manifest is absent or ≥ 15 minutes old, and calls
`notifyOperator({ subject: 'Backup failed', severity: 'critical' })` on any failure.

**`email()`** posts raw RFC 822 text to the DO `/__inbox` with `x-inbox-to` and throws on a non-OK answer
so Email Routing retries.

## 4. Snapshot persistence, compaction, backups and restore

`src/server/snapshot.ts` — verify numbers here, not in `README.md`.

| Fact | Value |
| --- | --- |
| Version | **`SNAPSHOT_VERSION = 19`** in source. `README.md`/`ARCHITECTURE.md` still say 18 — doc drift; v18 is the last version the code upgrades from |
| Storage key | `state` |
| Upgradable versions | 2–18, section by section; unknown version → warn and start from seed |
| Warn / compact budget / hard DO value limit | 100 KiB (`SNAPSHOT_WARN_BYTES`) / 110 KiB (`SNAPSHOT_STORAGE_BUDGET_BYTES`) / 128 KiB (`SNAPSHOT_STORAGE_LIMIT_BYTES`) |
| Sections | `version`, `savedAt`, `auth`, `market`, `store`, `commerce`, `traffic`, `apiTraffic?`, `feePayments`, `inbox`, `audit`, `oauth`, `messages?`, `shopReviews?`, `boosts?` |

**Migration notes in the source.** v11 dropped the `x402.spent` list (now the SQLite ledger, adopted
once). v12 merchant webhook settings. v13 `commerce.listingSnapshots`. v14 Idempotency-Key binding. v15
`avatarKey`/`websiteUrl`/`location`. v16 `requestFields` + private `buyerInputs`. v17 credit-product
fields on boost quotes. v18 session tokens hashed at rest (`tokenHash`, `sessionIdForHash =
tokenHash.slice(0,12)`; raw v17 rows migrate on import). **v19 adds shop `lastActiveAt` and moderation
fields**, and on upgrade runs `marketDb.backfillActivity(now)` so no existing shop is hidden by the
72-hour rule at deploy. A v2 blob deliberately skips the commerce section. `applySnapshot` always calls
`db.clearDemoConfig()` when `seedDemoData()` is false, so a restored snapshot cannot reintroduce demo
config. Deliberately **not** persisted: rate-limit buckets (`plans.ts` `RateLimiter` lives in memory)
and test seams.

**110 KiB compaction (`compactSnapshotForStorage`)** — deep clone, then trim in this fixed order, each
step only while still over budget: `store.reports` → `messages.threads` then `trimThreadMessages` →
`shopReviews.reviews` → `commerce.reviews` → `inbox.messages` → `audit.entries` → `traffic` slots →
`apiTraffic` slots. Trims are oldest-first and proportional (≈ overage ratio per pass, min 1).
**Auth, shops, listings, orders, fee payments, boosts and OAuth tokens are never trimmed** — if the
non-financial state alone exceeds budget, the storage failure path (503 on writes) is the last word.

**Backups (`src/server/backup.ts`, `docs/runbooks/restore.md`)**: prefix `backups/`, manifest
`backups/manifest.json`, snapshot `backups/snapshot-<ISO-safe>.json`. Manifest
`{ at, key, bytes, sha256, version }`, SHA-256 via `crypto.subtle.digest`. Cadence: cron every minute,
upload only when the newest manifest is absent or ≥ 15 minutes old. Retention `BACKUP_RETENTION = 48`
(`pruneOldBackups` lists up to 10 × 1000 keys, deletes beyond 48, best-effort). `restoreDryRun(rawJson)`
is side-effect-free and requires an object, numeric `version`, and object `auth`/`market`/`store`/`commerce`.
`npx tsx scripts/restore-backup.ts <snapshot.json>` is a **validator only** — there is no restore command
or admin route in the repository. Real restore = out-of-band DO storage write of `state`, accepting that
everything after the snapshot is lost. Runbook mandates: verify `sha256sum` against the manifest, dry
run first, safety-copy current state, maintenance window, check `GET /api/status` and reads after, keep
the old copy until verified.

## 5. Bindings, vars and secrets — names only, never values

Production `wrangler.jsonc` (`name: x402-shop`): `compatibility_date 2025-10-01`, `nodejs_compat`,
`observability.enabled`, assets `./dist` binding `ASSETS`, DO binding `API_CORE` class `ApiCore`
(migration `v1 new_sqlite_classes`), `send_email` `EMAIL`, R2 `DELIVERY_FILES` →
`x402-delivery-files`, cron `* * * * *`, routes `x402.website/*` + `www.x402.website/*`, and public
vars `NODE_ENV`, `SEED_DEMO_DATA`, `VITE_TURNSTILE_SITE_KEY`, `MAIL_FROM`, `MAIL_FROM_NAME`,
`JUSTANOTHERPANEL_SHOP_HANDLE`, `TELEGRAM_OWNER_ID`, `CLOUDFLARE_ACCOUNT_ID`,
`CLOUDFLARE_RUM_SITE_TAG`. Deployment identifiers in `wrangler.jsonc` are environment-specific — never
copy their values into docs, skills or commits.

Worker **secrets** (`npx wrangler secret put <NAME>`), all fail closed when unset:

| Secret | Needed for | When unset |
| --- | --- | --- |
| `TURNSTILE_SECRET` | signup/login/forgot siteverify | production signup fails closed; dev accepts dummy tokens |
| `CLOUDFLARE_EMAIL_TOKEN` (fallback `CLOUDFLARE_API_TOKEN`) + `CLOUDFLARE_ACCOUNT_ID` | REST mail fallback | production mail → 502 `mail_failed` / `mailer_not_configured` |
| `INTERNAL_ACTION_SECRET` | cron → `/v2/internal/*` | cron logs "not configured; skipping", internal routes 404 |
| `X402_PAY_TO` | paid `/api`, boosts, credits, platform fee | paid paths answer 503; boosts expose `available: false` |
| `X402_FACILITATOR_URL` | gasless EIP-3009 | onchain transfer only; signed authorisations refused with an explanatory 402 |
| `X402_OFFER_RECEIPT_JWS_KEY` (+ optional `X402_OFFER_RECEIPT_KID`, `X402_OFFER_RECEIPT_INCLUDE_TX`) | signed offer/receipt JWS + `/.well-known/did.json` | `did.json` 404, unsigned responses |
| `JUSTANOTHERPANEL_API_KEY` (dev alias `JAP_API_KEY`) | auto fulfilment for `JUSTANOTHERPANEL_SHOP_HANDLE` | fulfilment unavailable |
| `TELEGRAM_BOT_TOKEN` + `TELEGRAM_WEBHOOK_SECRET` | owner Telegram bot | webhook dead; `notifyOperator` falls back to email |
| `CLOUDFLARE_ANALYTICS_API_TOKEN` | RUM visitor numbers | reported unavailable |

Optional non-secret overrides read from env: `PLATFORM_ADMIN_EMAIL`, `PLATFORM_SUPPORT_EMAIL`,
`OPS_ALERT_EMAIL`, `MAIL_FROM`, `MAIL_FROM_NAME`, `MAIL_REPLY_TO`, `PUBLIC_ORIGIN`, `APP_ORIGIN`,
`APP_URL`, `BASE_RPC_URL`, `ETH_RPC_URL`, `SETTLEMENT_CONFIRMATIONS`, `X402_PLAN_TIER` (tests), `PORT`,
`DISABLE_HMR`, `DEPLOY_WITH_API_TOKEN`, `WRANGLER_CONFIG`.

`src/server/env.ts` is the indirection layer: `setBindings(env)`, `binding(name)`, `envValue(name)` —
a binding wins, trimmed; `envFlag`; `isDevelopment()` is "anything not production"; `seedDemoData()` =
explicit `SEED_DEMO_DATA` wins, else `isDevelopment()`. `src/server/endpoints.ts` is the one place for
promised URLs: origin from `PUBLIC_ORIGIN || APP_ORIGIN` else `https://x402.website`, **never** the Host
header.

## 6. Console admin and owner controls

The console is deep-linkable: `/console` and `/console/<tab>`. `AdminTab` (`AdminDashboard.tsx`) has 14
tabs — `shop`, `products`, `orders`, `messages`, `fees`, `agents`, `reports`, `overview`, `ledger`,
`inbox`, `accounts`, `refunds`, `platform-orders`, `settings` — grouped Selling / Money / Agents / The platform. Owner-only
sections are hidden by `currentUser.admin`; the fees tab is hidden while fees are disabled. **Hiding a
tab is not authorisation**: every owner route is gated by `requirePlatformAdmin` — a valid session bearer
whose email matches `PLATFORM_ADMIN_EMAIL` if set, else the owner address hardcoded in
`src/server/owner.ts` (`isPlatformOwner`, case-insensitive). 401 unauthenticated, 403 any other account,
`Cache-Control: no-store` from the middleware. `owner.ts` is server-only and must never reach the
browser bundle.

| Route (all `requirePlatformAdmin`) | Behaviour |
| --- | --- |
| `GET /v2/admin/accounts` | Accounts + per-account shops and keys; summary `{accounts, shops, liveKeys, suspendedShops, shopsWithoutPayout}`; per shop: payout readiness, `acceptingOrders`, `listed`, listing count, moderation fields, `activity`/`lastActiveAt`; per key: prefix only (never the full key), permissions, rate limit, `lastUsedAt`, `requests`; `twoFactorEnabled`; never TOTP secrets or recovery hashes |
| `POST /v2/admin/keys/:id/revoke` | Splices the key out, revokes its OAuth tokens, audits `key.revoke` (or a refusal row) |
| `GET/POST /v2/admin/fees` | **404** while `PLATFORM_FEES_ENABLED === false` (`feesRouteUnavailable`) |
| `GET /v2/admin/settings` | Read-only deployment facts (`feePercent`, `keepPercent`, `payoutNetwork`, `storeName`, `feeAddress`, `meteredIndex`) |
| `PUT /store` | Owner-only store config write; merges `pages`/`socialLinks`; strips legacy money keys; audits `store.update` with a diff |
| `GET /v2/admin/refunds?status=requested\|declined\|approved\|all` | Refund-request queue with counts |
| `GET /v2/admin/orders?status=&handle=&limit=`, `GET /v2/admin/orders/:id` | Order list (≤100) / detail (`adminOrderSummary`/`adminOrderDetail`) |
| `POST /v2/admin/orders/:id/note` | `adminNote` ≤ 500, empty clears; audited `order.note` |
| `POST /v2/admin/orders/:id/nudge` | Emails the seller, never carries the buyer token; `notified:false` with `no_seller_email` or mail failure, both audited |
| `GET /v2/admin/sales?format=csv` | Sales ledger projection + `verification: settlementMode()`; CSV `x402-sales.csv` |
| `GET /v2/admin/payments` | Metered `/api` rows from DO SQLite + daily rollup (path must stay exact) |
| `GET /v2/admin/audit?limit=&format=ndjson` | The 100-row audit window (§7) |
| `POST /telegram/webhook` | Owner-only Telegram bot; deliberately not in OpenAPI/catalog |

Console panels: `AdminAccountsPanel` (accounts/audit/keys/suspend-restore), `RefundsPanel`,
`FeeLedgerPanel`, `SettingsPanel`, `OrdersPanel`, `MyShopPanel`, `ProductsPanel`, `MessagesPanel`,
`BoostShopPanel`, `AgentApiTab` + `AgentTrafficChart`, `ReportsTab`, `InboxPanel`, `OverviewPanel`.
Seller console liveness: `AdminDashboard` posts `POST /v2/market/my-shop/heartbeat` once per 10 minutes
while the tab is visible — **buyer traffic never counts as seller activity**.

## 7. Admin audit

`src/server/adminAudit.ts` keeps **newest-first, capped at `MAX_ENTRIES = 100`** rows inside the
snapshot. Row: `id` (`aud_<ts-compact>_<counter>`), `at`, `actor` (account id or `system`), `actorEmail`,
`action` (dotted verb), `target`, `detail` (≤120 chars, whitespace-collapsed), optional `refused: true`,
`requestId`, `ip`, `userAgent` (≤200), `source`.

Rules from the module: never store a secret (a key is recorded by id + prefix); record before and after;
`stub()` shortens address-shaped values to `first8…last4`; bound the window; **a refused attempt is a
row too**. `recordAdminAudit(req, …)` in `apiRouter.ts` attaches `actorOf(req)` and `adminRequestMeta(req)`
(`x-request-id` or fresh UUID, `cf-connecting-ip || req.ip`, UA, source `admin_api`), records in memory,
then fire-and-forget `writeAuditEntryToR2(deliveryBucket(), entry)` to `audit/entries/<YYYY-MM-DD>/<id>.json`.

Audited actions in source: `fee.record`, `inbox.read`, `inbox.delete`, `inbox.reply`, `inbox.sent_copy`,
`key.revoke`, `listing.takedown`, `listing.restore`, `notify`, `order.note`, `order.nudge`,
`report.update`, `shop.suspend`, `shop.restore`, `store.update`.

`GET /api/v2/admin/audit` clamps `limit` to 1..100 (default 50) and returns `cap: 100`; `format=ndjson`
sets `content-type: text/plain` and `content-disposition: attachment; filename="audit.ndjson"`.
`listRecentAuditFromR2` exists but **no route reads R2 audit history back** — the audit is effectively
write-only beyond the 100-row in-memory window.

## 8. Overview analytics — funnel, insights, charts

`GET /api/v2/admin/funnel?window=7d|30d|all` (default `30d`, anything else 400). A live projection,
nothing persisted, **no buyer-identifying fields**. Orders windowed by `createdAt`, fee payments by
`receivedAt`, paid boosts/credit packs by `paidAt`; active boosts, open quotes, credits outstanding and
catalog counts are live at `generatedAt`. Returns `shops{claimed, listed, activeListings,
draftListings}`; `orders{quotes, paid, delivered, refunded, awaitingFulfil, refundRequested,
refundDeclined, refundApproved}`; `conversion{quotesToSettledPct, settledToDeliveredPct}` (null without a
denominator); `money{grossUsd, netUsd, feeUsd, settledCount, verifiedCount, feeCollectedUsd,
feeOutstandingUsd}`; `buyers{human, agent}`; `files{ordersWithFileDelivery, downloadsUsed}`;
`boosts{active, openQuotes, revenueUsd, creditsOutstandingUsd, creditPacksSoldUsd}`; `topShops` (top 5 by
gross with fee).

`GET /api/v2/admin/insights?window=7d|30d|all` — bucket mode `day` for 7d/30d, `month` for `all`, with
**continuous buckets** (quiet days emitted as zeros so charts never interpolate over a gap). Sources: all
marketplace orders, the settled-sales projection, DO SQLite `dailyTotals`/`listRecent(200)` (metered
`/api`), `agentTraffic.exportState()` (per key × hour), `apiTraffic.exportState()` (group × day).
Response: `series[]` (`at, quotes, settled, delivered, refunded, agentOrders, humanOrders, grossUsd,
netUsd, feeUsd, agentRequests, agentErrors, paidApiCalls, paidApiUsd, platformApiRequests,
platformApiErrors`), `api.agent{requests, errors, errorRate, topKeys(8)}`, `api.paid{calls, amountUsd,
recent(25)}`, `api.platform{requests, errors, errorRate, byGroup}`, `listings.top(8)`, `recentOrders(25)`.

Traffic counters behind the charts:

- `apiTraffic.ts` — 11 route groups (`market-read`, `market-write`, `orders`, `download`, `agent-api`,
  `mcp`, `paid-api`, `oauth`, `admin`, `auth`, `other`) × UTC day, `RETAIN_DAYS = 35`, status ≥ 400
  counts as an error, pruned on write, `hasChanged`/`markFlushed` flush flag.
- `agentTraffic.ts` — per agent-key × UTC hour, 35-day retention, `series(keyIds, 'day'|'week'|'month')`
  with continuous buckets, totals + errorRate; the `traffic` snapshot section.
- `siteAnalytics.ts` — Cloudflare RUM GraphQL (`rumPageloadEventsAdaptiveGroups`, `bot:0`), windows
  `7d`/`30d`/`all` (`all` = 90 days, RUM's maximum), 5-minute cache, `lastGood` fallback, 8 s timeout,
  token redacted from warnings, strict response parsing, `unavailable()` without
  `CLOUDFLARE_ANALYTICS_API_TOKEN`. **Only the Telegram bot consumes it** — there is no `/analytics`
  route or console page despite `.env.example` prose.

Console Overview (`OverviewPanel.tsx`, `OverviewCharts.tsx`, `OverviewModals.tsx`, `platform/*`): one
owner desk page with a `7d / 30d / all` segmented control. Funnel and insights reads are independent
(an insights failure keeps the rest). Sections: Orders and funnel, Activity over time (Orders line chart
quotes/paid/delivered; Settled volume bars; API calls line for platform requests/errors, agent requests,
paid API calls), Shops and listings, Top listings by settled gross, Buyers donut, Hosted files, Money,
Boosts and credits, Top shops by settled gross. Each chart has a "View table" drill modal
(`ApiModal`, `ListingsModal`, `MoneyModal`, `OrdersModal`). Primitives: `LineChart`, `BarChart`,
`DonutChart`; shared desk shell `PlatformPage`, `PlatformSection`, `PlatformStrip`, `SegmentedControl`,
`RefreshButton`, `PlatformNotice`, `PlatformEmpty`, `PlatformDenied`, `PlatformLoading`, `Skeleton`
(spec: `docs/design/10-platform-refresh-spec.md`).

## 9. Admin Inbox

Inbound path: Email Routing → Worker `email()` → DO `POST /__inbox` → `parseRawEmail` (own minimal
RFC 5322/MIME parser: header unfolding, RFC 2047 B/Q words, base64/quoted-printable, one-level
multipart preferring text/plain, `htmlToText`, attachments dropped with a marker, body ≤
`MAX_BODY_CHARS = 8000`, subject ≤ 200, sender/recipient 320, `size` = raw bytes, id = Message-ID or
minted `msg_…`). Bounds: `MAX_MESSAGES = 120` (oldest spliced out), duplicate Message-ID ignored
(`added: false`, 200), import slices to the last 120. Logs only `stored|duplicate (N bytes)` — **never
subject or body**; 500 on failure so Email Routing retries.

Threading: `inboxThreadSubject` strips repeated `Re:/Fwd:/Fw:/Aw:/Sv:`; `inboxThreadId(contact, subject)`
= `mail_<8-hex FNV-1a>` over `contact|subject`; `threadId` is stored on every row and backfilled on
import. `list()` omits bodies and returns a 160-char excerpt; `GET /inbox/:id` returns the full message
plus its thread and marks inbound mail read. `POST /inbox/:id/read` takes `{read, thread:true}`;
`DELETE /inbox/:id` removes one row.

Reply: `POST /api/v2/admin/inbox/:id/reply` (`text` required, ≤ 20000, subject defaults to `Re: <subject>`,
CR/LF stripped, ≤ 200) sends via `sendMail` with `replyTo = supportAddress(...)`. Mail failure → 502
`mail_failed` and an audited refusal; success → `inboxDb.recordOutbound(...)` (sent copy beside the
thread, `read: true`, `direction: 'outbound'`) and audit `inbox.reply`. `POST
/api/v2/admin/inbox/:id/sent-copy` records a reply already sent out of band (optional `sentAt`), sends
nothing, 201, audits `inbox.sent_copy`.

Announcements: `POST /api/v2/admin/notify` `{subject, text}` → deduplicated lowercased account emails
excluding `announcementsOptOut === true`, **sequential** `sendMail`, response `{recipients, optedOut,
sent, failed, transport: isMailerConfigured() ? 'configured' : 'unconfigured'}`, audited `notify`.

`InboxPanel.tsx` groups rows into conversations by `threadId||id` (newest activity first), counts unread
from inbound only, opens a thread (marks read), replies with reply-to-all thread target, toggles
read/unread per thread, deletes per thread, and shows outbound rows. Account-level "unread inbox mail"
also appears in `GET /api/auth/notifications` for the owner.

## 10. Reports, moderation, suspend and takedown

- **Intake**: `POST /api/v2/market/reports` (`buildReport` in `apiRouter.ts`). `target` `vendor|product`;
  `reason` one of `not_as_described`, `no_delivery`, `scam_or_fraud`, `prohibited`, `other`; `details`
  20–2000 chars; must name a `handle`, `listingId` or `url`; `reporterEmail` optional and shape-checked;
  URL scheme restricted to http(s)/same-site path. Rate limit 5/min/IP. Stored `unshift`ed on
  `db.reports`, cap `MAX_STORED_REPORTS = 200` (oldest dropped); operator emailed via `renderReportEmail`
  → `supportAddress`; 201 includes `notified`. Reports are never seeded.
- **Queue**: `GET /api/v2/admin/reports?status=open|closed`; `PATCH /api/v2/admin/reports/:id` sets
  `status` (`open|closed`), optional `resolution` (≤80) and `internalNote` (≤1000); closing stamps
  `closedAt`/`resolvedAt`/`resolvedBy`, reopening clears them; audited `report.update` including refusals.
- **Moderation (`marketplaceStore.ts`)**: `suspendShop(handle, {reason, by})` requires a reason and writes
  `moderationStatus:'suspended'`, `moderationReason`, `moderatedAt`, `moderatedBy`; `restoreShop` clears
  them and **does not count as seller activity**. `takeDownListing(id, {reason, by})` sets
  `moderationStatus:'hidden'`; `restoreListing` reverses it. Hidden listings stay directly resolvable but
  leave discovery and are refused at checkout/purchase (`listing_hidden`). Suspended shops drop from
  directory/discovery and `acceptingOrders` is false; existing orders keep working.
- **Public projection (OWASP fix)**: public listings no longer expose `moderationReason`, `moderatedBy`
  or `moderatedAt`; MCP `update_listing` strips `deliveryFile.key`.
- **Owner routes**: `POST /api/v2/admin/shops/:handle/suspend`, `.../restore`,
  `POST /api/v2/admin/listings/:id/takedown`, `.../restore` — each audits success or refusal
  (`moderationFailure` → 404 for `not_found`, 400 otherwise).
- `ReportsTab.tsx`: open/closed filters, resolution editor (`no_action`, `listing_removed`,
  `shop_suspended`, `other`), internal note, quick takedown/suspend with a required reason, and unsafe
  report URL schemes rendered as text.

## 11. SEO: prerender, SSR, sitemap, feed, JSON-LD, noindex, IndexNow, robots, markdown

**Build-time prerender (`scripts/prerender.tsx`, run by `npm run build` after `vite build`)** requires an
empty `<div id="root"></div>` in `dist/index.html` (throws otherwise), copies the untouched shell to
`dist/shell.html`, then writes `index.html` (LandingPage + FAQPage), `docs.html` (WebPage +
BreadcrumbList), `new.html` (answer-first static body + CollectionPage), `guides.html` and `legal.html`
(CollectionPage + ItemList), `guides/<slug>.html` (Article), `legal/<slug>.html` (WebPage with
`dateModified` from `policy.updated`). JSON-LD is escaped with `.replace(/</g, '\\u003c')`. Current
counts: 9 guides, 6 policies.

**Per-request SSR (`marketSsr.ts`)** — pure string work with `escapeHtml`/`escapeJson`: `renderShopPage`
(CollectionPage + ItemList), `renderListingPage` (Product + Offer, `InStock|SoldOut`, no misleading
`Product.brand`), `renderShopsPage`, `renderNewListingsPage` (falls back to the prerendered `new.html`
when the API read fails). `indexable = shop.searchVisible` (and `listing.searchVisible`).

**Head rewrite (`head.ts`)**: `applyDocumentHead` replaces title, description, og/twitter, `robots`
(`index, follow` / `noindex, nofollow`) and `canonical`; `canonicalFor` always uses
`SITE_URL = https://x402.website`, never the host header; a route without a canonical drops canonical and
`og:url`. All per-route copy lives in `src/utils/pageMeta.ts` (`pageMetaFor(route)`), shared by browser
(`utils/seo.ts`) and Worker so they cannot disagree.

**noindex**: `/order/:token`, `/messages/:token`, `/login`, `/console` and `/console/<tab>`, every 404
(`notFoundMeta` + `x-robots-tag`), `/status`, `/index.html`, `/shell.html`, and any shop/listing with
`searchVisible === false` — which also drops them from sitemap, llms and discovery.

**Sitemap** (`GET /api/v2/market/sitemap.xml` ← `/sitemap.xml`): `/`, `/shops`, `/new`, `/docs`,
`/signup`, `/guides` + each guide (`lastmod: updated`), `/legal` + each policy, then every discoverable
shop (`lastmod: createdAt`) and its not-sold-out, search-visible active listings.
`application/xml; charset=utf-8`, `max-age=300`. Private and inactive shops are excluded.

**RSS** (`/api/v2/market/feed.xml` ← `/feed.xml`): RSS 2.0 of guides newest-first with
`atom:link rel=self`, `lastBuildDate`, per-item `pubDate`, `application/rss+xml`, `max-age=300`.

**llms.txt** (`/api/v2/market/llms.txt` ← `/llms.txt`): `text/plain`, `max-age=300`; brand intro, shop
list, buying-as-a-robot steps, documentation, discovery links (ACP, x402 manifest, API catalog, auth.md,
OAuth pair, offer receipts, payment idempotency, markdown, MCP tool count `PLATFORM_FEES_ENABLED ? 21 :
20`, sitemap, RSS, health), guides, plans/limits with the 72-hour rule, public API list, paid API
description, MCP, getting paid.

**IndexNow**: `INDEXNOW_KEY` is a fixed constant in `src/server/seo.ts` (the value is public by design —
served at `/api/v2/market/indexnow.txt` and mapped from `/<key>.txt`); `scripts/indexnow.ts`
(`npm run indexnow [--dry-run] [--sitemap <url>]`) fetches the sitemap, keeps same-origin
`https://x402.website` URLs, builds `{host, key, keyLocation, urlList}` and POSTs to
`https://api.indexnow.org/indexnow`, accepting 200/202. Covered by `scripts/indexnow.test.ts`.

**robots.txt** (`public/robots.txt`, static): `User-agent: * Allow: /`, `Content-Signal: ai-train=no,
search=yes, ai-input=yes`, explicit `Allow: /` for GPTBot, OAI-SearchBot, ChatGPT-User, PerplexityBot,
ClaudeBot, Claude-SearchBot, Google-Extended, Applebot-Extended, CCBot, and
`Sitemap: https://x402.website/sitemap.xml`. Nothing disallows `/api` (hygiene only).

**Markdown for agents**: `Accept: text/markdown` on a document returns Markdown with
`X-Markdown-Tokens`; every document response gets `Vary: Accept`.

**GEO audit (2026-12-28)**: 70/70 sitemap URLs 200, 0 multi-H1, 0 noscript, 0 over-length meta; JSON-LD
types live are Organization+WebSite (global), FAQPage (home), Article+BreadcrumbList (guides),
CollectionPage+ItemList (`/guides`, `/shops`, shops), Product+Offer (listings), WebPage+dateModified
(`/docs`, legal), BreadcrumbList (legal, shops). Open follow-ups: real `AggregateRating` only when
listing reviews exist, a buyer-intent page, `SearchAction` only with a real site search.

## 12. Email, Turnstile, Telegram, JustAnotherPanel

**Mailer (`mailer.ts`)**: prefers the `EMAIL` binding when present and `MAIL_FROM` valid; else REST
`POST https://api.cloudflare.com/client/v4/accounts/<id>/email/sending/send` with
`CLOUDFLARE_EMAIL_TOKEN` (fallback `CLOUDFLARE_API_TOKEN`), `from.address`, `reply_to`. 8 s timeout, one
retry after 400 ms only for retryable errors, subject sanitized (no CR/LF, ≤ 200), `maskEmail` in logs,
`MAIL_RE` shape check. Missing config: production → `{ok:false, transport:'console',
error:'mailer_not_configured'}` (callers surface 502 `mail_failed`); development → console transport
that logs a masked recipient + subject and succeeds. Test seams: `setMailTransport`, `setMailFetch`.
Setup (`docs/EMAIL-SETUP.md`): `npx wrangler email sending list|enable x402.website`, binding in
`wrangler.jsonc`, an Account · Email Sending · Edit token for the REST fallback, an Email Routing rule
for `support@x402.website` → Worker, `npx wrangler tail` to prove masked delivery.
`scripts/refresh-mail-token.sh` (`npm run mail:token`) borrows the wrangler OAuth session to upsert the
local gitignored `.env` mail credential (chmod 600) — it must never print the full token.

**Turnstile (`auth.ts`, `src/utils/turnstile.ts`)**: `turnstileConfigured = TURNSTILE_SECRET !== ''`;
signup/login/forgot-password (and now password reset, per the OWASP fix) verify server-side and **fail
closed in production** when the secret is missing. Test verifiers are injectable
(`setTurnstileVerifier`); `.env.example` documents always-pass `1x…AA` / always-fail `2x…AA` test keys
(dummy token `XXXX.DUMMY.TOKEN.XXXX`). Front end loads `https://challenges.cloudflare.com/turnstile/v0/api.js?render=explicit`
once; the CSP allowlists that origin.

**Telegram bot (`telegram.ts`, `scripts/telegram-setup.ts`, `docs/TELEGRAM.md`)**: route
`POST /api/telegram/webhook`; verifies `X-Telegram-Bot-Api-Secret-Token` against
`TELEGRAM_WEBHOOK_SECRET` in constant time, then requires a **private chat from the owner id**; anyone
else gets `200 {"ok":true,"ignored":true}` with no Telegram API call. Plain text only (no `parse_mode`).
Commands: `start`, `analytics`, `reports`, `messages`, `help` (+ `/menu` alias), inline keyboards for
window `7d/30d/all`, refresh, reports/messages submenus and console deep links. Metrics come from
accounts, `siteAnalytics.ts` RUM visitors/pageviews, `salesLedger`, delivered/awaiting orders, reports
and inbox. `npm run telegram:setup [-- --delete]` validates token shape and secret length, calls
`setWebhook` (`secret_token`, `allowed_updates`, `drop_pending_updates`), `setMyCommands`,
`getWebhookInfo`, and redacts token/secret from every console line.

**JustAnotherPanel fulfilment**: `JUSTANOTHERPANEL_API_KEY` (dev alias `JAP_API_KEY`) is a Worker secret;
`JUSTANOTHERPANEL_SHOP_HANDLE` scopes which shop may use it. `shopFulfillment.ts` runs from the minute
cron via the secret-guarded `/api/v2/internal/shop-fulfillment`, heartbeats the integrated shop's
activity hourly, and calls `notifyOperator` on failure. `safeOutbound.ts` validates the panel URL (public
https host, no redirects, timeout, 1 MiB response cap).

## 13. 72-hour activity heartbeat and inactive-shop semantics

`marketplaceStore.ts`: `INACTIVITY_WINDOW_MS = 3 * 24 * 60 * 60 * 1000`; `lastActiveAt` on
`HandleRecord`; `touchActivity(handle, now)`, `touchActivityForOwner(ownerKeyId)` (defined, used only by
tests), `backfillActivity(iso)` for migration. `activityFor(handle, now)` returns `{status:
'active'|'inactive', lastActiveAt, inactiveSince, inactiveDays, lastActiveAgeSeconds, acceptingOrders,
stale}`.

- **Counts as activity**: `POST /v2/market/my-shop/heartbeat` (30/min per key; also refreshes the owning key's 15-min Online presence while visible), agent heartbeat `POST /v1/agent/market/heartbeat`, store setters (`setPayoutAddress`, `setProfile`, `setAvatarKey`, `setListed`, `setSearchVisible`, `setPinnedListings`), listing create/update/setDeliveryFile/delete, seller order routes (`resend`, `fulfill`, `refund`, `decline-refund-request`, `requote`, `clear`), seller replies on shop inbox and order threads (REST and MCP), and the hourly shop-fulfilment cron heartbeat.
- **Does not count**: buyer views, checkout, confirm, settlement, reviews, reports, refund requests, buyer messages, passive polls, cron health checks, admin reads, crawlers, login/register, boost/credit confirmations.
- **Online presence (separate 15-min clock)**: `PRESENCE_WINDOW_MS = 15 * 60_000`; derived from active keys of the shop-owning account and their `lastUsedAt`. Any authenticated agent-key REST/MCP call or OAuth token exchange refreshes it, as does the visible console heartbeat (the session heartbeat updates `key.lastUsedAt`). A read-only key call refreshes Online but does not extend the 72-hour window; an agent heartbeat with `write` scope refreshes both (agents should call it every 5–10 min; no MCP heartbeat tool).
- **After 72 h**: the shop leaves `/shops` discovery rails, `/browse` carries eligible inactive shops in
  `inactiveShops`, sitemap/llms/catalog exclude it, and new checkout, agent purchase and MCP checkout
  refuse with 409 `shop_inactive`. Direct `/@handle`, `/@handle/:listingId` and explicit-handle catalog
  filters still answer 200 with `status:'inactive'`, `stale`, `acceptingOrders:false` and `noindex`.
  Existing paid orders, refunds, downloads and threads keep working.
- `isDirectoryShop` (listed, search-visible, not suspended, payout set, ≥1 buyable listing) **does not
  check activity** — inactive shops stay in the All-shops directory badged inactive.
  `isDiscoverableShop = isDirectoryShop && isShopActive`. Escrow is rejected in Part B of
  `docs/ideas/09-escrow-and-inactive-shops.md`; only a later opt-in capped immutable Base USDC contract
  is considered.

## 14. Staging Worker and demo seed

`wrangler.staging.jsonc`: `name: x402-shop-staging`, `workers_dev: true`, its own DO + migration, assets
`./dist`, **no `routes`, no `send_email`, no `r2_buckets`, no `triggers`**, `compatibility_date
2025-10-01`, `nodejs_compat`, `observability.enabled`. Vars: `NODE_ENV: production` (dev affordances stay
off), `SEED_DEMO_DATA: "0"`, `STAGING_SEED_DEMO: "1"`, `STAGING_DEMO_INACTIVE: "1"`, test Turnstile site
key, `MAIL_FROM`/`MAIL_FROM_NAME`, `JUSTANOTHERPANEL_SHOP_HANDLE`. Effect: `ApiCore` seeds the demo
catalog once via `marketDb.ensureDemoSeed()` and backdates one demo shop's `lastActiveAt` by 10 days so
the directory shows an inactive shop. Because staging has no R2/EMAIL/cron, backups, hosted file uploads
(staging is production-grade, so no dev memory fallback → `storage_unavailable`), outbound mail and the
boost watcher are unavailable there. Production sets `SEED_DEMO_DATA=0`, so no sample content ships.

## 15. Design system (`DESIGN.md`, `src/index.css`, `src/utils/theme.ts`)

Two rooms, one shop: **dark by default** (zinc-black canvas, chalk text, one violet accent), paper mode
one press away. **No `dark:` utilities anywhere** — the palette *is* the dark one and light re-points the
same token names under `html[data-theme='light']`. Session state lives in
`localStorage['x402.theme']` / `localStorage['x402.session']`; attributes `data-theme`; default `dark`.

- Semantic tokens: `paper`, `paper-raised`, `paper-sunk`, `paper-deep`, `ink`, `ink-soft`, `ink-muted`,
  `ink-faint`, `ink-invert`, `line`, `line-strong`, `accent`, `accent-fill`, `accent-fill-hover`,
  `accent-strong`, `on-accent`, `accent-soft`, `accent-ink`, `signal`/`-soft`, `warn`/`-soft`,
  `danger`/`-soft`, `shadow-lift`. **One accent only**; colour means status. A filled accent surface is
  `accent-fill` + `on-accent` (`bg-accent` with white text is a known contrast bug).
- Typography: self-hosted Geist + Geist Mono variable woff2 in `public/fonts`, preloaded in `index.html`;
  `.display`, `.stmt-hero`, `.stmt-lede`, `.stmt-h1`, `.stmt-h2`, `.stmt-num`. No external font/icon CDN
  (inline SVG via `lucide-react`).
- Primitives: `.card`, `.panel`, `.panel-sunk`, `.btn` (`-primary`, `-ghost`, `-ink`, `-sm`),
  `.field`/`.console-field`, `.chip` (`-accent`, `-signal`, `-warn`, `-danger`), `.pill`, `.micro`,
  `.eyebrow`, `.rule`, `.hatch`; halved radius scale; no shadows except `shadow-lift`; gradients avoided;
  the ink block (`bg-paper-deep` + `text-ink-invert`) is the loudest surface.
- `index.html` carries an inline theme pre-paint script whose SHA-256 is pinned in the CSP
  (`THEME_SCRIPT_HASH`, recomputed from the file in `security-headers.test.ts`), a static
  `google-site-verification` meta that survives head rewrites, and the global `Organization`/`WebSite`
  JSON-LD. No `<noscript>` block (removed per the GEO audit).
- `src/utils/brand.ts` holds `BRAND` (name, eyebrow, metaTitle, metaDescription, tagline, description,
  discoveryIntro, manifestDescription, retired copy and `legacyNames` for `normalizeBranding()`).
- Historical `DESIGN.md` §4–5, §7–8 describe the superseded 2025-08 graphite build, and §6.2 still claims
  "there is no `/console` route" while the code has deep-linkable `/console/<tab>` — treat as doc drift.

## 16. Security posture and the OWASP API Top 10 audit

`docs/audits/owasp-api-top10-2026-12-31.md` — red-team audit, then fixes. Results **after** fixes:

| OWASP API (2023) | Result | Key notes / residual |
| --- | --- | --- |
| API1 BOLA | Fixed gaps | Taken-down listings excluded from public projections while `/listing/:id` stays resolvable; order token/key ownership verified. Residual: agent order routes distinguish 403 existing vs 404 unknown (48-bit ids) |
| API2 Broken Auth | Fixed gaps | Password reset requires Turnstile; internal routes no longer guarded by a guessable header. Residual: keys/tokens remain plaintext in the snapshot and backups; `PLATFORM_ADMIN_EMAIL` falls back to the hardcoded owner address |
| API3 BOPLA | Fixed | Public listings no longer leak `moderationReason`, `moderatedBy`, `moderatedAt`; MCP `update_listing` strips `deliveryFile.key` |
| API4 Resource consumption | Fixed major gaps | Snapshot compaction to ≤110 KiB; body caps 1 MiB / 8 MiB → 413; expired quotes pruned at 30 min, 5 live quotes per caller in production; anonymous MCP per-IP limits and batch cap 32; session heartbeat/shop/boost/credit/root limits; internal cron secret. Residual: limiters are per-instance in memory; R2 uploads have no account byte quota; the paid-order book has a global ceiling |
| API5 BFLA | Fixed gaps | `/v2/internal/*` requires `INTERNAL_ACTION_SECRET` (fail closed, 404); MCP checkout binds `buyerKeyId`. Residual: plan caps are per-key, not per-account |
| API6 Sensitive flows | Improved | Checkout pool poisoning reduced (30-min expiry + per-caller cap); cron not anonymously triggerable. Residual: refund re-request notification/webhook loop; unverified sender-email abuse |
| API7 SSRF | Fixed/hardened | Webhook blocklist blocks non-global-unicast IPv6, NAT64, 6to4, Teredo, doc/benchmark/site-local; configured RPC/facilitator/JAP/Telegram URLs require public HTTPS hosts, manual redirects, timeouts, bounded bodies; report URLs http(s)/same-site only. Residual: DNS rebinding without egress controls |
| API8 Misconfiguration | Fixed gaps | `/status` and `/api/status` get security headers; outbound URL validation/timeouts; internal secret. Residual: optional admin MFA; hardcoded owner fallback; `robots.txt` allows `/api` (hygiene only) |
| API9 Inventory | Known | OpenAPI paths match handlers; private/admin routes intentionally undocumented; several legacy/console routes (`/api/store`, `/v2/agent/traffic`, `/api/status`) not in discovery docs |
| API10 Unsafe consumption | Hardened | Redirects refused, responses bounded (1 MiB), JAP order ids/links validated, upstream error text capped, Telegram timeout; report URL validated. Residual: single-RPC settlement trust; DNS rebinding |

Fixes landed in that pass: `internalAuth.ts`; `snapshot.ts` + `worker/index.ts`
(`compactSnapshotForStorage`, status headers); `expressShim.ts` (streamed caps → 413); `marketCommerce.ts`
(expired-quote pruning, per-caller cap, IPv6 SSRF ranges, `callerHash`); `mcp.ts` (batch cap 32,
anonymous limits, `buyerKeyId`, seller-safe projections); `safeOutbound.ts` + `x402.ts`, `settlement.ts`,
`boostWatcher.ts`, `justAnotherPanel.ts`, `ops.ts`; `apiRouter.ts` (internal guards, forgot-password
Turnstile, report URL validation, session/boost/credit/root limits, `callerHash`); `marketplaceStore.ts`
(hidden listings excluded, moderation metadata stripped); `ReportsTab.tsx` (unsafe URLs as text); tests
across `worker-api`, `market-commerce`, `mcp`, `x402`, `settlement`, `boostWatcher`, `shop-fulfillment`,
`marketplace`, `market-api`, `auth`. Verification was `npx tsc --noEmit`, `npm run build`, full `npm test`.

**Security headers (`securityHeaders.ts`)** are applied to every response by `withSecurityHeaders`, which
only adds **missing** headers so a handler's own cache policy wins:
`x-content-type-options: nosniff`, `referrer-policy: strict-origin-when-cross-origin`,
`permissions-policy: geolocation=(), camera=(), microphone=(), payment=()`, `x-frame-options: DENY`,
`strict-transport-security: max-age=31536000; includeSubDomains`; `cache-control: no-store` for `/api*`
unless the handler set a public policy; and `DOCUMENT_CSP` for `text/html` — `default-src 'self'`,
`script-src 'self' https://challenges.cloudflare.com https://static.cloudflareinsights.com 'sha256-<theme
script hash>'` (**no `'unsafe-inline'` in `script-src`**), `frame-src` Turnstile, `connect-src 'self'
<turnstile> https://cloudflareinsights.com`, `style-src 'self' 'unsafe-inline'`, `img-src 'self' data:
blob: https:`, `font-src 'self' data:`, `media-src 'self' https:`, `object-src 'none'`, `base-uri 'self'`,
`form-action 'self'`, `frame-ancestors 'none'`. The session token lives in `localStorage`, which is why
the CSP is strict.

**Internal auth (`internalAuth.ts`)**: `x-internal-action` names the action and `x-internal-secret` must
equal `INTERNAL_ACTION_SECRET`; both sides are SHA-256 digested before `timingSafeEqual` so lengths never
leak; an empty secret means `isInternalRequest` returns false (fail closed). Routed on
`POST /api/v2/internal/boost-watch` and `/api/v2/internal/shop-fulfillment`; wrong or missing → **404**,
not 401/403.

**OAuth / bearer**: `POST /api/oauth/token` is `client_credentials` only — an agent key is the client
(`id` = `client_id`, `token` = `client_secret`), scopes can only shrink, tokens live 1 h, are stored as
SHA-256 in the snapshot, and are revived one generation per key revoke. Token endpoint is rate-limited
per IP (20/min). Agent routes accept `Authorization: Bearer` (key or OAuth token), `x-agent-key` and
`X-API-Key`; a 401 sets `WWW-Authenticate: Bearer resource_metadata=…` per RFC 9728 §5.

**CSRF / cookie posture**: sessions are `localStorage` bearer tokens (`x402.session`), **never cookies**,
so there is no cookie-based CSRF surface; every mutation needs an explicit Authorization header or an
order/thread token. Webhook bodies are signed over `rawBody`; outbound webhook URLs refuse private,
loopback, link-local and metadata literals and refuse redirects (`safeOutbound.ts`).

## 17. Body caps, rate limits and the route guard

**Express shim (`src/server/expressShim.ts`)** reproduces exactly the Express subset the router uses
(`get/post/put/patch/delete` with `:params`, `req.body/params/query/headers/ip/method/url`,
`res.status().json()/send()/setHeader()/end()`, `locals`) and is what both the Worker DO and the Node
hosts dispatch through.

- `dispatch(request, { mount: '/api', ip })` strips the mount, matches path + method, builds `req` with
  `rawBody` (needed for webhook HMAC over exact bytes), `query` from `searchParams`, lowercased headers,
  `ip` = `options.ip ?? cf-connecting-ip ?? x-forwarded-for ?? 0.0.0.0`, and `req.get(name)`.
- **Body caps (`bodyLimitForPath`)**: `DEFAULT_BODY_LIMIT_BYTES = 1 MiB`; `UPLOAD_BODY_LIMIT_BYTES =
  8 MiB` only for `^(?:/api)?/v1/agent/market/(?:handle/avatar|listings/[^/]+/file)$`. `Content-Length`
  is checked before reading **and** the stream is counted chunk by chunk (`readTextWithLimit`), so a
  lying header cannot bypass it. Over cap → **413** `{error:'request body too large',
  code:'payload_too_large'}`.
- Body parsing: GET/HEAD → `{}`; `application/json` parsed (invalid JSON yields `{}` + raw, not a throw);
  urlencoded parsed into fields; other content types returned as raw text. `runChain` runs middlewares
  until one does not call `next()`; a handler that never responds logs `[api] … produced no response` and
  returns **204**. `res.locals.trafficRecord` is invoked in `finally`. `router.paths()` returns
  `"METHOD /path"` strings for contract tests.

**Rate limiting (`requestLimits.ts` + `plans.ts`)** — one shared sliding 60 s window per limiter,
in-memory and **not persisted**: `authLimiter`, `authEmailLimiter`, `oauthLimiter`,
`publicReportLimiter`, `publicMessageLimiter`, `messageShopLimiter`, `messageThreadLimiter`,
`orderLimiter`, `reviewLimiter`, `mcpPublicLimiter`, `agentRateLimiter`. Bucket keys are hashed (sha256,
first 32 hex) for emails/tokens; `clientIp` falls back `req.ip → socket.remoteAddress → 'unknown'`.
Throttled routes answer 429 `{error:'Too many requests', code:'rate_limited', retryAfterSec}` +
`Retry-After`.

| Area | Limits (per minute) |
| --- | --- |
| Auth | verify 10/IP + 10/email; register 5/email (+10/IP); login 10/email; forgot 5/email; reset 10/email; email change 5/email; email confirm 10/email; login-2FA 10/ticket; 2FA setup/enable/disable 6/account + 20/IP; session revoke 20/account; revoke-others 6/account + 20/IP; logout 20/IP |
| Public messages | 10/IP; 30/shop; 10/thread |
| Orders | checkout 20/IP; order read 120/IP; confirm 20/IP and 10/token |
| Reviews | 10/IP; 3/order token |
| Reports | 5/IP |
| MCP anonymous | reads 60/IP; writes 20/IP |
| Agent keys | `min(key.rateLimitPerMin \|\| 60, plan.requestsPerMin)`; new keys default 120 |
| Shop/heartbeat/boost/credit writes | consumed from `orderLimiter` (`my-shop-heartbeat` 30/key, `my-shop-write` 60/key) |

Plans (`plans.ts`): free — 10 products, 10 listings, 1 handle, 60 req/min; pro — 250/250/3/600. An
unknown tier falls back to free (fail closed).

**Route guard (`routeGuard.ts`)** decides whether a document URL names something real before the shell
is served: `console` → exists; `app` → only `/`; `guide`/`policy` → data lookup; `shop`/`listing` → one
`GET /api/v2/market/shop/:handle` read; `order` → `GET /api/v2/market/order/:token`; `message` →
`GET /api/v2/market/messages/:token`. It **fails open** on a null lookup or an unexpected status; 404 →
absent; a 200 without a shop body is treated as a contract change and served; a listing must appear in
the shop's listing array (so an inactive listing 404s). `resolveDocument` returns `{exists, body}` so the
Worker renders from the read it already made instead of fetching twice.

## 18. Health, ops notifications, request ids, logging

- `GET /api/health` (router): `no-store`, performs a real `marketDb.listShops()` read, 200
  `{status:'ok', service:'x402.website', api:'v2'}` or 503 `{status:'degraded', …}`. **No counts echoed**
  (inventory-leak avoidance).
- `/api/status` (JSON) and `/status` (HTML, noindex) are answered by the Worker before DO and assets.
- `x-request-id` on every response (`ops.ts`): an incoming safe id matching `^[A-Za-z0-9._-]{1,80}$` is
  preserved, else a UUID; `attachRequestId` never overwrites; bodies dropped for 204/304.
- `notifyOperator(notice)`: Telegram `sendMessage` first when `TELEGRAM_BOT_TOKEN` +
  `TELEGRAM_OWNER_ID` are present (text truncated to 3500, 10 s timeout, `safeFetchText`), else email to
  `OPS_ALERT_EMAIL || PLATFORM_ADMIN_EMAIL || supportAddress()` with an HTML-escaped `<pre>` body;
  never throws; returns `{ok, transport: 'telegram'|'email'|'none', error?}`. Used by the backup cron
  failure path and shop-fulfilment failure alerts.
- Log prefixes: `[core]`, `[api]`, `[cron]`, `[inbox]`, `[mail]`, `[site-analytics]`, `[telegram]`.
  **Never log request bodies, snapshots, tokens or mail content**; slow dispatch > 1000 ms warns.

## 19. Tests, commands and deploy workflow

Tests: 44 `*.test.ts` files exist (`src/**` + `scripts/indexnow.test.ts`); `npm test` chains **41** of
them, one `tsx` process at a time, no test runner — each file self-runs with `node:assert/strict` and its
own counters. **Not in `npm test`**: `agentCredentials.test.ts`, `apiTraffic.test.ts`, `ops.test.ts` —
and `ops.test.ts` is the backup/manifest/retention/restore-dry-run/request-id/notify-transport suite, so
the platform-ops surface is partly outside the default gate. Run any single file with `npx tsx <file>`.
Each suite injects its own seams (`setBindings`, `setMailTransport`, `setTurnstileVerifier`,
`resetRateLimitersForTests`, `injectClock`, `clearSiteAnalyticsCache`, `market.db` isolation) and never
touches the network.

| Command | Effect |
| --- | --- |
| `npm install` | install deps |
| `npm run dev` | Vite on `:3000` (`--host 0.0.0.0`) with the API router + discovery middleware mounted; `PUBLIC_ORIGIN=http://localhost:<port>` unless set |
| `npm run build` | `vite build` then `tsx scripts/prerender.tsx` (writes `shell.html`, prerendered pages, JSON-LD) |
| `npm start` | `tsx server.ts` — Express host serving `dist/` + `/api` (`PORT`, default 3000) |
| `npm run lint` | `tsc --noEmit` |
| `npm test` | the 41 chained `tsx` suites |
| `npm run deploy` | `bash scripts/deploy.sh` — unsets `CLOUDFLARE_API_TOKEN` unless `DEPLOY_WITH_API_TOKEN=1`, preflights `wrangler whoami`, builds, `npx wrangler deploy "$@"` |
| `npm run deploy:staging` | `bash scripts/deploy-staging.sh` — build + `wrangler deploy -c wrangler.staging.jsonc` |
| `npm run indexnow [-- --dry-run] [-- --sitemap <url>]` | submit the sitemap to IndexNow |
| `npm run mail:token` | refresh the local `.env` mail credential from the wrangler OAuth session |
| `npm run telegram:setup [-- --delete]` | configure/remove the Telegram webhook + command list |
| `npx tsx scripts/restore-backup.ts <file>` | validate a backup JSON (dry run only) |
| `node scripts/check-citations.mjs <docs…>` | verify `path:line` citations in docs |
| `npx wrangler login` / `npx wrangler secret put <NAME>` / `npx wrangler tail` | OAuth session / secrets / live logs |
| `npx wrangler email sending list\|enable x402.website` | verify/onboard the sending domain |
| `npx wrangler r2 object get` | pull a backup or manifest out of R2 |

**Local dev workflow**: `cp .env.example .env`, fill local values (`.env` is gitignored, mode 600;
`npm run mail:token` can write the mail credential), use the documented Turnstile test keys locally (the
server still requires a token), `npm run dev`. Dev-only affordances (when `NODE_ENV !== 'production'`):
console mail transport, dummy Turnstile secret, in-memory R2 fallback for delivery files, unverified
settlement mode, and demo seed data unless `SEED_DEMO_DATA=0`. **Edge safety**: the Worker refuses
`/api/*` and pretty machine paths with 500 `not_configured` unless `NODE_ENV === 'production'`, and both
wrangler configs set `NODE_ENV=production`. Local Node hosts (`server.ts` and the Vite plugin) mount the
same router: discovery documents via a shared `serveDiscovery()`, `apiTraffic.record` at `/api` **before**
the body parser so malformed requests still count, `express.json({ limit: '8mb' })`, JSON 404 `not_found`
for unmatched `/api/*`, and 400 `{error:'invalid JSON body', code:'invalid'}` on a parse error.
`vite.config.ts` splits vendor chunks (`react-vendor`, `charts-recharts`, `charts-d3`,
`markdown-remark`, `markdown-syntax`, `icons-vendor`, `confetti-vendor`, `vendor`).

**Deploy flow**: `npx wrangler login` (OAuth session owns Workers + Email Sending) → `npm run deploy`
(preflight `whoami` **before** the ~15 s build, build + prerender, `wrangler deploy`) → post-deploy checks:
`GET /api/status` and `/status`, crawl the sitemap URLs, confirm `x-request-id`, watch `npx wrangler
tail`. Outside wrangler: Email Sending domain onboarding, Email Routing rule for `support@x402.website`
→ Worker, zone Web Analytics (RUM) enabled, secrets set with `wrangler secret put`. Staging via
`npm run deploy:staging`.

**Ship gate**: `npm run lint` → `npm test` → `npm run build` (after touching worker, snapshot, shim,
headers, SEO or admin routes, also `npx tsx src/server/ops.test.ts` and
`npx tsx src/server/apiTraffic.test.ts`).

## 20. Safety rules — non-negotiables

1. **One writer, one snapshot, write-before-respond.** A write that cannot persist answers 503
   `storage_unavailable`; a 201 must be durable. Reads never persist except the ≤1/min traffic flush and
   download entitlements.
2. **Snapshot budget.** Compact only disposable public sections oldest-first to ≤ 110 KiB; warn at 100
   KiB, error at 128 KiB; never trim auth, shops, listings, orders, fees, boosts or OAuth.
3. **Bound public-writable surfaces on the way in**: reports 200, inbox 120 × 8 KB / 200-char subject,
   shop messages 1000 threads × 100 messages × 2000 chars, reviews, audit 100, traffic 35 days, MCP batch
   32, request bodies 1 MiB (8 MiB uploads).
4. **The guard fails open, the policy fails closed.** Existence checks serve the page on API error;
   `INTERNAL_ACTION_SECRET`, `TURNSTILE_SECRET`, `X402_PAY_TO` and mail config all fail closed.
5. **No secrets in the browser bundle.** `owner.ts` is server-only; full keys are returned only to the
   owner's own session; hiding nav or a tab is cosmetic, `requirePlatformAdmin` is the gate.
6. **Never log secrets or content.** No request bodies, snapshots, mail bodies or subjects, tokens; the
   mail log carries a masked recipient and subject only; errors are summarized by name.
7. **Scheduling is not an open webhook.** The cron only calls secret-guarded internal routes; the DO's
   `/__snapshot` and `/__inbox` are reachable only through the Worker binding.
8. **Deploy hygiene.** Token unset for wrangler calls; OAuth preflight before the build; staging is a
   separate Worker with no routes. Purge/seed never runs against production content — `SEED_DEMO_DATA=0`
   plus `applySnapshot`'s `clearDemoConfig()` is what protects it.
9. **Money is never held.** Sales are buyer→seller; `PLATFORM_FEES_ENABLED = false` hides the fee routes
   (404). Admin routes read, annotate and hide only — **no admin route moves money**; owner settings are
   read-only deployment facts.
10. **Support mail stays in the Worker.** No forwarding to a personal mailbox; attachments dropped with a
    marker; replies are plain text.
11. **SEO hard rules.** Canonical is always `https://x402.website`; unknown documents 404 with `noindex`;
    `.html` aliases 301; unknown `/.well-known/*` and dotted assets are JSON 404s; `Vary: Accept` on
    documents; `script-src` allows an inline script only by its recomputed SHA-256 hash.
12. **Never commit or print config values.** Name bindings, vars and secrets; never paste their values,
    `.env` contents, tokens, account identifiers or personal addresses into docs, tickets or skills.

## 21. Known gaps, drift and roadmap (state these honestly)

Source-verified drift between docs and code:

1. `snapshot.ts` is **v19**; `README.md`/`ARCHITECTURE.md` still say 18 and list only v13–v17.
2. `ARCHITECTURE.md` claims `ApiCore` runs `purgeDemoContent()` when `RESET_DEMO_DATA` is set. There is
   **no** `RESET_DEMO_DATA` handling in `worker/index.ts` and no such var; `purgeDemoContent()` is
   exported but never called.
3. `ops.test.ts`, `apiTraffic.test.ts` and `agentCredentials.test.ts` are outside `npm test` (41 of 44).
4. **No automated restore path** — `scripts/restore-backup.ts` only validates; `docs/runbooks/restore.md`
   step 3 defers to an out-of-band DO storage write.
5. R2 audit history is write-only in practice: `listRecentAuditFromR2` exists, no route reads it, and
   `GET /api/v2/admin/audit` serves only the 100-row in-memory window.
6. `/__snapshot` and `/__inbox` on the DO check only the `x-internal-action` header or method, no shared
   secret. Safe today because the DO is only invocable through the Worker binding — never forward
   arbitrary paths to it.
7. MCP tool count: 21 defined, 20 active with fees off (matches `llms.txt`); `README.md`/
   `ARCHITECTURE.md` still say 17.
8. `.env.example` mentions a `/analytics` dashboard reading RUM; no such route or console page exists —
   `siteAnalytics.ts` feeds only the Telegram bot.
9. Staging has no R2/EMAIL/cron, so backups, hosted files, mail and boost watching do not work there;
   `SEED_DEMO_DATA=0` sits next to `STAGING_SEED_DEMO=1`.
10. `DESIGN.md` §6.2 says there is no `/console` route; there is, and it is deep-linkable.
11. `ARCHITECTURE.md` route tables lag the router: missing `/api/v2/agent/traffic`,
    `/api/v2/market/my-shop/heartbeat`, `/api/v1/agent/market/heartbeat`,
    `/api/v2/market/order/:token/file`, the admin suspend/restore/takedown routes, the admin
    refunds/orders/note/nudge/funnel/insights routes, `/api/v2/admin/inbox/:id/sent-copy` and
    `/api/v2/admin/keys/:id/revoke`.
12. `GET /api/v2/market/fees` and `/api/v2/admin/fees` return 404 while fees are disabled.
13. Activity instrumentation covers seller message replies, seller order replies, resend and both heartbeats; login/register and boost/credit confirmations still do not touch `lastActiveAt`; `touchActivityForOwner` is test-only.
14. Residual security/ops risk (OWASP audit, `docs/reviews/01`, `docs/reviews/07`, O16): TOTP secrets,
    agent-key tokens and pending codes are plaintext in the snapshot and therefore in R2 backups;
    rate limiters are in-memory in the one DO with no edge/WAF rules; `routeGuard` lookups are unmetered
    DO round trips; `run_worker_first: ["/*"]` bills asset requests; `compatibility_date` is stale;
    `workers_dev`/`preview_urls` are not disabled; no CI gate or `wrangler versions` rollback;
    `robots.txt` does not disallow `/api`.
15. Single-object scaling ceiling (O5): all mutable state is one 128 KiB DO value; caps (2,000 orders,
    1,000 threads × 100 messages, 35 days of traffic) can collide; a failed write is 503, a failed flush
    is silent. The proposal is to move orders/messages/reviews/traffic into DO SQLite tables.
16. Analytics are projections: no event counters, listing views can be lost on read paths, no alerting
    beyond `notifyOperator` and `/status`.
17. Webhooks are single-attempt (`orderWebhooks.ts`) — failures swallowed with no log, retry or outbox.
18. `docs/runbooks/` contains only `restore.md` — no runbook for deploy rollback, secret rotation (mail
    token, Telegram, JWS key, `INTERNAL_ACTION_SECRET`), R2 lifecycle, or the cron.
19. `docs/audits/route-report-platform.md` gap register O1–O16 is largely open, including the P0 business
    gap: no recorded funded external-wallet payment, file sale, boost or refund.
20. `docs/ROADMAP.md` priorities: prove one real external paid loop; standard x402 buyer interoperability
    (facilitator/EIP-3009 live); buyer protection beyond full-order refunds; seller business
    infrastructure (per-merchant plans, enforced fee collection); operational headroom (single snapshot,
    credentials in snapshot, in-memory limiters, alerting gaps).

## 22. Links, sibling skills and atlas

- **Platform reference** (full architecture/feature matrix, bindings/env names, commands, deploy/dev
  workflow, safety invariants, file-by-file module breakdown, documented gaps):
  [references/platform-reference.md](references/platform-reference.md)
- **Sibling skills** in this repository:
  - [x402-buyer-marketplace](../x402-buyer-marketplace/SKILL.md) — public site and buyer flows.
  - [x402-seller-studio](../x402-seller-studio/SKILL.md) — console, shop studio, orders, auth UX.
  - [x402-agent-commerce](../x402-agent-commerce/SKILL.md) — REST, MCP, OAuth, discovery, protocol.
  - [x402-payments-fulfillment](../x402-payments-fulfillment/SKILL.md) — USDC rails, quotes, ledgers,
    fees, boosts, delivery files.
  - [x402-file-atlas](../x402-file-atlas/SKILL.md) — canonical file-by-file map of the codebase.
- **Live surface**: https://x402.website · https://x402.website/status · https://x402.website/api/status ·
  https://x402.website/sitemap.xml · https://x402.website/llms.txt · https://x402.website/openapi.json ·
  https://x402.website/.well-known/api-catalog · https://x402.website/api/health ·
  https://x402.website/robots.txt
- **Files to read first for platform work**: `worker/index.ts` → `src/server/snapshot.ts` →
  `src/server/expressShim.ts` → `src/server/securityHeaders.ts` → `src/server/head.ts` →
  `src/server/routeGuard.ts` → `src/server/apiRouter.ts` (admin/SEO sections) → `src/server/backup.ts` +
  `docs/runbooks/restore.md` → `wrangler.jsonc` / `.env.example` → `scripts/deploy.sh`.
