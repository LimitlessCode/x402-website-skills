---
name: x402-file-atlas
description: "x402.website source map and complete repository breakdown: every file explained across architecture, components, API router, Cloudflare Worker, docs, tests, assets and scripts. Use this x402-file-atlas skill to navigate the x402.website codebase, trace each route and page to its component and server module, understand the runtime, state, money rails and discovery endpoints, find audits, design specs, strategy notes, public SVGs and test suites, and avoid private files that are never published. Links to the full 296-file map and sibling x402 skills for buyers, sellers, agents, payments and platform ops. https://x402.website"
---

# x402.website File Atlas (https://x402.website) — Complete Repository Breakdown and 296-File Map

[x402.website](https://x402.website) is a marketplace of `@handle` shops for people and AI agents. Sellers publish services, products, API keys or APIs priced in USD and settle directly in USDC on Base; buyers need no account or key. The source tree at revision `fb98726` contains **296 non-generated files**: a React 19 + Vite 6 + Tailwind CSS 4 single-page app, one Cloudflare Worker with a single Durable Object, a framework-agnostic API router, 71 Markdown docs, 44 self-running test suites and 18 public assets.

This skill is the navigation layer for that repository: it explains the shape, runtime, ownership map, docs, tests and assets, and points to the full publishable map at [`docs/FILE_MAP.md`](../../docs/FILE_MAP.md) for the 1–2 sentence purpose of every one of the 296 files.

## 1. How to navigate this codebase

Read in this order when you are new to the repository:

1. **`README.md`** — product model, discovery URLs, runtime shape, commands, payment rails, data model and JustAnotherPanel fulfilment.
2. **`ARCHITECTURE.md`** — runtime shape, state sections, public/agent/owner/console route tables, money rules, identity, reports, demo data and deliberate omissions.
3. **`DESIGN.md`** — dark-default/paper-light theme contract, tokens, typography, component patterns and page anatomy used by every UI file.
4. **[`docs/FILE_MAP.md`](../../docs/FILE_MAP.md)** — the complete 296-file index; open it whenever you need the purpose of an exact path.
5. **`docs/PAYMENTS.md`** — money rails and the authoritative source modules behind settlement, fees, boosts and refunds.

Follow any feature through four layers:

| Layer | Main files | What to look for |
| --- | --- | --- |
| Browser routing and shell | `src/utils/paths.ts`, `src/utils/route.ts`, `src/App.tsx` | Route parsing is shared by SPA and Worker; `App.tsx` picks the page component and applies head/JSON-LD. |
| Page and console UI | `src/components/**` | Public pages in `src/components/marketplace/`, shell in `src/components/`, console panels in `src/components/admin/`, auth flows in `src/components/auth/`. |
| API and domain logic | `src/server/apiRouter.ts` plus service modules such as `marketCommerce.ts`, `marketplaceStore.ts`, `auth.ts`, `settlement.ts`, `x402.ts` | `apiRouter.ts` registers ~134 routes and calls the bounded state modules; `snapshot.ts` defines what persists. |
| Edge runtime | `worker/index.ts`, `src/server/head.ts`, `src/server/marketSsr.ts`, `src/server/routeGuard.ts` | The Worker sends `/api/*` to the Durable Object, rewrites document heads, server-renders crawler HTML, guards 404s and serves assets. |

Fast lookups:

- **"Which component renders this URL?"** → §5.1 route table, or `src/utils/paths.ts` + `src/App.tsx`.
- **"Which server module handles this feature?"** → §5.1 and §5.2, or search `src/server/apiRouter.ts` for the route and follow the import.
- **"What data is persisted?"** → `src/server/snapshot.ts` lists every snapshot section and its owner module; `src/server/payments/ledger.ts` owns the separate SQLite payments table.
- **"What type is this payload?"** → `src/types/marketplace.ts`, `src/types/marketCommerce.ts`, `src/types/store.ts` and `src/utils/marketApi.ts`.
- **"What test covers this?"** → `src/server/<module>.test.ts` mirrors the module name; `src/server/market-api.test.ts` is the large HTTP integration suite.
- **"Is this file publishable?"** → check §9 and §3 of [`docs/FILE_MAP.md`](../../docs/FILE_MAP.md).
- **"Is this doc current?"** → check the date/banner at its top; code at `fb98726` is authoritative. See §12 for known drift.

## 2. Repository shape and counts

296 files = **252 non-test files + 44 test files**. Generated/build/vendor directories (`node_modules/`, `.git/`, `dist/`, `.wrangler/`) are excluded.

| Folder | Files | What lives there |
| --- | ---: | --- |
| `.` (repository root) | 16 | Docs (`README`, `ARCHITECTURE`, `DESIGN`), config (`package.json`, `tsconfig.json`, `vite.config.ts`, `server.ts`, `wrangler*.jsonc`), SPA shell (`index.html`), lockfiles and private `.env` |
| `assets/.aistudio/` | 1 | AI Studio empty-directory guard (not product code) |
| `docs/` | 5 | `PAYMENTS`, `ROADMAP`, `EMAIL-SETUP`, `TELEGRAM`, `SHOPPY-PARITY` |
| `docs/audits/` | 16 | UX lenses, task force, design critiques, GEO/OWASP/route reports, tagline audits |
| `docs/design/` | 13 | Specs for IA, onboarding, fees/quotas, console, public site, TOTP, Accounts and Platform pages |
| `docs/ideas/` | 9 | Dated product/ecosystem idea memos (historical snapshots) |
| `docs/requirements/` | 1 | R0–R6 scope and acceptance record |
| `docs/reviews/` | 9 | Dated engineering, security, money, feature and Cloudflare reviews |
| `docs/runbooks/` | 1 | Backup and restore runbook |
| `docs/sandbox-tests/` | 5 | Five persona sandbox test reports |
| `docs/strategy/` | 12 | Strategy, monetization, marketing and action-plan memos |
| `public/` | 2 | `robots.txt`, `favicon.ico` |
| `public/fonts/` | 2 | Self-hosted Geist and Geist Mono WOFF2 files |
| `public/images/socialfarmer/` | 14 | Demo shop (`@socialfarmer`) SVG listing images and logo |
| `scripts/` | 9 | Deploy, prerender, IndexNow, mail-token, restore, Telegram setup, citation checker + test |
| `src/` root | 4 | `App.tsx`, `main.tsx`, `index.css`, `vite-env.d.ts` |
| `src/components/` | 12 | Shared shell, landing, docs, guides, legal, report modal, 404 |
| `src/components/admin/` | 19 | Merchant console panels and owner platform panels |
| `src/components/admin/platform/` | 4 | Shared owner Platform primitives |
| `src/components/auth/` | 6 | Sign-up, sign-in, reset, Turnstile and shared auth UI |
| `src/components/marketplace/` | 13 | Public marketplace pages, checkout, orders, reviews, messaging |
| `src/components/ui/` | 2 | `ScrollRail` and `StateCard` primitives |
| `src/data/` | 5 | Guides, policies, example shop, listing templates, initial/demo data |
| `src/server/` | 96 | Server/commerce/discovery engine: 56 production modules + 40 tests |
| `src/server/payments/` | 2 | Metered-payments SQLite ledger + test |
| `src/types/` | 3 | Shared TypeScript domain types |
| `src/utils/` | 14 | Client/shared utilities: 12 production modules + 2 tests |
| `worker/` | 1 | Cloudflare Worker entry, `ApiCore` Durable Object, cron and email handlers |
| **Total** | **296** | **252 non-test files + 44 test files** |

Cross-cuts: `src/server/` including `payments/` is **98 files** (57 production + 41 tests); docs are **71 files**; public assets are **18 files**.

## 3. Runtime architecture

- **Stack:** React 19, Vite 6, Tailwind CSS 4, TypeScript (strict-ish, `tsc --noEmit`), Express only as the local Node host. No server framework in production: the router works on plain Request/Response objects through `src/server/expressShim.ts`.
- **Edge:** `worker/index.ts` (803 lines) is the Worker default export (`fetch`, `scheduled`, `email`). `run_worker_first: ["/*"]` and `html_handling: "none"` in `wrangler.jsonc` mean every request enters the Worker before assets.
- **API host:** one Durable Object class `ApiCore`, single instance named `x402-core` (SQLite-backed class). It mounts `src/server/apiRouter.ts` at `/api` and dispatches through `expressShim.ts`.
- **Local hosts:** `server.ts` (`npm start`) and the Express middleware in `vite.config.ts` (`npm run dev`) mount the same router at `/api`, so local and deployed behavior share one route implementation.
- **State:** one versioned JSON snapshot in Durable Object storage key `state`, defined by `src/server/snapshot.ts` (`SNAPSHOT_VERSION = 19`). It is compacted to ≤110 KiB before `put` against the 128 KiB DO value limit. Section owners: `auth.ts`, `marketplaceStore.ts`, `apiRouter.ts` (`StoreDatabase`), `marketCommerce.ts`, `agentTraffic.ts`, `feeLedger.ts`, `inbox.ts`, `adminAudit.ts`, `oauth.ts`, `shopMessages.ts`, `shopReviews.ts`, `boosts.ts`. The metered-payment ledger is separate in DO SQLite (`src/server/payments/ledger.ts`, `payments` table, `txHash UNIQUE` replay guard).
- **R2:** one `DELIVERY_FILES` bucket serves hosted delivery files, hosted shop avatars, snapshot backups (`src/server/backup.ts`) and the audit sink (`src/server/auditSink.ts`).
- **Money:** marketplace orders settle **buyer → seller** in USDC on Base, verified on-chain by `src/server/settlement.ts`; optional gasless EIP-3009 goes through a configured facilitator. `GET /api` is the only metered route (0.02 USD x402 v2, paid to `X402_PAY_TO`) handled by `src/server/x402.ts` + `src/server/payments/ledger.ts`. Boosts and prepaid credits live in `src/server/boosts.ts`, `boostAssets.ts` and the minute cron `boostWatcher.ts`. The 1% platform fee feature is **off** (`PLATFORM_FEES_ENABLED = false` in `src/utils/fees.ts`).
- **Identity and agents:** human accounts use email/password/Turnstile, email verification, bearer sessions, TOTP 2FA (`auth.ts`, `totp.ts`). Agent credentials are API keys or OAuth `client_credentials` tokens (`agentCredentials.ts`, `oauth.ts`); MCP at `/api/mcp` exposes 21 tools, 20 enabled while fees are off (`mcp.ts`).
- **Discovery and SEO:** discovery documents are generated by the Worker/router from code: `/llms.txt`, `/sitemap.xml`, `/feed.xml`, `/indexnow.txt`, `/auth.md`, `/openapi.json`, `/.well-known/acp.json`, `/.well-known/api-catalog`, `/.well-known/x402.json`, `/.well-known/did.json`, and the OAuth RFC 9728/8414 metadata. Crawlers and non-JS fetchers get route heads and SSR HTML via `head.ts`, `marketSsr.ts`, `pageMeta.ts` and `routeGuard.ts`.
- **Background work:** the every-minute cron runs boost payment watching, JustAnotherPanel auto-fulfilment (`shopFulfillment.ts`) and R2 snapshot backup (`backup.ts`). The Worker `email()` handler routes inbound mail to the operator inbox (`inbox.ts`).
- **Build and deploy:** `npm run build` = `vite build` then `tsx scripts/prerender.tsx` (prerenders landing, docs, guides, legal, `/new` fallback into `dist/`). `scripts/deploy.sh` builds and runs `wrangler deploy`; `scripts/deploy-staging.sh` uses `wrangler.staging.jsonc`. The Worker refuses `/api/*` unless `NODE_ENV` is production.

## 4. Top 30 files for understanding the product

| # | File | Why it matters |
| ---: | --- | --- |
| 1 | `README.md` | Best single entry point: product model, discovery URLs, runtime shape, commands, payment rails, data model, fulfilment. |
| 2 | `ARCHITECTURE.md` | Authoritative architecture and route tables (public, agent, owner, console), state/settlement rules, deliberate omissions. |
| 3 | `DESIGN.md` | Design-system contract (dark default/paper light, tokens, components, page anatomy) every UI file follows. |
| 4 | `docs/PAYMENTS.md` | Money rails end to end (settlement, fees, boosts, refunds) and the source modules that implement them. |
| 5 | `wrangler.jsonc` | Deployed topology: Worker, Durable Object, R2, Email, cron, public vars and routes. |
| 6 | `worker/index.ts` | The Cloudflare runtime: DO/assets routing, discovery documents, head/SSR rewriting, status, cron, email. |
| 7 | `src/App.tsx` | SPA shell and route-to-page mapping, auth/session gating, head/JSON-LD, modal orchestration. |
| 8 | `src/server/apiRouter.ts` | 7,284-line backend API surface (~134 routes) and discovery-document generators. |
| 9 | `src/server/expressShim.ts` | Why the same router runs under Express and the Worker; request/response/body-limit semantics. |
| 10 | `src/server/marketCommerce.ts` | Order/commerce core: quotes, stock, settlement, fulfilment/refund, reviews, idempotency, file entitlements. |
| 11 | `src/server/marketplaceStore.ts` | Shops, handles, listings, public projections, moderation, payout address, 72h activity rule, demo seed. |
| 12 | `src/server/settlement.ts` | How a "paid" order is proven against Base USDC; the marketplace trust boundary. |
| 13 | `src/server/x402.ts` | x402 v2 wire format and facilitator flow for the metered API and agent purchases. |
| 14 | `src/server/auth.ts` | Account security: password/Turnstile/email verification, sessions, TOTP, email changes, rate limits. |
| 15 | `src/server/oauth.ts` | OAuth `client_credentials` token issuance, scopes, metadata and revocation for agents. |
| 16 | `src/server/mcp.ts` | MCP machine-commerce surface: tool definitions, auth/scopes, limits, idempotency. |
| 17 | `src/server/openapi.ts` | Hand-maintained OpenAPI 3.1 contract; cross-check against the router. |
| 18 | `src/server/deliveryFiles.ts` | Hosted-file/avatar storage, signed download entitlements, refund revocation. |
| 19 | `src/server/boosts.ts` | Boost/credit promotion model and quote lifecycle. |
| 20 | `src/server/snapshot.ts` | Single-DO state persistence, versioning, compaction and 128 KiB constraints. |
| 21 | `src/server/head.ts` | Route-specific head, prerendered body and 404 handling for crawlers/no-JS fetchers. |
| 22 | `src/server/marketSsr.ts` | Crawler-visible shop/listing/directory/new HTML + JSON-LD. |
| 23 | `src/utils/marketApi.ts` | Complete typed client view of marketplace and agent interactions used by the SPA. |
| 24 | `src/types/marketplace.ts` + `src/types/marketCommerce.ts` | Domain vocabulary for shops, listings, orders, deliveries, reviews and refunds. |
| 25 | `src/components/LandingPage.tsx` | Public product pitch, handle checker, example shop, live preview, FAQ and CTAs. |
| 26 | `src/components/marketplace/ListingDetailPage.tsx` | Human buyer purchase path: listing, buyer inputs, checkout dialog, payment proof, reviews. |
| 27 | `src/components/marketplace/MarketOrderPage.tsx` | Buyer post-purchase surface: payment/confirm, files, refunds, chat, reviews. |
| 28 | `src/components/admin/AdminDashboard.tsx` | Signed-in console shell and the complete tab/navigation model (merchant + owner). |
| 29 | `src/components/admin/MyShopPanel.tsx` | Largest seller surface: profile, payout, listings, onboarding, boost; defines the seller experience. |
| 30 | `src/data/policies.ts` | Legal/trust copy (6 policies) that must stay true to the code; documents open legal placeholders. |

## 5. Route/page ↔ component ↔ server module map

### 5.1 Public pages

| Path | Page component(s) | Server / data modules | Rendering and notes |
| --- | --- | --- | --- |
| `/` signed out | `src/components/LandingPage.tsx` | `src/data/exampleShop.ts`, `src/data/guides.ts`, `src/utils/pageMeta.ts` | Build-prerendered with `FAQPage` JSON-LD; hydrates as SPA. |
| `/` signed in | `src/components/marketplace/ShopDirectoryPage.tsx` | Same as `/shops` | Signed-in root shows the directory. |
| `/shops` | `ShopDirectoryPage.tsx` | `src/server/apiRouter.ts` (`/v2/market/shops`, `/browse`, `/listings`, `/catalog`), `marketplaceStore.ts`, `browseRank.ts`; `src/utils/marketApi.ts` | Worker SSR (`marketSsr.ts`) + SPA; `?view=` sections. |
| `/new` | `src/components/marketplace/NewListingsPage.tsx` | `marketplaceStore.ts`, `apiRouter.ts` (`/v2/market/catalog?limit=24`), `marketSsr.ts` | Prerendered fallback + Worker SSR + SPA polling (~8s while visible). |
| `/@<handle>` | `ShopPage.tsx`, `VendorReviews.tsx`, `MessageShopForm.tsx` | `marketplaceStore.ts`, `shopReviews.ts`, `shopMessages.ts`, `marketSsr.ts`, `routeGuard.ts`, `pageMeta.ts` | SSR + SPA; `noindex` when shop hiding; 404 for unknown handles. |
| `/@<handle>/<listingId>` | `ListingDetailPage.tsx`, `PaymentProof.tsx`, `ReviewSection.tsx`, `MessageShopForm.tsx` | `marketplaceStore.ts`, `marketCommerce.ts`, `settlement.ts`, `x402.ts`, `shopReviews.ts`, `apiRouter.ts`, `marketSsr.ts`, `routeGuard.ts` | SSR `Product`/`Offer` + SPA; 404 when listing is absent from that shop. |
| `/order/<token>` | `MarketOrderPage.tsx`, `OrderChat.tsx`, `ReviewSection.tsx`, `PaymentProof.tsx`, `useCountdown.ts`, `CopyButton.tsx` | `marketCommerce.ts`, `deliveryFiles.ts`, `orderMail.ts`, `orderWebhooks.ts`, `apiRouter.ts` | SPA only; `noindex`; token is the only credential. |
| `/messages/<token>` | `BuyerMessagePage.tsx` | `shopMessages.ts`, `apiRouter.ts` | SPA only; `noindex`; token is the only credential. |
| `/docs` | `src/components/DocsPage.tsx` | Content inline; `scripts/prerender.tsx`, `src/utils/pageMeta.ts` | Prerendered 12-section reference; TOC and code samples. |
| `/guides`, `/guides/<slug>` | `GuidePages.tsx`, `MarkdownRenderer.tsx` | `src/data/guides.ts` (9 guides), `scripts/prerender.tsx`, `routeGuard.ts` | Prerendered `CollectionPage`/`Article`; unknown slug 404. |
| `/legal`, `/legal/<slug>` | `PolicyPages.tsx`, `MarkdownRenderer.tsx`, `LegalPageModal.tsx` | `src/data/policies.ts` (6 policies), `scripts/prerender.tsx`, `routeGuard.ts` | Prerendered policy pages plus modal policy/FAQ rendering. |
| `/signup`, `/login` | `src/components/auth/AuthCard.tsx`, `SignUpFlow.tsx`, `SignInForm.tsx`, `ResetPasswordFlow.tsx`, `TurnstileWidget.tsx`, `AuthNotice.tsx` | `auth.ts`, `totp.ts`, `mailer.ts`, `requestLimits.ts`, `apiRouter.ts` `/auth/*`; client `src/utils/turnstile.ts`, `session.ts` | SPA; `/signup?handle=` carries handle intent; `/login` is `noindex`. |
| `/console`, `/console/<tab>` | `AdminDashboard.tsx` + tab panels below | `apiRouter.ts` console/admin routes; `auth.ts`, `marketplaceStore.ts`, `marketCommerce.ts`, and admin modules | SPA; deep-linkable validated tabs; `noindex`; unknown tab 404. |
| Unmatched path | `src/components/NotFoundPage.tsx` | `routeGuard.ts`, `worker/index.ts`, `pageMeta.ts` | Worker answers 404 + `noindex`; page components also render not-found states. |

Global shell: `src/components/Navbar.tsx` (nav, account menu, notifications), `Footer.tsx` (links, theme switch), `ThemeSwitch.tsx`, `ReportModal.tsx` (posts to `/api/v2/market/reports`), `src/components/ui/StateCard.tsx` and `ScrollRail.tsx` (latter currently has no importers).

### 5.2 Signed-in console tabs

Tabs are declared in `src/utils/paths.ts` (`CONSOLE_TABS`), grouped and gated in `AdminDashboard.tsx`, and mounted at `/console/<tab>`. `fees` and `ledger` are hidden while `PLATFORM_FEES_ENABLED` is false.

| Tab | Component(s) | Server modules and routes | Notes |
| --- | --- | --- | --- |
| `shop` | `MyShopPanel.tsx`, `BoostShopPanel.tsx` | `marketplaceStore.ts`, `deliveryFiles.ts`, `boosts.ts`, `boostAssets.ts`, `apiRouter.ts` (`/v2/market/my-shop`, `/v1/agent/market/handle*`, `/v1/agent/market/listings*`, boost/credit routes) | Profile, handle, payout address, visibility, listings, ordering, boost section. |
| `products` | `ProductsPanel.tsx` | `marketplaceStore.ts`, `deliveryFiles.ts`, `apiRouter.ts` listing routes | Dedicated catalog/editor: kind filters, draft/publish, hosted files, serial keys, request fields, quotas. |
| `orders` | `OrdersPanel.tsx` | `marketCommerce.ts`, `deliveryFiles.ts`, `orderMail.ts`, `orderWebhooks.ts`, `apiRouter.ts` seller order routes | Fulfil/resend/refund/decline/requote, buyer brief, order chat. |
| `messages` | `MessagesPanel.tsx` | `shopMessages.ts`, `apiRouter.ts` seller message routes | Shop-message inbox, reply/read/block. |
| `fees` (hidden) | `FeesPanel.tsx` | `feeLedger.ts`, `apiRouter.ts` route guard | Merchant fee statement, read-only; disabled with fees. |
| `agents` | `AgentApiTab.tsx`, `AgentTrafficChart.tsx`, `AgentKeyNotice.tsx` | `agentCredentials.ts`, `agentTraffic.ts`, `plans.ts`, `requestLimits.ts`, `apiRouter.ts` legacy `/api/agent-keys`, `/v2/agent/traffic` | Create/revoke keys, scopes, caps, traffic chart. |
| `settings` | `SettingsPanel.tsx` | `auth.ts`, `totp.ts`, `owner.ts` | Email/password change, TOTP QR/recovery, sessions, email preferences; owner sees money/deployment facts. |
| `overview` (owner) | `OverviewPanel.tsx`, `OverviewCharts.tsx`, `OverviewModals.tsx` | `apiRouter.ts` (`/v2/admin/funnel`, `/insights`), `siteAnalytics.ts`, `agentTraffic.ts`, `apiTraffic.ts`, `salesLedger.ts` | Live funnel, charts and drill-downs. |
| `ledger` (owner, hidden) | `FeeLedgerPanel.tsx` | `feeLedger.ts`, `apiRouter.ts` `/v2/admin/fees` | Owner fee book; hidden with fees. |
| `inbox` (owner) | `InboxPanel.tsx` | `inbox.ts`, `mailer.ts`, `apiRouter.ts` `/v2/admin/inbox*`, `worker/index.ts` `email()` | Support mailbox, threads, replies, sent copies. |
| `accounts` (owner) | `AdminAccountsPanel.tsx`, `admin/platform/*` | `apiRouter.ts` (`/v2/admin/accounts`, `/audit`, suspend/restore, key revoke), `adminAudit.ts`, `auditSink.ts` | Account register, masked view, CSV, audit trail. |
| `refunds` (owner) | `RefundsPanel.tsx` | `marketCommerce.ts`, `apiRouter.ts` `/v2/admin/refunds` | Read-only queue + seller nudge; no approve/decline money action. |
| `reports` (owner) | `ReportsTab.tsx` | `marketplaceStore.ts` moderation, `apiRouter.ts` `/v2/admin/reports`, `/v2/market/reports` | Resolution, internal note, listing takedown/restore, shop suspend/restore. |

Shared seller-panel notice `AgentKeyNotice.tsx` is used by the shop, products, orders and messages panels when no usable API key exists. Owner Platform primitives shared by the owner panels live in `src/components/admin/platform/`: `PlatformPage.tsx`, `PlatformControls.tsx`, `PlatformStates.tsx` and barrel `index.ts`. Owner-only routes also include `POST /api/v2/admin/notify`, `GET /api/v2/admin/settings`, `GET /api/v2/admin/orders*` and `GET /api/v2/admin/payments`.

### 5.3 Machine, discovery and API families

| Surface | Handler and modules | Purpose |
| --- | --- | --- |
| `/api` (metered) | `src/server/x402.ts`, `payments/ledger.ts`, `paymentIdentifier.ts`, `offerReceipt.ts` | x402 v2 paid index (0.02 USD); 402 `PAYMENT-REQUIRED`, `PAYMENT-RESPONSE`, SQLite ledger replay guard. |
| `/api/v2/market/*` | `apiRouter.ts`, `marketCommerce.ts`, `marketplaceStore.ts`, `shopReviews.ts`, `shopMessages.ts`, `deliveryFiles.ts`, `boosts.ts`, `browseRank.ts` | Public keyless reads/writes: shops, listings, catalog, checkout/confirm, orders, reviews, messages, reports, boosts, downloads. |
| `/api/v1/agent/*` | `apiRouter.ts`, `agentCredentials.ts`, `marketCommerce.ts`, `marketplaceStore.ts`, `plans.ts`, `requestLimits.ts` | Keyed seller/agent REST surface with scopes and plan limits. |
| `/api/mcp` | `src/server/mcp.ts`, `agentCredentials.ts`, `marketCommerce.ts` | JSON-RPC 2.0 MCP server; 21 defined tools (20 enabled without fees) for public, buyer and seller actions. |
| `/api/oauth/token` + `/.well-known/oauth-*` | `src/server/oauth.ts` | `client_credentials` grant, scope narrowing, 1h SHA-256-hashed tokens, RFC 9728/8414 metadata. |
| `/api/auth/*` | `apiRouter.ts`, `auth.ts`, `totp.ts`, `mailer.ts`, `requestLimits.ts` | Sign-up, verify, sign-in, 2FA, sessions, password reset/change, email preferences, notifications, Turnstile config. |
| `/api/v2/admin/*` | `apiRouter.ts`, `adminAudit.ts`, `auditSink.ts`, `feeLedger.ts`, `inbox.ts`, `salesLedger.ts`, `siteAnalytics.ts`, `owner.ts` | Owner-only console APIs, audit, analytics, moderation, inbox, fee book. |
| `/api/v2/internal/*` | `internalAuth.ts`, `boostWatcher.ts`, `shopFulfillment.ts` | Cron-only boost watch and shop-fulfilment triggers behind a shared secret. |
| `/api/telegram/webhook` | `src/server/telegram.ts`, `ops.ts` | Owner-only Telegram analytics bot. |
| `/api/store`, `/api/agent-keys` | `apiRouter.ts` (`StoreDatabase`) | Legacy store config and console key endpoints. |
| `/api/status`, `/status` | `apiRouter.ts`, `worker/index.ts`, `securityHeaders.ts` | Readiness probes (R2 / API core) with security headers. |
| `/llms.txt`, `/sitemap.xml`, `/feed.xml`, `/indexnow.txt`, `/auth.md`, `/openapi.json` | `apiRouter.ts` (`seo.ts`), `authMd.ts`, `openapi.ts`, `worker/index.ts` | Generated machine-readable documents; no checked-in static copies. |
| `/.well-known/acp.json`, `api-catalog`, `x402.json`, `did.json` | `acp.ts`, `apiCatalog.ts`, `x402Manifest.ts`, `offerReceipt.ts` | ACP discovery, RFC 9727 API catalog + `Link` header, x402 manifest, offer-receipt signing key. |
| `/robots.txt`, `/favicon.ico`, `/fonts/*`, `/images/socialfarmer/*` | `public/**` | Static assets served from the Worker asset bundle. |
| Redirects and aliases | `worker/index.ts`, `head.ts`, `apiRouter.ts` | `/api/v1` → `/api` (308), HTML alias 301s, lowercase machine paths, `/legal/custody` → `/legal/payments`, `/@handle` encoding. |

## 6. Docs, audits, design, reviews, strategy and ideas (71 Markdown files)

| Directory | Files | What is inside | Authority |
| --- | ---: | --- | --- |
| `docs/` | 5 | `PAYMENTS.md` (rails, flows, verification), `ROADMAP.md` (baseline, gaps, phases), `EMAIL-SETUP.md`, `TELEGRAM.md`, `SHOPPY-PARITY.md` (build contract + dated deltas) | Current operational/product reference; `ROADMAP.md` is dated 2026-12-26. |
| `docs/audits/` | 16 | `10-task-force-*` and `10-audit-{public,seller,buyer-platform}.md` (three-lens UX audit), `11-deferred-legal-and-owner-decisions.md`, `design-critique-*`, `geo-analysis-2026-12-28.md`, `owasp-api-top10-2026-12-31.md`, `route-report-{marketing,platform}.md`, `tagline-audit.md`, `tagline-options.md`, `full-ux-architecture-marketing-report.md` | Dated snapshots; consult the 2026-12-30 consolidated report and current code for resolved items. |
| `docs/design/` | 13 | `01-information-architecture` through `09-accounts-redesign-ideal`; `10-platform-pages-refresh-brief`, `10-platform-refresh-spec`, `10-proposal-a-page-ux`, `10-proposal-b-design-system` | Specs for IA, onboarding, fees/quotas, console map, public site map, TOTP/sessions, Accounts, owner Platform pages; some superseded by implementation. |
| `docs/ideas/` | 9 | Revenue, agent demand, platform trust, embeds, SDK/protocol, asset classes/agent limits, integration decision, ecosystem adoption, escrow/inactive shops | Historical dated memos with snapshot banners; not current-state specs. `09` Part A is implemented, Part B is not. |
| `docs/reviews/` | 9 | Auth security, money paths, API/code quality, features/frontend, payments wiring, feature inventory, Cloudflare utilisation, live copy/fulfilment, stock-client smoke | Dated snapshots with current-state correction banners; `09` is a live unfunded 402 smoke. |
| `docs/requirements/` | 1 | `00-scope-and-acceptance.md` | Historical R0–R6 scope/acceptance record. |
| `docs/runbooks/` | 1 | `restore.md` | Backup/restore procedure: R2 snapshots, manifest, SHA-256 verify, mandatory dry run. |
| `docs/sandbox-tests/` | 5 | `human-buyer`, `human-seller`, `agent-buyer`, `merchant-agent`, `owner-admin` persona reports | Local sandbox evidence (in-memory seed, dev transports); contains test-only credentials and synthetic tokens — never operational secrets. |
| `docs/strategy/` | 12 | `README.md` index, product purpose, admin gaps, buyer demand/marketing, 30/60/90 plan, reverse job board debate + reference repos, stock-client compatibility, monetization options/evidence/plan, subtle marketing | Dated strategy memos; `README.md` is the index. |

Conventions: historical docs carry dated headers or "Historical snapshot" banners; `scripts/check-citations.mjs` validates `file:line` citations in `docs/ideas`. The full per-file descriptions are in [`docs/FILE_MAP.md`](../../docs/FILE_MAP.md).

## 7. Public assets, SVGs and fonts

Source `public/` has 18 files, served from the site root through the Worker asset bundle:

- `public/robots.txt` — allows all crawlers, explicitly allows AI crawlers, declares `Content-Signal` and the sitemap.
- `public/favicon.ico` — site icon referenced by `index.html`.
- `public/fonts/geist-latin.woff2`, `public/fonts/geist-mono-latin.woff2` — self-hosted Geist/Geist Mono variable subsets; preloaded in `index.html` and declared with `@font-face` in `src/index.css`.
- `public/images/socialfarmer/` — 14 self-contained SVGs for the demo `@socialfarmer` shop: 13 listing cards (Instagram followers/likes/views tiers, including three `*-sample.svg` variants) and `logo.svg` (512×512 sprout mark). Listing cards are 1200×540 with accessible `<title>`/`<desc>`.

The **skills repository** also carries its own SVG artwork under `assets/` (not part of the source 296 count): `architecture.svg`, `banner.svg`, `logo.svg`, `payment-flow.svg` and `skills-map.svg`. Generated prerendered pages and hashed bundles live in `dist/` after `npm run build` and are not published.

## 8. Test suite organization

- **44 self-running test files**, one `tsx` process each, no test runner/framework; each file imports `node:assert/strict` and tracks its own pass count.
- Breakdown: **40** in `src/server/`, **1** in `src/server/payments/ledger.test.ts`, **2** in `src/utils/` (`route.test.ts`, `brand.test.ts`), **1** in `scripts/indexnow.test.ts`.
- `npm test` chains **41** suites. The three not in the default chain are `src/server/agentCredentials.test.ts`, `src/server/apiTraffic.test.ts` and `src/server/ops.test.ts`; run each with `npx tsx <file>`.
- Tests mirror module names and inject their own seams (`setBindings`, `setMailTransport`, `setTurnstileVerifier`, `resetRateLimitersForTests`, `injectClock`, `clearSiteAnalyticsCache`, isolated `market.db`); fetch is stubbed, so suites never hit the network.

| Area | Suites |
| --- | --- |
| Public HTTP integration | `market-api.test.ts` (~7,955 lines: catalog, checkout/confirm, orders, reviews, messages, reports, boosts, files, agent routes, quotas) |
| Commerce and catalog | `market-commerce.test.ts`, `marketplace.test.ts`, `browseRank.test.ts`, `orders-clear.test.ts`, `shop-messages.test.ts`, `shop-reviews.test.ts`, `market-ssr.test.ts` |
| Money and protocol | `settlement.test.ts`, `x402.test.ts`, `protocolExtensions.test.ts`, `boosts.test.ts`, `boostAssets.test.ts`, `boostWatcher.test.ts`, `payments/ledger.test.ts`, `orderWebhooks.test.ts`, `shop-fulfillment.test.ts` |
| Agents and discovery | `mcp.test.ts`, `oauth.test.ts`, `agentCredentials.test.ts`, `agent-traffic.test.ts`, `apiTraffic.test.ts`, `acp.test.ts`, `apiCatalog.test.ts`, `authMd.test.ts`, `markdown.test.ts` |
| Auth and security | `auth.test.ts`, `totp.test.ts`, `rateLimits.test.ts`, `plans.test.ts`, `security-headers.test.ts`, `route-guard.test.ts`, `head.test.ts` |
| Platform and ops | `worker-api.test.ts` (Express vs Worker parity + snapshot rebuild), `ops.test.ts`, `mailer.test.ts`, `inbox.test.ts`, `inbox-thread.test.ts`, `telegram.test.ts`, `siteAnalytics.test.ts`, `deliveryFiles.test.ts` |
| Client/data guards | `src/utils/route.test.ts`, `src/utils/brand.test.ts`, `scripts/indexnow.test.ts` |

Commands: `npm test`, `npm run lint` (`tsc --noEmit`), `npm run build`, `npm run dev` (Vite on :3000), `npm run start` (Node/Express host), `npm run deploy`, `npm run deploy:staging`.

## 9. Files intentionally private or never published

These files are counted in the 296 for completeness (the full map lists them) but must **never** be copied into the skills repository or any derivative:

- `.env` — gitignored local environment file with development settings and secrets. Never print, copy or publish.
- `bun.lock` and `package-lock.json` — generated dependency lockfiles; dependency choices are summarized in `package.json`.
- `dist/` — build/prerender output. `.wrangler/` — local Wrangler state/credentials. `node_modules/` and `.git/` — dependencies and VCS history. `assets/.aistudio/.gitignore` — empty-workspace guard from the original AI Studio setup, not product content.

Never include values for Worker secrets (`TURNSTILE_SECRET`, `CLOUDFLARE_EMAIL_TOKEN`, `CLOUDFLARE_API_TOKEN`, `CLOUDFLARE_ANALYTICS_API_TOKEN`, `X402_OFFER_RECEIPT_JWS_KEY`, `TELEGRAM_BOT_TOKEN`, `TELEGRAM_WEBHOOK_SECRET`, `JUSTANOTHERPANEL_API_KEY`/`JAP_API_KEY`, `INTERNAL_ACTION_SECRET`, `NOWPAYMENTS_API_KEY`, `NOWPAYMENTS_IPN_SECRET`, credential-bearing RPC/facilitator URLs), personal emails, private payout addresses or key material. `wrangler.jsonc` and `wrangler.staging.jsonc` contain non-secret deployment identifiers for x402.website and are reference config, not a generic template. `src/server/owner.ts` contains a fallback platform owner address (overridden by `PLATFORM_ADMIN_EMAIL`), and `docs/sandbox-tests/*.md` mention local sandbox test accounts/passwords and synthetic tokens — test-only, never production credentials.

## 10. Full file-by-file map (all 296 files)

For a 1–2 sentence purpose for **every one of the 296 files** — grouped by directory (root config, docs, audits, design, ideas, reviews, requirements, runbooks, sandbox tests, strategy, public assets and SVGs, scripts, SPA entry, components, data, types, utilities, server modules, worker and tests) — with per-directory counts, top 30 files, staleness notes and private-file guidance, see:

- **[docs/FILE_MAP.md](../../docs/FILE_MAP.md)** — the publishable complete file map (source revision `fb98726`).

That map is the authoritative index for exact paths; this skill is the guided tour and cross-reference table for it.

## 11. Sibling skills

This atlas covers the whole repository. For deeper feature playbooks, read the sibling skills:

- [x402-buyer-marketplace](../x402-buyer-marketplace/SKILL.md) — browsing, search, checkout, order tracking, downloads, receipts, reviews and buyer messaging.
- [x402-seller-studio](../x402-seller-studio/SKILL.md) — opening a shop, profile, payout, listings and services, pins, orders, deliveries and boosts.
- [x402-agent-commerce](../x402-agent-commerce/SKILL.md) — HTTP 402, REST, MCP tools, OAuth, discovery documents, idempotency, webhooks and machine buying.
- [x402-payments-fulfillment](../x402-payments-fulfillment/SKILL.md) — direct USDC and gasless EIP-3009, quotes, ledgers, fees, boosts, R2 delivery and auto-fulfilment.
- [x402-platform-ops](../x402-platform-ops/SKILL.md) — Cloudflare Worker + Durable Object, console/admin, analytics, security, SEO/SSR, staging, tests and deploy.

## 12. Source revision and drift warnings

- **Source revision:** `fb98726` (2026-12-31, "Use four-column card grids from the xl breakpoint on browse"), inspected read-only. No source files were modified for this skill.
- **Snapshot version:** source is `SNAPSHOT_VERSION = 19`; `README.md` and `ARCHITECTURE.md` still say `18` in places. Trust `src/server/snapshot.ts`.
- **MCP tool count:** `src/server/mcp.ts` defines 21 tools; `my_fees` is filtered out while fees are disabled, so 20 are enabled. Older docs still say 17 or 20.
- **Fees:** `PLATFORM_FEES_ENABLED = false` in `src/utils/fees.ts`; fee panels, fee routes and the `my_fees` MCP tool exist but are hidden/disabled. Some design/strategy docs still describe the 1% fee model as active intent.
- **Hand-maintained surfaces:** `mcp.ts`, `openapi.ts`, `llms.txt` generation and `ARCHITECTURE.md` are maintained in parallel; the route list in `apiRouter.ts` is the runtime source of truth.
- **Dated docs:** `docs/audits/*`, `docs/strategy/*`, `docs/sandbox-tests/*`, `docs/reviews/*`, `docs/ideas/*` and `FRONTEND_INTEGRATION_REPORT.md` include pre-fix or historical snapshots; check the consolidated 2026-12-30 report and current code for resolved items.
- **Unused/legacy code:** `src/components/ImageUploader.tsx` and `src/components/ui/ScrollRail.tsx` have no importers in `src/`; `src/data/initialData.ts` retains legacy store/demo arrays beyond `INITIAL_STORE_CONFIG`.
