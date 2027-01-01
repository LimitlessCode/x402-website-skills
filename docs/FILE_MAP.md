# x402.website — Complete File Map (296 files)

Canonical, publishable file-by-file map of the **x402.website** repository at source revision `fb98726`. Every non-generated file in the tree — **296 files**, excluding `node_modules/`, `.git/`, `dist/` and `.wrangler/` — is listed below with a one-to-two-sentence purpose, grouped by directory. The map was produced by inspecting every source, config, doc, script, public and worker file; counts and exports reflect the working tree at `fb98726`.

**Publication note:** this is the public version of the repository research map. Machine-specific paths and live secret values have been removed. A few gitignored, generated or non-product files (for example `.env`, dependency lockfiles and `assets/.aistudio/.gitignore`) are listed for completeness in the counts below but are intentionally **not** published in the skills repository — see §3.

---

## 1. Repository tree summary and counts

Counts are files, not directories. Total **296 files** in the mapped working tree at revision `fb98726`.

| Folder | Files | What lives there |
| --- | ---: | --- |
| `.` (repository root) | 16 | Project docs, build/deploy config, SPA shell, lockfiles, private `.env` |
| `assets/.aistudio/` | 1 | AI Studio empty-directory guard |
| `docs/` | 5 | Top-level operational/product docs (`PAYMENTS`, `ROADMAP`, `EMAIL-SETUP`, `TELEGRAM`, `SHOPPY-PARITY`) |
| `docs/audits/` | 16 | Audits, critiques, GEO/OWASP/route reports, tagline analysis |
| `docs/design/` | 13 | Design specs and proposals for IA, onboarding, fees, console, accounts, platform pages |
| `docs/ideas/` | 9 | Dated product/ecosystem idea memos (historical snapshots) |
| `docs/requirements/` | 1 | R0–R6 scope/acceptance record |
| `docs/reviews/` | 9 | Dated engineering/security/money/feature/Cloudflare reviews |
| `docs/runbooks/` | 1 | Backup restore runbook |
| `docs/sandbox-tests/` | 5 | Five persona sandbox test reports |
| `docs/strategy/` | 12 | Strategy/monetization/marketing research and action plans |
| `public/` | 2 | `robots.txt`, `favicon.ico` |
| `public/fonts/` | 2 | Self-hosted Geist and Geist Mono WOFF2 files |
| `public/images/socialfarmer/` | 14 | Demo seller (`@socialfarmer`) SVG listing images and logo |
| `scripts/` | 9 | Deploy, prerender, IndexNow, mail-token, restore, Telegram setup, citation checker |
| `src/` (root) | 4 | SPA entry (`App.tsx`, `main.tsx`), global CSS, Vite env types |
| `src/components/` | 12 | Shared public shell and page components |
| `src/components/admin/` | 19 | Merchant console panels and platform/owner panels |
| `src/components/admin/platform/` | 4 | Shared owner Platform page primitives |
| `src/components/auth/` | 6 | Sign-up, sign-in, reset, Turnstile and shared auth UI |
| `src/components/marketplace/` | 13 | Public marketplace pages, checkout, orders, reviews, messaging |
| `src/components/ui/` | 2 | Shared `ScrollRail` and `StateCard` primitives |
| `src/data/` | 5 | Guides, policies, example shop, listing templates, initial store/demo data |
| `src/server/` | 96 | Server/commerce/discovery engine (56 production files + 40 tests) |
| `src/server/payments/` | 2 | Metered-payments SQLite ledger + test |
| `src/types/` | 3 | Shared TypeScript domain types |
| `src/utils/` | 14 | Client/shared utilities (routing, meta, API client, theme, fees, etc.; 2 tests) |
| `worker/` | 1 | Cloudflare Worker entry / Durable Object / cron / email handler |
| **Total** | **296** | **252 non-test files + 44 test files** |

Additional breakdown:
- `src/server/` total (including `payments/`): **98 files** = 57 production modules + 41 tests.
- Tests: **44** (`tsx` self-running suites): 40 in `src/server/`, 1 in `src/server/payments/`, 2 in `src/utils/`, 1 in `scripts/`.
- Docs: **71 files** (5 top-level + 16 audits + 13 design + 9 ideas + 1 requirements + 9 reviews + 1 runbook + 5 sandbox + 12 strategy).
- Public assets: **18 files** (2 top-level + 2 fonts + 14 socialfarmer SVGs).

### High-level shape

- React 19 + Vite 6 + Tailwind CSS 4 SPA in `src/`, served as Cloudflare Worker assets from `dist/`.
- One Cloudflare Worker (`worker/index.ts`) routes `/api/*` and machine/discovery paths to a single Durable Object (`ApiCore`) that runs the framework-agnostic API router (`src/server/apiRouter.ts` via `src/server/expressShim.ts`), and everything else to assets with document head rewriting/prerendering.
- The Node dev host (`server.ts` / `vite.config.ts`) mounts the same router under Express at `/api`.
- Settlement is direct USDC on Base to the seller's payout address (verified on-chain), with optional EIP-3009 facilitator flow, x402 v2 wire format, MCP, OAuth client_credentials, hosted R2 delivery files, boosts/credits, messaging, reviews, reports, owner admin, email/Telegram inbox and analytics.

---

## 2. File-by-file map

Descriptions are current to source revision `fb98726`. Where docs or code disagree, the code's current value is stated (see §5 for notable stale-doc points).

### 2.1 Repository root (16)

| File | Purpose |
| --- | --- |
| `.env` | Local, gitignored environment file holding development settings and secrets. **Private; never publish or copy.** Listed here for count completeness only. |
| `.env.example` | Documented template of all env vars: `APP_URL`, Base/Ethereum RPCs, settlement confirmations, `PLATFORM_ADMIN_EMAIL`, Turnstile keys, Cloudflare Email Sending account/token/mail-from, x402 `X402_PAY_TO`/`X402_FACILITATOR_URL`/offer-receipt keys, reserved NOWPayments vars, Telegram bot vars, Cloudflare RUM vars, JustAnotherPanel vars. |
| `.gitignore` | Ignores `node_modules/`, `.wrangler/`, `build/`, `dist/`, `coverage/`, `.DS_Store`, `*.log`, `.env*` except `.env.example`. |
| `ARCHITECTURE.md` | Long-form architecture: runtime shape, state, public/agent/owner/console route tables, money model, identity, reports, demo data, run/check, and what is deliberately not built. |
| `DESIGN.md` | Design system: dark-default/light-paper theme system, semantic tokens, typography, layout, component patterns, page anatomy, historical graphite-era notes, porting/asset notes. |
| `FRONTEND_INTEGRATION_REPORT.md` | Historical 2026-08-15 frontend integration report (old brand `/app/` target); includes a 2026-12-23 "what changed since" header marking it historical. |
| `README.md` | Product overview: marketplace/agent model, discovery URLs, OAuth notes, shape/commands/configuration, payment gateways, data model, automatic JustAnotherPanel fulfilment, security/ops summary. |
| `bun.lock` | Generated Bun dependency lockfile (~949 lines). Build/dependency artifact; intentionally not published. |
| `index.html` | Vite SPA shell: title/description/OG/Twitter meta, JSON-LD `Organization`/`WebSite`, theme pre-paint inline script, Google site verification meta, font preload, `#root`, module entry `/src/main.tsx`. |
| `package-lock.json` | Generated npm dependency lockfile. Intentionally not published. |
| `package.json` | npm scripts (`dev`, `build`, `start`, `preview`, `clean`, `lint`, `test` running 44 suites, `indexnow`, `mail:token`, `telegram:setup`, `deploy`, `deploy:staging`) and dependencies (React 19, Vite 6, Tailwind 4, Express, react-markdown, recharts, lucide-react, qrcode.react, canvas-confetti, motion, dotenv). |
| `server.ts` | Node/Express host for local `npm start`: mounts the shared API router at `/api`, serves discovery documents and pretty paths (`/llms.txt`, `/sitemap.xml`, `/feed.xml`, `/auth.md`, `/openapi.json`, `.well-known/*`, `did.json`), serves `dist/` static assets and SPA fallback. |
| `tsconfig.json` | TypeScript config: ES2022, bundler resolution, React JSX, `@/*` path alias, noEmit. |
| `vite.config.ts` | Vite build/dev config: React + Tailwind plugins, `base: '/'`, Express dev API middleware mounting the shared router and discovery docs, dev origin hint (`PUBLIC_ORIGIN`), manual vendor chunk splitting. |
| `wrangler.jsonc` | Production Cloudflare Worker config: `x402-shop`, assets `./dist`, `run_worker_first`, `API_CORE` Durable Object (`SqliteLedgerStore` capability), `EMAIL` sender binding, `DELIVERY_FILES` R2 bucket, every-minute cron, public vars (NODE_ENV, seed flags, Turnstile site key, mail from, JAP handle, Telegram owner ID, account ID, RUM site tag), routes for `x402.website` and `www`. |
| `wrangler.staging.jsonc` | Staging Worker config (`x402-shop-staging`, `workers_dev: true`, own Durable Object, `STAGING_SEED_DEMO=1`, `STAGING_DEMO_INACTIVE=1`, staging mail from name). |

### 2.2 `assets/.aistudio/` (1)

| File | Purpose |
| --- | --- |
| `assets/.aistudio/.gitignore` | Contains `*`; keeps the otherwise-empty `.aistudio` directory out of git. Placeholder from the earlier AI Studio workspace, not product code. |

### 2.3 `docs/` top level (5)

| File | Purpose |
| --- | --- |
| `docs/EMAIL-SETUP.md` | Checklist for turning on Cloudflare Email Sending + Email Routing: requirements/current state, steps, transport behavior, limits, email preferences. |
| `docs/PAYMENTS.md` | Money rails and settings: direct Base USDC, gasless EIP-3009 facilitator, metered `/api`, fee/boost paths, deployed state, operator steps, five-minute verification, troubleshooting; names authoritative source modules. |
| `docs/ROADMAP.md` | Competitive platform roadmap dated 2026-12-26: executive verdict, live baseline, four knowledge quadrants, gap priorities, non-goals, phased plan (Phase 0–2), stop-list/definition of done. |
| `docs/SHOPPY-PARITY.md` | Contract record for the Shoppy-parity marketplace build: data model, commerce core, HTTP contract, frontend, design pass, checks, plus dated deltas (snapshot history, boosts, credits, `/new`, etc.). |
| `docs/TELEGRAM.md` | Owner-only Telegram analytics bot documentation: webhook endpoint, commands/menus, data sources, security model, one-time setup, verification. |

### 2.4 `docs/audits/` (16)

| File | Purpose |
| --- | --- |
| `docs/audits/10-audit-buyer-platform.md` | Lens 3 audit (2026-12-27) of buyer journey, owner platform desk and machine surfaces: scope, what is good, ranked lacking subsections, deep-dive briefs. |
| `docs/audits/10-audit-public.md` | Lens 1 audit (2026-12-27) of public acquisition/content: landing, auth, directory/shop/listing, guides/docs/legal, SEO/meta, live probes and ranked gaps. |
| `docs/audits/10-audit-seller.md` | Lens 2 audit (2026-12-27) of seller onboarding and merchant console: flow walk, what works, ranked UX/functional/content gaps. |
| `docs/audits/10-task-force-brief.md` | Brief for the three-lens website task force: mission, current state/fees-off context, route inventory, three audit lenses, reporting format and prioritisation rule. |
| `docs/audits/10-task-force-report.md` | Synthesis priority map: executive ranked answer, solid areas, quick wins vs deep dives, agent-ready deep-dive briefs A–E, legal/owner notes. |
| `docs/audits/11-deferred-legal-and-owner-decisions.md` | Parked startup-phase legal/owner decisions: operator identity, counsel review, AML/FINTRAC accuracy, privacy disclosure, review credential design, payer address visibility, fee/Pro postponement. |
| `docs/audits/design-critique-console.md` | Design critique of signed-in console, overview, auth and console primitives: verdict and prioritized visual/accessibility fixes. |
| `docs/audits/design-critique-marketplace.md` | Design critique of marketplace pages (`/shops`, `/@handle`, `/new`, order/listing pages): density, repeated chrome, hierarchy fixes. |
| `docs/audits/design-critique-public.md` | Design critique of public surface (landing, shell, docs/guides/legal): layout bugs, theme pill overlap, prose measure, header consistency. |
| `docs/audits/full-ux-architecture-marketing-report.md` | 2026-12-30 consolidated report: sandbox methodology, five persona results, fixes shipped/verified, remaining open items, marketing and platform route-forward summaries. |
| `docs/audits/geo-analysis-2026-12-28.md` | GEO/SEO audit of 70 live sitemap URLs + crawler access; measured findings, optimizations implemented (head/H1/meta/JSON-LD/`/new`), post-deploy checks and ongoing checks. |
| `docs/audits/owasp-api-top10-2026-12-31.md` | OWASP API Security Top 10 (2023) red-team audit table with fixes/residual risks, fixes landed by file, and verification commands. |
| `docs/audits/route-report-marketing.md` | Marketing route report (2026-12-30): measured live liquidity, ranked channel bets B1–B7, rejects, instrumentation gaps, 30/60/90 plan. |
| `docs/audits/route-report-platform.md` | Platform architecture/product analysis after sandbox testing (2026-12-30): four bets, FIXED/OPEN gap register, P0/P1/P2 roadmap, scaling/sequence plan. |
| `docs/audits/tagline-audit.md` | Audit of retired "Human-made · robot-buyable"/"Sell your work to robots" positioning across living/docs surfaces, with placement table, priorities and tests that break. |
| `docs/audits/tagline-options.md` | Copy strategy memo for retiring the old tagline: why it fails, 10 candidate taglines, recommendation, guardrails, claims/rails honesty. |

### 2.5 `docs/design/` (13)

| File | Purpose |
| --- | --- |
| `docs/design/01-information-architecture.md` | Information-architecture spec for the basics-only site: ground truth, job of each surface, console nav after cuts, fee/plan visibility, hidden-until-relevant areas. |
| `docs/design/02-onboarding-and-empty-states.md` | Signup walkthrough and empty-state spec: ground truth, signup contract/copy, optional walkthrough, honest empty states, removing demo rows from production. |
| `docs/design/03-fees-quotas-and-architecture.md` | Design for the 1% fee receivable, quotas/paid upgrades, what "settled" means for USDC, ledger invariants, and DO startup without demo data (historical design). |
| `docs/design/04-console-map.md` | Console map spec: which tab owns which job, nav map, payout queue as its own tab, state/layout details. |
| `docs/design/05-public-site-map.md` | Public site map spec: every public route, the four prose sets (`/docs`, `/guides`, `/legal`, landing), nav, 404, canonical placement rules. |
| `docs/design/06-totp-sessions-and-settings.md` | Binding contract for TOTP 2FA, account/session state, endpoints (sign-in with 2FA, enrolment, sessions) and settings. |
| `docs/design/07-accounts-redesign-ux.md` | Proposal for owner Accounts page: critique of current page, jobs-to-be-done/IA, ideal layout, interaction detail. |
| `docs/design/08-accounts-data-indicators.md` | Data and indicator spec for Accounts: visible vs masked fields, proposed `GET /v2/admin/accounts` shape, chip/dot system, attention model, prioritized additions. |
| `docs/design/09-accounts-redesign-ideal.md` | Red-team synthesis of 07/08: comparisons, resolutions, final ideal Accounts page spec/wireframe/data rules. |
| `docs/design/10-platform-pages-refresh-brief.md` | Brief for the owner-only Platform pages visual refresh: scope, current look, goals, hard constraints, open questions for swarm. |
| `docs/design/10-platform-refresh-spec.md` | Final implementation spec for Platform pages: fixed design decisions, frame/header, type scale, controls, toolbar, states, motion/focus, responsive/tokens. |
| `docs/design/10-proposal-a-page-ux.md` | Proposal A (product/UX): one desk/one sheet/control language for the six owner Platform pages and console frame. |
| `docs/design/10-proposal-b-design-system.md` | Proposal B (design systems): shared visual system and primitives for Platform panels (page frame, summary strip, sections, toolbar, controls). |

### 2.6 `docs/ideas/` (9)

All files here are historical/deliberated memos; most carry a dated "Historical snapshot" banner at the top. They are useful for reasoning/design intent but must not be read as current-state specs.

| File | Purpose |
| --- | --- |
| `docs/ideas/01-merchant-revenue.md` | Ranked merchant-revenue ideas: open quote leads, bulk listing paste, per-listing analytics, repeat buyers, review replies, shop export, monthly letter, shop-level proof. |
| `docs/ideas/02-agent-demand.md` | Agent-demand ideas: `/.well-known/x402.json` + `llms.txt`, standard 402 body, cursor catalog, retry-safe idempotency, multi-line orders, sold-out alternatives, buyer webhooks, signed offline receipts. |
| `docs/ideas/03-platform-trust.md` | Platform-trust ideas: sales ledger, verified-transfer uniqueness, fee statements, tx-backed refunds, order persistence beyond shop deletion, buyer receipt, computed trust signals, operator freeze/report. |
| `docs/ideas/04-integration-embeds.md` | Embed integration analysis: plain link vs form vs buy-button popup vs iframe, listing id sourcing, embed guardrails, shipment order. |
| `docs/ideas/05-integration-sdk-and-protocol.md` | Integration-surface memo: client SDK (`@x402/market`), hand-written OpenAPI, settlement polling, MCP, discovery docs, maintenance costs. |
| `docs/ideas/06-asset-classes-and-agent-limits.md` | Five asset classes on one rail (API access, serials, manual services, subscriptions) and agent guardrails (caps, truthful accepts, per-key ceilings, audit trail), with work order. |
| `docs/ideas/07-integration-decision.md` | Decision memo synthesizing ideas 04–06: 30-day build list, disagreements, shared assumptions, what is deferred, money arithmetic. |
| `docs/ideas/08-ecosystem-adoption.md` | Ecosystem-adoption plan: survey-derived ADOPT/REJECT shortlist, 30/60/90 plan, unique tools, architecture changes, top risks, GO conditions. |
| `docs/ideas/09-escrow-and-inactive-shops.md` | Planned (not implemented) decision plan for an inactive-shop 72-hour rule and optional non-custodial escrow: rules, API projection, options comparison, MVP/implementation checklist. |

### 2.7 `docs/requirements/` (1)

| File | Purpose |
| --- | --- |
| `docs/requirements/00-scope-and-acceptance.md` | Historical requirement/acceptance record (2026-12-12): scope decision, workspace truth, R0–R6 requirements with commands/pass conditions, landing evidence and documented deviations. |

### 2.8 `docs/reviews/` (9)

Dated review snapshots. Most include a "Historical snapshot" banner and a "Current-state correction" note; treat current code as authoritative.

| File | Purpose |
| --- | --- |
| `docs/reviews/01-auth-security.md` | Review of auth, sessions, TOTP, OAuth and secrets: what works, SEV-1/2/3 findings (OAuth token snapshot flood, plaintext credentials, TOTP lockout, registration timing, etc.). |
| `docs/reviews/02-money-paths.md` | Review of payment/settlement/fee/payout arithmetic and evidence: settlement race, refund reversal, attested sales, payout edge cases, receipt persistence, price rounding. |
| `docs/reviews/03-api-and-code-quality.md` | Review of API surface/code quality: router discipline, snapshot budget, validation, MCP caps, unmetered routes, fee durability, body limits, GET mutations. |
| `docs/reviews/04-features-and-frontend.md` | Review of what the site claims vs browser/Worker behavior: review abuse, asset fallthrough, CSP/theme script, missing shell, duplicate llms.txt, key revocation, session expiry. |
| `docs/reviews/05-payments-wiring.md` | Historical memo on the removed NOWPayments invoice/deposit/payout wiring, what was found/changed/verified, and remaining work. |
| `docs/reviews/06-feature-inventory.md` | User-facing feature inventory: public surfaces, human buyer flow, seller flow/console tabs, account security, agent surfaces, money rails, etc. |
| `docs/reviews/07-cloudflare-utilisation.md` | Cloudflare utilisation review: what is used vs under-used (caching, DO/SQLite, rate limits, counters, cron, deploy), ordered by cost. |
| `docs/reviews/08-live-copy-and-fulfilment-audit.md` | Live-copy and order-fulfilment audit: stale copy after rail removal, service-order fulfilment gaps, listing snapshot, notifications, refunds, file delivery, reviews abuse. |
| `docs/reviews/09-stock-client-smoke.md` | Smoke test of an unmodified stock `@x402/fetch` client against the metered `/api` with an empty wallet; observed behavior and what it doesn't prove. |

### 2.9 `docs/runbooks/` (1)

| File | Purpose |
| --- | --- |
| `docs/runbooks/restore.md` | Backup/restore runbook: how the minute cron creates R2 snapshot backups + manifest, how to fetch and verify SHA-256, mandatory dry run, dangerous restore, retention notes. |

### 2.10 `docs/sandbox-tests/` (5)

Local sandbox evidence gathered from the Vite dev server with an in-memory seed and dev settlement/mail transports; no production state was touched. These reports mention local sandbox test account/password details and synthetic order tokens — test-only, never production credentials.

| File | Purpose |
| --- | --- |
| `docs/sandbox-tests/agent-buyer.md` | Agent-buyer sandbox report: discovery docs, anonymous/keyed checkout+confirm for every delivery kind, replay/idempotency, MCP tools, OAuth, error/edge cases, findings and top recommendations. |
| `docs/sandbox-tests/human-buyer.md` | Human-buyer sandbox report: browse/search/rails, guest checkout desktop+mobile, order page, messages/chat/block, refund request, reviews, report modal, findings/recommendations. |
| `docs/sandbox-tests/human-seller.md` | Human-seller sandbox report: signup/login, handle/payout, listing lifecycle/drafts/visibility, keys, orders fulfil/refund, inbox, boosts, console tabs/mobile, findings. |
| `docs/sandbox-tests/merchant-agent.md` | Merchant-agent sandbox report: seller REST + MCP tools, OAuth scope narrowing/revocation, header variants, quota, fulfilment/refunds/declines/requotes, messaging/idempotency, findings. |
| `docs/sandbox-tests/owner-admin.md` | Owner-admin sandbox report: owner console UI, Overview charts/modals, funnel/insights APIs, accounts/moderation/reports/refunds/audit/settings, findings/recommendations. |

### 2.11 `docs/strategy/` (12)

| File | Purpose |
| --- | --- |
| `docs/strategy/README.md` | Strategy directory index and direct answers: product purpose, goal fit, admin gaps, improvement priorities, focus areas, buyer-demand marketing. |
| `docs/strategy/01-product-purpose-and-goal-fit.md` | Product purpose and goal-alignment memo: mission, wedge, intended users, shipped core flows, business model, explicit non-goals, confidence/evidence basis. |
| `docs/strategy/02-platform-admin-gaps-and-improvements.md` | Platform-administration audit: admin architecture/ground truth, area-by-area gap analysis and scorecard, operator-grade improvement plan. |
| `docs/strategy/03-buyer-demand-and-marketing-playbook.md` | Buyer-demand/marketing playbook: ranked ICPs, buyer-intent categories, competitive positioning, 15 listing ideas + campaign, anchor sellers, quality checklist/trust proof. |
| `docs/strategy/04-prioritized-action-plan.md` | Unified 30/60/90 action plan: operating rule, decision gates, marketing workstream, product/buyer conversion workstream. |
| `docs/strategy/05-reverse-job-board-debate.md` | Decision memo debating whether x402.website should pivot/expand toward a reverse job board: definition, evidence, steelman FOR/AGAINST, decision matrix. |
| `docs/strategy/06-reverse-job-board-reference-repos.md` | Survey of open-source reference repos for reverse job boards/talent directories: summary table, direct analogues, job boards/marketplaces/CRMs, takeaways. |
| `docs/strategy/07-stock-client-compatibility-playbook.md` | Stock x402 client compatibility plan/status: current wiring, gaps vs stock clients, test matrix, compatibility lab, P0/P1/P2 changes before claiming compatibility. |
| `docs/strategy/08-monetization-options.md` | Monetization/pricing evaluation: baseline assumptions, method-by-method verdicts (boosts, Pro, paid services, data/API, sponsorships), ranked recommendation. |
| `docs/strategy/09-subtle-marketing.md` | Subtle marketing/growth plan: thesis, verified vs assumed baseline, copy/placement principles, channel playbook, priorities. |
| `docs/strategy/10-monetization-evidence.md` | Monetization evidence baseline: live supply re-measurement, demand/traffic gaps, measurement requirements, benchmark sanity check, WTP hypotheses, test plan. |
| `docs/strategy/11-monetization-and-subtle-marketing-plan.md` | Synthesis monetization + subtle marketing plan: recommendation, baseline/measurement, KPI thresholds, ranked offer ladder, sequence. |

### 2.12 `public/` (18)

#### `public/` top level (2)

| File | Purpose |
| --- | --- |
| `public/favicon.ico` | Site favicon served at `/favicon.ico` and referenced from `index.html`. |
| `public/robots.txt` | Crawl policy: allows all, explicit `Allow: /` for AI crawlers (GPTBot, OAI-SearchBot, ChatGPT-User, PerplexityBot, ClaudeBot, Claude-SearchBot, Google-Extended, Applebot-Extended, CCBot), `Content-Signal: ai-train=no, search=yes, ai-input=yes`, Sitemap link. |

#### `public/fonts/` (2)

| File | Purpose |
| --- | --- |
| `public/fonts/geist-latin.woff2` | Self-hosted Geist variable font (Latin subset) for UI/display headings; preloaded in `index.html`. |
| `public/fonts/geist-mono-latin.woff2` | Self-hosted Geist Mono variable font (Latin subset) for labels, metadata and code. |

#### `public/images/socialfarmer/` (14)

Demo listing artwork for the `@socialfarmer` shop (also the JustAnotherPanel integrated shop). All are self-contained 1200×540 SVGs with accessible `<title>`/`<desc>`; `logo.svg` is 512×512.

| File | Purpose |
| --- | --- |
| `public/images/socialfarmer/10-followers-sample.svg` | Sample listing card image: "Sample: 10 Instagram Followers". |
| `public/images/socialfarmer/100-followers.svg` | Listing card image: "100 Instagram Followers". |
| `public/images/socialfarmer/100-likes.svg` | Listing card image: "100 Instagram Likes". |
| `public/images/socialfarmer/100-views-sample.svg` | Sample listing card image: "Sample: 100 Instagram Views". |
| `public/images/socialfarmer/1000-followers.svg` | Listing card image: "1,000 Instagram Followers". |
| `public/images/socialfarmer/1000-likes.svg` | Listing card image: "1,000 Instagram Likes". |
| `public/images/socialfarmer/1000-views.svg` | Listing card image: "1,000 Instagram Views". |
| `public/images/socialfarmer/10000-views.svg` | Listing card image: "10,000 Instagram Views". |
| `public/images/socialfarmer/50-likes.svg` | Listing card image: "50 Instagram Likes". |
| `public/images/socialfarmer/50-likes-sample.svg` | Sample listing card image: "Sample: 50 Instagram Likes". |
| `public/images/socialfarmer/500-followers.svg` | Listing card image: "500 Instagram Followers". |
| `public/images/socialfarmer/500-likes.svg` | Listing card image: "500 Instagram Likes". |
| `public/images/socialfarmer/5000-views.svg` | Listing card image: "5,000 Instagram Views". |
| `public/images/socialfarmer/logo.svg` | SocialFarmer logo mark: sprout in violet on an ink tile. |

### 2.13 `scripts/` (9)

| File | Purpose |
| --- | --- |
| `scripts/check-citations.mjs` | CLI checker for docs/ideas: verifies every `src\|worker\|scripts\|public/...:line` citation names a real file and line. |
| `scripts/deploy.sh` | Production deploy script: checks wrangler OAuth session, unsets `CLOUDFLARE_API_TOKEN` unless `DEPLOY_WITH_API_TOKEN=1`, runs `npm run build`, then `wrangler deploy` with args (e.g. `--dry-run`). |
| `scripts/deploy-staging.sh` | Staging deploy script: checks wrangler session, builds, then `wrangler deploy -c wrangler.staging.jsonc`. |
| `scripts/indexnow.test.ts` | Self-running unit test for IndexNow helper: sitemap `<loc>` parsing/unescaping, same-origin normalization/dedupe, payload shape. |
| `scripts/indexnow.ts` | CLI/helper: fetches sitemap, normalizes x402.website URLs, builds IndexNow payload with `INDEXNOW_KEY`, submits to IndexNow (or prints with `--dry-run`). |
| `scripts/prerender.tsx` | Post-`vite build` prerender: renders landing, docs, `/new` fallback, guides index/9 guides, legal index/6 policies to static HTML with JSON-LD into `dist/` (uses `pageMetaFor`, `applyDocumentHead`). |
| `scripts/refresh-mail-token.sh` | Local dev helper: borrows wrangler OAuth access token into `.env` as `CLOUDFLARE_EMAIL_TOKEN` (chmod 600), checks `wrangler email sending list` for x402.website. |
| `scripts/restore-backup.ts` | CLI wrapper for `restoreDryRun`: validates a snapshot JSON file, prints ok/bytes/version/savedAt/sections/errors, exits non-zero on failure. |
| `scripts/telegram-setup.ts` | One-time Telegram bot setup: validates token/secret/URL/owner id, redacts secrets in output, calls Telegram API to set webhook/commands (or delete with `--delete`). |

### 2.14 `src/` root (4)

| File | Purpose |
| --- | --- |
| `src/App.tsx` | Root React component: restores saved session, fetches public store config and merchant keys, chooses page by route, manages auth/console gating, applies per-route head/meta + JSON-LD (using shared `pageMetaFor`, `marketSsr`), hosts legal/report modals, signup handle intent, notification/analytics wiring for pages. |
| `src/index.css` | Tailwind v4 import, self-hosted @font-face declarations, dark `@theme` and light `html[data-theme='light']` palettes, semantic utility classes, `.stmt-*` statement contract, `.pf-*`/`.seg` platform classes, readability/accessibility and motion rules. |
| `src/main.tsx` | React entry: mounts `<App />` in `StrictMode` into `#root`, imports `index.css`. |
| `src/vite-env.d.ts` | Vite client type reference (`/// <reference types="vite/client" />`). |

### 2.15 `src/components/` (12)

| File | Purpose |
| --- | --- |
| `src/components/DocsPage.tsx` | `/docs` reference page (12 sections: what this is, buying, settlement, browse/promotion, selling, private shops, plans/limits, ledger, API, orders, status codes, agents/crawlers) with TOC, code samples, report link and `DOCS_UPDATED` metadata. |
| `src/components/Footer.tsx` | Global footer: discover links (login/signup, how it works, guides, docs, shops, FAQ), platform/marketplace links, support/legal policy links, report trigger, theme switch, direct-settlement note. |
| `src/components/GuidePages.tsx` | `/guides` index and `/guides/:slug` article renderers from `src/data/guides.ts`; static-safe so prerender and browser output match. |
| `src/components/ImageUploader.tsx` | Image URL/upload/preset picker component with previews; **currently not imported anywhere** (legacy helper kept in tree). |
| `src/components/LandingPage.tsx` | Signed-out home page: hero, live handle availability checker, example shop (`EXAMPLE_SHOP`), new-listings preview, live shops rail, featured listings, "how it works", FAQ (same data drives `FAQPage` JSON-LD), seller/buyer CTAs. |
| `src/components/LegalPageModal.tsx` | Accessible modal for platform policies and FAQ: renders policy markdown from `src/data/policies.ts` (or `config.pages.faqContent` for FAQ), with link to standalone `/legal/:slug` page. |
| `src/components/MarkdownRenderer.tsx` | Styled `react-markdown` + `remark-gfm` renderer used for policies, guides/legal content and listing descriptions, with safe link handling and paper/ink typography. |
| `src/components/Navbar.tsx` | Global header/nav: brand, Shops/New/Guides/Docs links, account menu (console tabs, API keys, fees, owner Platform entries, sign out), notification bell (`GET /api/auth/notifications`), mobile menu, active-section state. |
| `src/components/NotFoundPage.tsx` | Browser 404 body shown for missing routes/slugs/shops/listings (Worker already returns 404 + noindex). |
| `src/components/PolicyPages.tsx` | `/legal` index and `/legal/:slug` pages rendered from `POLICIES`; strips duplicated H1 and demotes `###` to H2 for proper heading hierarchy and prerendering. |
| `src/components/ReportModal.tsx` | Public report dialog for a shop/listing (preset target, reason/description/URL, reporter email optional): submits to `POST /api/v2/market/reports` and reports truthful operator-notification result. |
| `src/components/ThemeSwitch.tsx` | Footer pill button toggling dark/light via `useTheme`/`toggleTheme`, with `aria-pressed` and icon/label describing the action. |

### 2.16 `src/components/admin/` (19)

| File | Purpose |
| --- | --- |
| `src/components/admin/AdminAccountsPanel.tsx` | Owner account register: search/filter/sort, expandable account detail, CSV export, audit trail, key revoke, shop suspend/restore, read-mostly masked view. |
| `src/components/admin/AdminDashboard.tsx` | Signed-in console shell/deep-linkable tabs: merchant tabs (`shop`, `products`, `orders`, `messages`, `fees` hidden, `agents`, `settings`), owner tabs (`overview`, `ledger` hidden, `inbox`, `accounts`, `refunds`, `reports`), tab rail, identity strip, owner "view as merchant" switch. |
| `src/components/admin/AgentApiTab.tsx` | API keys tab: create/revoke/show keys, scopes/permissions, key caps, last-used/traffic display and `AgentTrafficChart`. |
| `src/components/admin/AgentKeyNotice.tsx` | Shared seller-panel state when no usable API key: loading skeleton vs error+retry vs false blocker, links to API keys tab. |
| `src/components/admin/AgentTrafficChart.tsx` | Owner/key traffic line chart: hourly/daily buckets, requests and errors, refresh, empty/error states. |
| `src/components/admin/BoostShopPanel.tsx` | Boost & prepaid promotion credit UI (used inside My store): tier/pack cards, exact micro-USDC quotes, accepted assets, pay/confirm/poll/manual tx fallback. |
| `src/components/admin/FeeLedgerPanel.tsx` | Owner fee book (hidden while `PLATFORM_FEES_ENABLED=false`): per-shop fee receivable statements and recording fee payments received (bookkeeping only). |
| `src/components/admin/FeesPanel.tsx` | Merchant fee statement tab (hidden while fees disabled): what shop owes, paid history, where to pay; read-only for merchant. |
| `src/components/admin/InboxPanel.tsx` | Owner support mailbox: list/read messages, threads, reply form (sends mail), mark read, delete, sent-copy handling. |
| `src/components/admin/MessagesPanel.tsx` | Seller shop-message inbox tab: thread list, read/reply/block, unread handling, link to buyer thread. |
| `src/components/admin/MyShopPanel.tsx` | Largest merchant panel: claim/edit handle, profile/avatar/display name/bio/website/location, directory/search visibility, payout address, listing create/edit (drafts/publish, templates, serials, request fields, hosted file), listing rows, orders summary, boost section embedding `BoostShopPanel`. |
| `src/components/admin/OrdersPanel.tsx` | Seller orders tab: order list/filter, buyer-provided brief, deliver/fulfil (text/note/file), resend, refund recording/decline refund request, requote/renew, clear unpaid quote, order chat and block, polling. |
| `src/components/admin/OverviewCharts.tsx` | Hand-drawn SVG charts + types for owner Overview insights: series bucketing, labels, legends, tooltip bands, accessible labels. |
| `src/components/admin/OverviewModals.tsx` | Modal shell + drill-down modals for Overview: orders, money, API, listings with tables and state chips. |
| `src/components/admin/OverviewPanel.tsx` | Owner Overview tab: live funnel + insights readouts (visitors, accounts, shops, listings, orders, money, activity charts, boosts, files) with time windows, loading/error/empty states and drill links. |
| `src/components/admin/ProductsPanel.tsx` | Dedicated product/listing catalog editor: kind filters, create/edit form, save draft/publish/unpublish, hosted file upload/delete, serial keys, request fields, plan quota, per-product stats. |
| `src/components/admin/RefundsPanel.tsx` | Owner refund-request queue: read-only list with status, buyer/seller info, operator note, best-effort seller nudge; no approve/decline money action. |
| `src/components/admin/ReportsTab.tsx` | Owner reports tab: report list/filter/status, resolution, internal note, listing takedown/restore, shop suspend/restore, unsafe URL treatment. |
| `src/components/admin/SettingsPanel.tsx` | Settings tab visible to signed-in users: owner-only money facts/deployment facts, account email/password change, TOTP 2FA setup QR/recovery codes, active sessions/revoke others, email announcement preference. |

### 2.17 `src/components/admin/platform/` (4)

| File | Purpose |
| --- | --- |
| `src/components/admin/platform/index.ts` | Barrel exporting shared owner Platform primitives (`PlatformPage`, `PlatformStrip`, `PlatformSection`, `SegmentedControl`, `RefreshButton`, `PlatformToolbar`, chips/notices/empty/denied/loading/skeleton). |
| `src/components/admin/platform/PlatformControls.tsx` | Shared controls: `SegmentedControl`, `RefreshButton`, `PlatformToolbar`. |
| `src/components/admin/platform/PlatformPage.tsx` | Shared Platform page frame: `PlatformPage`, `PlatformStrip`, `PlatformSection`, `ConsolePanelHeader` (one sheet/header scale/strip/ruled sections). |
| `src/components/admin/platform/PlatformStates.tsx` | Shared state primitives: `StateChip`, `PlatformNotice`, `PlatformEmpty`, `PlatformDenied`, `Skeleton`, `PlatformLoading`. |

### 2.18 `src/components/auth/` (6)

| File | Purpose |
| --- | --- |
| `src/components/auth/AuthCard.tsx` | Auth container switching between signup and sign-in; supports split layout, handle intent, compact mode, on-mode-change. |
| `src/components/auth/AuthNotice.tsx` | Shared auth form notice (tones), cooldown notice, and shared field/button class constants used across the three auth flows. |
| `src/components/auth/ResetPasswordFlow.tsx` | Forgot/reset password flow: request email code with Turnstile/cooldown, verify OTP, set new password, notices and retry. |
| `src/components/auth/SignInForm.tsx` | Sign-in form: email/password, Turnstile reset on failure, enumeration-safe errors, optional 2FA ticket/recovery-code step, continue into console. |
| `src/components/auth/SignUpFlow.tsx` | Two-step signup (`email` → `verify`): email/password + Turnstile, 6-digit OTP verify with autofocus/paste/resend/cooldown, handle intent sanitization (`sanitizeHandleIntent`), done step. |
| `src/components/auth/TurnstileWidget.tsx` | Explicit Cloudflare Turnstile widget loader wrapper: theme-aware re-render, error/expiry callbacks, retry/compact sizing. |

### 2.19 `src/components/marketplace/` (13)

| File | Purpose |
| --- | --- |
| `src/components/marketplace/BuyerMessagePage.tsx` | `/messages/:token` public buyer thread: read messages, reply, block/unblock, error/not-found states; token is the only credential. |
| `src/components/marketplace/CopyButton.tsx` | House-style copy-to-clipboard button with honest fallback label. |
| `src/components/marketplace/ListingDetailPage.tsx` | `/:@handle/:listingId` listing page: listing info, kind/delivery details, request-field buyer inputs, human checkout dialog (quote, payment instructions/QR, tx hash confirm), owner/checkout states, reviews, shop message, report. |
| `src/components/marketplace/MarketOrderPage.tsx` | `/order/:token` buyer order page: status timeline, payment instructions/QR + tx confirmation, hosted file download/expiry/revocation, refund request, order chat, listing/shop review forms, block/report, "keep this link" warning. |
| `src/components/marketplace/MessageShopForm.tsx` | Modal form to start a shop message thread (optional listing id, name/email/body), submits and navigates to buyer thread. |
| `src/components/marketplace/NewListingsPage.tsx` | `/new` live newest-listings feed: polls `GET /api/v2/market/catalog?limit=24` every ~8s while visible, filters/empty/error states; also exports `NewListingsPreview` for landing. |
| `src/components/marketplace/OrderChat.tsx` | Buyer-side order chat: polls `/api/v2/market/order/:token/messages`, send message, block, report; token-only auth. |
| `src/components/marketplace/PaymentProof.tsx` | Tx-hash input/validation helpers (`MIN_TX_REF_LENGTH`, `txHashProblem`, `TxHashField`) used in checkout/confirm UIs. |
| `src/components/marketplace/ReviewSection.tsx` | Listing reviews: summary line, review list, review form gated on a delivered order token. |
| `src/components/marketplace/ShopDirectoryPage.tsx` | `/shops` directory/browse page: search + kind/shop filters, featured rails, ranked sections, inactive shops section, cards, loading/error/empty/no-match states, signed-out CTA and owner dashboard link. |
| `src/components/marketplace/ShopPage.tsx` | `/@handle` shop page: profile header (owner inline edit for name/bio/website/location/avatar), listings grid, pinned ordering, copy link, message shop, report, vendor reviews, empty/unavailable states. |
| `src/components/marketplace/useCountdown.ts` | Hook ticking seconds remaining until an ISO deadline (`-1` if unparsable) plus `formatClock`. |
| `src/components/marketplace/VendorReviews.tsx` | Shop-level vendor reviews: summary/list and review form gated on an order token proving a paid/delivered order from that shop. |

### 2.20 `src/components/ui/` (2)

| File | Purpose |
| --- | --- |
| `src/components/ui/ScrollRail.tsx` | Horizontal scroll rail with arrow controls, snap/overflow state, responsive layout; not currently imported by any page. |
| `src/components/ui/StateCard.tsx` | Centred terminal page-state panel (not-found/error) with optional actions, used by market order/message/shop pages. |

### 2.21 `src/data/` (5)

| File | Purpose |
| --- | --- |
| `src/data/exampleShop.ts` | Clearly-labelled example shop and four example listings shown on the landing page before real supply exists (not live data). |
| `src/data/guides.ts` | All guide content as typed block data: 9 guides (`x402-explained`, `sell-an-api-for-usdc`, `x402-facilitators`, `x402-vs-stripe-mpp`, `sell-to-ai-agents-marketplaces`, `cost-of-a-two-cent-call`, `accept-usdc-for-an-api`, `x402-refunds`, `promote-your-shop`) with slug/title/description/SEO/date metadata and `guideBySlug`; claims are checked against code. |
| `src/data/initialData.ts` | Initial/legacy store config and demo arrays (`INITIAL_STORE_CONFIG` built from `BRAND`, products, agent keys, orders, tax settings, network hub config) consumed by `StoreDatabase` and `App` initial state. |
| `src/data/listingTemplates.ts` | Four editable starter listing templates (service brief, digital file, API key/licence, fixed answer) with field defaults for the console listing editor. |
| `src/data/policies.ts` | Six platform policies (`payments`, `aml`, `terms`, `privacy`, `refunds`, `fees`) as markdown with metadata, plus `POLICY_OPERATOR`, `POLICY_UPDATED`, `POLICY_NOTES` (open legal placeholders) and `policyBySlug`; settlement/no-fee statements match the code. |

### 2.22 `src/server/` (96 direct files; 56 production + 40 tests) and `src/server/payments/` (2)

#### Production modules (56 + 1 in `payments/`)

| File | Purpose |
| --- | --- |
| `src/server/acp.ts` | ACP (Agentic Commerce Protocol) discovery document served at `/.well-known/acp.json` (`ACP_VERSION 2026-04-17`, capabilities, API base, transports) with GET/HEAD response builder. |
| `src/server/adminAudit.ts` | Bounded append-only `AdminAudit` store of owner actions (actor, metadata, before/after stubs) in the snapshot; `auditDb`. |
| `src/server/agentCredentials.ts` | Shared credential resolution for REST agent API + MCP: extracts `X-Agent-Key`/`X-API-Key`/Bearer, resolves live agent keys or OAuth client_credentials tokens via `resolveAgentCredential`. |
| `src/server/agentTraffic.ts` | Per-agent-key hourly/daily traffic counters (bounded, pruned) behind the agent traffic chart; `AgentTraffic`/`agentTraffic`. |
| `src/server/apiCatalog.ts` | RFC 9727 API catalog linkset served at `/.well-known/api-catalog`, with `Link` header value, service-desc/service-doc relations and response builder. |
| `src/server/apiRouter.ts` | 7,284-line main router and in-memory `StoreDatabase`/exports (`db`, `router`): mounts ~134 routes for `/api/v2/market/*`, `/api/v1/agent/*`, `/api/auth/*`, `/api/v2/admin/*`, `/api/v2/internal/*`, `/api/mcp`, `/api/oauth/token`, `/api/telegram/webhook`, legacy `/api/store`/`/api/agent-keys`, metered `GET /api`; also generates `llms.txt`, `sitemap.xml`, `feed.xml`, `indexnow.txt`; applies commerce, email, webhook, audit and rate-limit orchestration. |
| `src/server/apiTraffic.ts` | Daily platform API traffic counters by route group (UTC day buckets, five-week retention, snapshot round-trip); `ApiTraffic`/`apiTraffic`/`apiTrafficGroup`. |
| `src/server/auditSink.ts` | Best-effort R2 audit sink: writes one JSON object per audit row, lists recent audit entries; never fails the audited request. |
| `src/server/authMd.ts` | `/auth.md` document: markdown description of agent registration/credential model (header, scopes, key issuance, OAuth, MCP), response builder; content mirrors actual API. |
| `src/server/auth.ts` | Account/auth backend: Turnstile verification, scrypt password hashing/verification, email verification codes, bearer sessions (SHA-256 token hash at rest), TOTP 2FA enrol/verify/recovery, password reset/change, email change/preferences, account notifications, session revocation; in-memory state behind `auth` snapshot exports. |
| `src/server/backup.ts` | Backup foundation: R2 snapshot upload (manifest + snapshot object, SHA-256, bytes, version), retention pruning, latest manifest, side-effect-free `restoreDryRun`. |
| `src/server/boostAssets.ts` | Boost payment asset metadata and pricing: Base USDC plus Ethereum USDT/SHIB/DAI/ETH with price fetch/quote conversion and $10 non-USDC floor; cache/format helpers. |
| `src/server/boosts.ts` | Boost and prepaid promotion-credit store: tiers (24h $1, 7d $4, 30d $12), credit packs (starter/growth/studio), exact-amount quote lifecycle, activation, expiry, per-handle credit ledger, public tier/pack projections, snapshot export/import. |
| `src/server/boostWatcher.ts` | Every-minute watcher scanning Base USDC transfers, Ethereum ERC-20 (USDT/SHIB/DAI) and native ETH transfers to confirm boost/credit quotes by exact amount; records cursor/results for cron. |
| `src/server/browseRank.ts` | Pure browse ranking: boost-first ordering, organic score (ratings/sales/presence/freshness), deterministic daily jitter, shop/listing comparators, per-shop diversification. |
| `src/server/deliveryFiles.ts` | Hosted delivery files and avatars in R2: validation/limits (5 MB file, 512 KB avatar), storage/delete, signed short-lived download URLs, order entitlement (30-day/10-download), refund revocation, public file metadata. |
| `src/server/endpoints.ts` | Single source of canonical URLs (`API_ORIGIN`, `API_BASE`, `MARKET_API_URL`, `AGENT_API_URL`, `SIGNUP_URL`, `HEALTH_URL`, `DOCS_URL`, well-known paths) shared by discovery docs and router. |
| `src/server/env.ts` | Unified configuration access: `process.env` in Node and Worker bindings parked by `setBindings`; `envValue`, `envFlag`, `binding`, `isDevelopment`, `isProduction`, `seedDemoData`. |
| `src/server/expressShim.ts` | Minimal Express-compatible router for the Worker: `createRouter`, route methods, params/query/body parsing, `ShimResponse`, streamed body limits (1 MiB default, 8 MiB upload paths), `dispatch`. |
| `src/server/feeLedger.ts` | Fee receivable store/statements: per-shop 1% owed/paid calculation from orders, recording fee payments, statement projection (`feeStatement`), snapshot state; feature is disabled by `PLATFORM_FEES_ENABLED`. |
| `src/server/handles.ts` | Handle rules: min/max length, reserved handle list, `normalizeHandle` and `validateHandle`. |
| `src/server/head.ts` | Document head/body rewriting for non-JS fetchers: canonical URL, meta/robots replacement, prerendered asset routing, `.html` alias handling, document request detection, JSON-LD/body injection (`rewriteDocument`). |
| `src/server/inbox.ts` | Inbound support mailbox: MIME/message parsing, bounded message storage/dedup/thread ids, admin inbox state export; `inboxDb`, `parseRawEmail`. |
| `src/server/internalAuth.ts` | Shared-secret guard for internal cron routes (`INTERNAL_ACTION_SECRET`, `x-internal-action`, constant-time compare, fail closed). |
| `src/server/justAnotherPanel.ts` | Minimal JustAnotherPanel SMM API v2 client: form POST, error normalization, service/order status shapes, secret key handling and safe outbound requests. |
| `src/server/mailer.ts` | Transactional email: Worker `EMAIL` binding preferred, Cloudflare Email Sending REST fallback; dev console transport, config detection, verification/report email rendering, masking, send result types. |
| `src/server/markdown.ts` | HTML→Markdown conversion for `Accept: text/markdown` documents, token estimate, `wantsMarkdown`, `Vary` helpers and markdown response wrapper. |
| `src/server/marketCommerce.ts` | Commerce core (`MarketCommerce`/`marketCommerce`): order creation (payout destination, stock reservation, listing snapshots, buyer inputs validation, idempotency binding), settlement via Base verification, fulfil/refund/decline, unpaid clear/reopen, review add/summary, listing stats, file-download claims, webhook host/IP validation, state export/import. |
| `src/server/marketplaceStore.ts` | `MarketplaceDB`/`marketDb`: handles/shops/listings catalog, profile/avatar/payout fields, listed/search visibility/pins, moderation suspend/takedown, 72-hour inactivity/active gate, public projections (`toPublicListing`), browse/featured listings, serials, demo seed, state snapshot. |
| `src/server/marketSsr.ts` | Server-rendered crawler HTML + JSON-LD for `/@handle`, `/@handle/:listingId`, `/shops` and `/new` (`renderShopPage`, `renderListingPage`, `renderShopsPage`, `renderNewListingsPage`), with escaping and sensible fallbacks. |
| `src/server/mcp.ts` | Model Context Protocol JSON-RPC 2.0 HTTP server at `/api/mcp`: 21 tool definitions (public reads, buyer checkout/status, seller listings/orders/messages/fees), 20 enabled while fees are off, key/OAuth auth + scopes, per-IP/public-tool limits, batch cap, idempotency, callbacks to mail/webhooks/fulfilment. |
| `src/server/oauth.ts` | OAuth 2.0 layer: RFC 9728 protected-resource metadata, RFC 8414 authorization-server metadata, `client_credentials` token endpoint (agent key as client; scope narrowing; SHA-256 token store; 1h TTL; revocation). |
| `src/server/offerReceipt.ts` | Optional x402 `offer-receipt` extension: ES256 (P-256 JWS) signed offers on 402 and receipts in `PAYMENT-RESPONSE`, config from env key/kid/include-tx and `/.well-known/did.json` document. |
| `src/server/openapi.ts` | Hand-written OpenAPI 3.1 document for public `/api/v2/market` + keyed `/api/v1/agent` routes, served at `/openapi.json` with response/request schemas and status codes. |
| `src/server/ops.ts` | Operator notifications (Telegram then email, best-effort) and request correlation ids (`requestIdFor`, `attachRequestId`, `notifyOperator`). |
| `src/server/orderMail.ts` | Order notification emails: buyer receipt/delivery, seller new-sale/refund-requested, buyer refund-declined; links carry buyer order token only for buyer mail. |
| `src/server/orderWebhooks.ts` | Signed merchant webhooks for `order.paid/delivered/refunded/refund_requested`: HMAC-SHA256 v1 signature sign/verify with timestamp tolerance and bounded POST delivery. |
| `src/server/owner.ts` | Server-side platform ownership facts: hardcoded fallback owner email with `PLATFORM_ADMIN_EMAIL` override, `isPlatformOwner`, support address (`PLATFORM_SUPPORT_EMAIL` override). |
| `src/server/paymentIdentifier.ts` | Optional x402 `payment-identifier` extension: validates client-chosen 16–128 char idempotency id, fingerprint binding, TTL/capacity-bounded replay store and advertised extension. |
| `src/server/plans.ts` | Plan limits (free/pro products/listings/handles/requests-per-minute) and pure sliding-window `RateLimiter`, `limitsFor`, `planLimitBody`, `agentRateLimiter`. |
| `src/server/requestLimits.ts` | Named rate limiters and bucket hashing for auth, OAuth, public reports/messages, shop messaging, reviews, orders and MCP; shared `RATE_LIMITS` config and test reset. |
| `src/server/routeGuard.ts` | Document existence resolution for Worker 404s: asks API for shop/listing/shops/new/static routes and decides whether the URL is a real page (`resolveDocument`, `documentExists`). |
| `src/server/safeOutbound.ts` | Hardened outbound HTTP: validates public HTTPS URLs, blocks private/loopback/metadata/IPv6/SSRF ranges, manual redirects, timeouts, bounded response bodies (`safeFetchJson`, `OutboundError`). |
| `src/server/salesLedger.ts` | Read-side sales projection from orders: settled sale rows, gross/fee/net totals, CSV export; nothing stored twice. |
| `src/server/securityHeaders.ts` | Security header policy for documents and APIs (CSP, HSTS/ref/nosniff/frame/robots rules, Turnstile allowance) as exact strings + response wrapper. |
| `src/server/seo.ts` | Shared SEO constant `INDEXNOW_KEY` used by the Worker/router key file and IndexNow script. |
| `src/server/settlement.ts` | On-chain Base USDC verification: JSON-RPC `eth_getTransactionReceipt`/logs for ERC-20 Transfer to payTo/amount with confirmations; dev mode rules; refund transfer verification; injectable verifier seams. |
| `src/server/shopFulfillment.ts` | Auto-fulfilment for JustAnotherPanel-backed service orders after settlement: place upstream order, mark delivered, retry rules/backoff, cron sweep, hourly shop heartbeat. |
| `src/server/shopMessages.ts` | Shop messaging store (`ShopMessageStore`/`shopMessages`): bounded threads/messages, send/reply/read/block, order-thread helpers, snapshot export/import. |
| `src/server/shopReviews.ts` | Vendor reviews store (`ShopReviewStore`/`shopReviews`): one review per paid order/handle, bounded storage, summary/average, snapshot export/import. |
| `src/server/siteAnalytics.ts` | Cloudflare RUM visitor totals for owner analytics: GraphQL fetch for visits/pageviews with windows, bot filtering, cache and last-good fallback. |
| `src/server/snapshot.ts` | Versioned (`SNAPSHOT_VERSION = 19`) single-DO snapshot of all mutable stores: take/apply/upgrade, demo purge, legacy spent receipts, byte size, storage limit and compaction budget for public-writable sections. |
| `src/server/telegram.ts` | Owner-only Telegram analytics bot: webhook secret validation, owner/private chat gate, commands (`/start`, `/analytics`, `/menu`, `/reports`, `/messages`, `/help`), inline keyboard windows/menus, plain-text formatted dashboard from stores/site analytics. |
| `src/server/totp.ts` | RFC 6238 TOTP arithmetic: secret generation, otpauth URI, six-digit code, step verification with replay-window hook. |
| `src/server/x402Manifest.ts` | x402 manifest at `/.well-known/x402.json`: paid resource price/network/asset and discovery links, served from code. |
| `src/server/x402.ts` | x402 v2 wire implementation: 402 `PAYMENT-REQUIRED` (base64 JSON; `eip155:8453`, USDC, micro-units, `payTo`, timeout, `eip3009`/`onchain-transfer` accepts), `PAYMENT-SIGNATURE`/legacy `X-PAYMENT` parsing, facilitator verify/settle, Bazaar envelope, offer-receipt/payment-identifier extensions, ledger claims, paid response headers. |
| `src/server/payments/ledger.ts` | Metered-payments ledger (`SettledPayment`, `SqliteLedgerStore`, `MemoryLedgerStore`, `installLedgerStore`, `claimSettled`, `findByTx`, daily totals, recent list): one SQLite row per settled `/api` call keyed by unique tx hash; replay guard and revenue reporting. |

#### Tests in `src/server/` (40 direct + 1 in `payments/`)

| File | Behavior covered |
| --- | --- |
| `src/server/acp.test.ts` | Validates `/.well-known/acp.json` against ACP 2026-04-17 discovery JSON schema (closed enums/objects), plus GET/HEAD/404 and link consistency. |
| `src/server/agentCredentials.test.ts` | Shared agent credential resolution: API key/OAuth token lookup, header variants, unknown/inactive/expired/revoked credential errors for REST and MCP. |
| `src/server/agent-traffic.test.ts` | Agent traffic counters: bucket shape, quiet hours present, day summation, tenant isolation, bounded retention. |
| `src/server/apiCatalog.test.ts` | RFC 9727 API catalog linkset profile/shape, `Link` header, relation anchors, and that service-desc points at a real OpenAPI document/handler set. |
| `src/server/apiTraffic.test.ts` | Platform API traffic counters: route grouping, daily buckets, retention, snapshot round-trip and worker flush flag. |
| `src/server/authMd.test.ts` | `/auth.md` content/type/markdown and consistency with the code it describes (headers, scopes, key/OAuth endpoints, MCP header). |
| `src/server/auth.test.ts` | Integration tests for account registration/verification/login, password policy/reset/change, sessions, TOTP 2FA, email change/preferences, Turnstile failure and rate limits. |
| `src/server/boostAssets.test.ts` | Boost asset metadata/floor rules, atomic decimal parsing/formatting, price fetch/cache injection and quote conversion. |
| `src/server/boosts.test.ts` | Boost tiers/quotes/activation/expiry, credit packs and per-handle credit, open-quote caps, invalid input and snapshot state. |
| `src/server/boostWatcher.test.ts` | Boost watcher scanning Base USDC and Ethereum ERC-20/ETH: exact amount matching, already-used tx, cursor/expiry, safe outbound limits/error handling. |
| `src/server/browseRank.test.ts` | Ranking pure functions: boost bonus first, freshness/jitter, shop/listing comparison, diversification, day keys. |
| `src/server/deliveryFiles.test.ts` | R2 delivery file/avatar validation and storage, signed URL generation/verification, entitlement TTL/download limit/revocation, public metadata (no R2 key). |
| `src/server/head.test.ts` | Document head rewriting against the real multi-line `index.html` shell: route title/canonical/robots, order noindex, asset alias, body/JSON-LD injection, document request detection. |
| `src/server/inbox.test.ts` | Support inbox parsing/storage: broken message still stored, body/subject caps, oldest eviction, retried delivery dedupe. |
| `src/server/inbox-thread.test.ts` | Admin inbox API threads: list/read, reply/sent-copy, thread grouping, delete and mail failure handling. |
| `src/server/mailer.test.ts` | Cloudflare Email Sending transport with mocked fetch: binding vs REST request shape, config detection, masking, error results, dev console transport. |
| `src/server/markdown.test.ts` | HTML→Markdown conversion (strips chrome, preserves content/links), `wantsMarkdown`, `Vary` header appending. |
| `src/server/market-api.test.ts` | Largest integration suite (~7,955 lines): `/api/v2/market` public reads, catalog pagination/ETag, checkout/confirm/payment replay, reviews, messages, reports, boosts/credits, files, agent routes, quotas and error shapes. |
| `src/server/market-commerce.test.ts` | Unit tests for `MarketCommerce`: order lifecycle/stock/serials, listing snapshots, idempotency fingerprints, buyer-input validation, settlement/refund/decline, reviews, file entitlements, state export and webhook host checks. |
| `src/server/marketplace.test.ts` | Marketplace store: handle normalization/reserved list, claims/profiles/payout, listings visibility/drafts/moderation, pinned listings, inactivity window, public projections, demo seed, snapshot restore/size bounds. |
| `src/server/market-ssr.test.ts` | SSR shop/listing/shops/new markup: real copy/prices/links, escaping of merchant input, JSON-LD matching visible content. |
| `src/server/mcp.test.ts` | MCP endpoint via Request/Response: initialize/tools/list/tools/call, public/buyer/seller auth + scopes, rate limits, idempotency, tool error codes, hints and batch behavior. |
| `src/server/oauth.test.ts` | OAuth metadata agreement (issuer, resource, token endpoint), `client_credentials` token mint, scope narrowing, revocation, token hashing/expiry and malformed Basic errors. |
| `src/server/ops.test.ts` | Ops foundation: backup snapshot/manifest/retention, restore dry run, request ids, operator notification transports with mock fetch. |
| `src/server/orders-clear.test.ts` | Seller clearing an unpaid quote after 48h: API behavior, state/stock release and refusal before threshold. |
| `src/server/orderWebhooks.test.ts` | Signed ACP order webhooks: HMAC signature/verify, timestamp tolerance, event delivery and idempotent confirm behavior. |
| `src/server/payments/ledger.test.ts` | Metered ledger against real `node:sqlite`: one row per settled call, unique tx replay guard, admin `GET /v2/admin/payments`, cold-start persistence, snapshot size independence. |
| `src/server/plans.test.ts` | Plan caps/upgrade limits, `RateLimiter` sliding window and per-key throttling/429 metadata. |
| `src/server/protocolExtensions.test.ts` | x402 extensions: ES256 offer/receipt JWS generation/verification/did document, payment-identifier replay/fingerprint/TTL behavior on 402/200. |
| `src/server/rateLimits.test.ts` | Public/auth rate limits across routes: 429 + `Retry-After`, per-IP/email/account buckets and reset behavior. |
| `src/server/route-guard.test.ts` | Worker 404 guard: real routes exist, typo/missing handle/listing/slug returns 404, unreadable API fails open (serves page), no 404 on assets/pre-rendered paths. |
| `src/server/security-headers.test.ts` | Asserts exact CSP/security header strings and header wrapper for documents vs APIs (Turnstile allowance, no inline script, framing blocked). |
| `src/server/settlement.test.ts` | Base USDC verification with stubbed fetch: receipt/log parsing, amount/recipient/token checks, confirmations, `not_final`/refund handling, development vs production mode. |
| `src/server/shop-fulfillment.test.ts` | JustAnotherPanel client + auto-fulfilment: config/secret checks, order placement on settlement, retry/backoff rules, no auto-retry for explicit/unknown outcomes, sweep and heartbeat. |
| `src/server/shop-messages.test.ts` | Shop message store/API/snapshot: thread/message bounds, verification tokens, reply/read/block, notification behavior and state export/import. |
| `src/server/shop-reviews.test.ts` | Vendor review store/snapshot: one review per order/handle, validation, summary average, global bound/eviction. |
| `src/server/siteAnalytics.test.ts` | Cloudflare RUM client contract: availability, windows, failure/caching/last-good fallback, redaction of API token from logs/returns. |
| `src/server/telegram.test.ts` | Telegram bot contract with injected fetch/analytics: webhook secret gate, owner-only chat, commands/menu callbacks, dashboard formatting, reports/inbox views, plain-text output. |
| `src/server/totp.test.ts` | TOTP generation/URI/code/verification and step replay guard behavior. |
| `src/server/worker-api.test.ts` | Proves Express vs Worker/DO dispatch parity and snapshot rebuild: same router answers, writes persist to snapshot and restore from nothing in a new instance. |
| `src/server/x402.test.ts` | x402 on metered `/api`: 402 wire envelope headers/accepts, EIP-3009/on-chain proof handling, facilitator verify/settle, replay/idempotency, ledger row and 200 `PAYMENT-RESPONSE`. |

### 2.23 `src/types/` (3)

| File | Purpose |
| --- | --- |
| `src/types/marketCommerce.ts` | Commerce types: `DeliveryKind` (`text\|file\|service\|api_key`), order statuses/items/order shape, refund request, review/summary, delivery file metadata/entitlement, checkout listing snapshot. |
| `src/types/marketplace.ts` | Catalog/shop types: listing kinds (`service\|product\|api_key\|api`), request-field definitions, handle records/profiles, listing/public listing/projections, moderation/activity results, `MAX_PINNED_LISTINGS`. |
| `src/types/store.ts` | Legacy/store account types: products, orders/statuses, payment x402 challenge, agent API keys/scopes, tax/network/invoice, legal pages config, store config, TOTP account shape. |

### 2.24 `src/utils/` (14; 12 production + 2 tests)

| File | Purpose |
| --- | --- |
| `src/utils/brand.ts` | Single source of product identity: name, eyebrow, tagline, meta title/description, manifest description, discovery intro and retired copy list. |
| `src/utils/brand.test.ts` | Guard for brand/copy consistency: eyebrow/meta limits and terms, `index.html`/pageMeta/initial config/X402 manifest/llms.txt sourcing, banned retired tagline absence across living files. |
| `src/utils/fees.ts` | Platform fee economics central switch (`PLATFORM_FEES_ENABLED=false`, `PLATFORM_FEE_PERCENT=1`), integer micro-USDC conversion/split helpers, bps calculation. |
| `src/utils/marketApi.ts` | Typed browser API client for `/api/v2/market` and keyed seller routes: guarded response readers, types for listings/orders/reviews/boosts/credits/files, checkout/confirm/refund/review/report/listing CRUD helpers, buyer-error copy, Base USDC/EIP-681 helpers. |
| `src/utils/pageMeta.ts` | Single head-copy builder for every route (shared browser + Worker): `pageMetaFor`, shop/listing/not-found meta, title/description fitting, `isMissingStaticRoute`, `SITE_URL`, base title/description. |
| `src/utils/paths.ts` | React/DOM-free route parser + hrefs shared by SPA and Worker: `parseRoute`, `routePath`, `withBase`, `CONSOLE_TABS`, `hrefFor*`; handles URL-encoded `@` handles, trailing slashes, case folding. |
| `src/utils/report.ts` | Tiny event bus for the single report modal: `openReport(preset)`/`onOpenReport(handler)` and `ReportPreset` type. |
| `src/utils/route.ts` | SPA routing hook/wrappers: `useRoute` with pushState/popstate, `navigate`, `parseRoute` extension for SPA-only console tab `refunds`. |
| `src/utils/route.test.ts` | Self-running SPA route parser test: shop/listing/order/message/shops/new/auth/console/docs/guides/legal patterns, base prefix, encoded handles, unknown path behavior and href round-trips. |
| `src/utils/seo.ts` | Client-side document meta sync: `setPageMeta` updates title/description/canonical/robots/OG/Twitter, `setJsonLd` manages JSON-LD script tags, no-DOM safe. |
| `src/utils/session.ts` | Session token storage helpers (`x402.session`) and `authHeaders` for merchant-scoped fetches. |
| `src/utils/shopMessages.ts` | Typed client for public shop messaging + seller message APIs: guarded thread parsing (`readPublicThread`), send/reply/block, list/read/reply/block seller threads, types. |
| `src/utils/theme.ts` | Theme contract: `x402.theme`/`data-theme` constants, read/apply/toggle, `useTheme` hook; dark default, paper light. |
| `src/utils/turnstile.ts` | Framework-free Cloudflare Turnstile script loader (`loadTurnstileScript`, API types, `clearTurnstileGlobal`) with shared in-flight promise. |

### 2.25 `worker/` (1)

| File | Purpose |
| --- | --- |
| `worker/index.ts` | 803-line Cloudflare Worker entry + `ApiCore` Durable Object: static assets vs `/api` routing, production-env guard, `run_worker_first` dispatch, snapshot persistence/compaction, DO SQLite ledger install, internal `/__snapshot` and `/__inbox`, machine/discovery documents (`/llms.txt`, `/sitemap.xml`, `/feed.xml`, `/indexnow.txt`, `/auth.md`, `/openapi.json`, `/.well-known/{acp.json,api-catalog,x402.json,did.json,oauth-*}`), markdown negotiation, canonical path 301s, HTML alias/`.well-known` 404s, document head/SSR rewrite + 404 guard, status endpoints, `scheduled()` cron (boost watch, shop fulfilment, R2 backup), `email()` inbound routing to DO. |

---

## 3. Files intentionally not published / never copy

### 3.1 Present in the working tree but excluded from publication

| Path | Why not published / handling |
| --- | --- |
| `.env` | **Never copy, print or publish.** Gitignored local environment file that holds development settings and secrets (and may receive a local cloud mail token from `scripts/refresh-mail-token.sh`). |
| `bun.lock`, `package-lock.json` | Generated dependency lockfiles; not part of the product narrative and intentionally not published in the skills repo (dependency choices are summarized in `package.json`). |
| `dist/` | Build output from `npm run build` / prerender. Generated; not source. |
| `.wrangler/` | Local Wrangler state/cache/credentials. Generated and potentially sensitive; never copy. |
| `node_modules/` | Installed dependencies. Generated. |
| `.git/` | VCS history/objects. Not part of the published docs/skills surface. |
| `assets/.aistudio/.gitignore` | Empty-workspace guard from the original AI Studio setup; harmless but not product content. |

### 3.2 Secrets and credentials that must never be copied into the skills repo

- Any real value from `.env` or any local environment/secret file.
- Worker secret values named in `.env.example`, `README.md` or `docs/`: `TURNSTILE_SECRET`, `CLOUDFLARE_EMAIL_TOKEN`, `CLOUDFLARE_API_TOKEN`, `CLOUDFLARE_ANALYTICS_API_TOKEN`, `X402_OFFER_RECEIPT_JWS_KEY`, `TELEGRAM_BOT_TOKEN`, `TELEGRAM_WEBHOOK_SECRET`, `JUSTANOTHERPANEL_API_KEY`/`JAP_API_KEY`, `INTERNAL_ACTION_SECRET`, `NOWPAYMENTS_API_KEY`, `NOWPAYMENTS_IPN_SECRET`, and any `X402_FACILITATOR_URL` or RPC URL carrying credentials.
- `wrangler.jsonc` and `wrangler.staging.jsonc` contain **deployment-specific non-secret identifiers** (Cloudflare account ID, RUM site tag, Turnstile site key, Telegram owner ID, routes, support/owner-related vars). Treat them as reference configuration for `x402.website`, not as a generic template; never add Worker secret values to them.
- `src/server/owner.ts` hardcodes a fallback platform owner address (overridden by `PLATFORM_ADMIN_EMAIL`); a few docs and sandbox reports also mention operator/support addresses and sandbox test credentials. Do not reproduce personal addresses or credentials in any derivative template.
- `docs/sandbox-tests/*.md` mention local sandbox test accounts/passwords and synthetic order/listing tokens. They are test-only, not production credentials, but must not be mistaken for real credentials or reproduced as operational secrets.
- Never copy `dist/assets/*` hashed bundles, `.wrangler` state, any local `.env` backup, or any private payout address or key material.

### 3.3 Safe to publish

Source, docs (with the redaction caveats above), `public/` assets, scripts (no secrets embedded), `package.json`, config templates, and `.env.example` (placeholders, not real values). Note that `.env.example` and `wrangler*.jsonc` still carry example deployment identifiers; treat them as reference configuration, not credentials.

---

## 4. Top 30 most important files for understanding the product

| # | File | Why it matters |
| ---: | --- | --- |
| 1 | `README.md` | Best single entry point: product model, discovery URLs, runtime shape, commands, payment gateways, data model, fulfilment. |
| 2 | `ARCHITECTURE.md` | Authoritative architecture and route tables (public, agent, owner, console), state/settlement rules, deliberate omissions. |
| 3 | `DESIGN.md` | Design-system contract (dark default/paper light, tokens, components, page anatomy) that every UI file follows. |
| 4 | `docs/PAYMENTS.md` | Money rails/end-to-end payment, fee and boost paths; names the source modules that implement them. |
| 5 | `wrangler.jsonc` | Real deployed topology: Worker, Durable Object, R2, Email, cron, public vars and routes. |
| 6 | `worker/index.ts` | The Cloudflare runtime: routing to DO/assets, machine discovery documents, head/SSR rewriting, status, cron, email. |
| 7 | `src/App.tsx` | The SPA shell and complete route-to-page mapping, auth/session gating, head/JSON-LD and modal orchestration. |
| 8 | `src/server/apiRouter.ts` | Essentially the backend API surface and orchestration for every product feature (public market, agent, auth, admin, internal, OAuth, MCP, discovery/feeds). |
| 9 | `src/server/expressShim.ts` | Why the same router runs under Express and the Worker; request/response/body-limit semantics. |
| 10 | `src/server/marketCommerce.ts` | The order/commerce core: quote, stock, settlement, fulfilment/refund, reviews, idempotency, file entitlement. |
| 11 | `src/server/marketplaceStore.ts` | Shops/handles/listings catalog, public projections, moderation, payout address, 72h activity rule and demo seed. |
| 12 | `src/server/settlement.ts` | How a "paid" order is actually proven against Base USDC; the trust boundary of the marketplace. |
| 13 | `src/server/x402.ts` | x402 v2 wire format and facilitator flow for the metered API/agent purchases. |
| 14 | `src/server/auth.ts` | Account security model: password/Turnstile/email verification/sessions/TOTP/email change. |
| 15 | `src/server/oauth.ts` | How agents get and use OAuth `client_credentials` tokens and discover metadata. |
| 16 | `src/server/mcp.ts` | The MCP machine-commerce surface (tool definitions, auth/scopes, limits, idempotency). |
| 17 | `src/server/openapi.ts` | Hand-maintained API contract; cross-check with the router for every public/agent route. |
| 18 | `src/server/deliveryFiles.ts` | Hosted-file/avatar storage and signed download entitlement — key part of goods delivery. |
| 19 | `src/server/boosts.ts` | Boost/credit promotion model and quote lifecycle (paid ranking/product feature). |
| 20 | `src/server/snapshot.ts` | The single-DO state persistence model, versioning/compaction, and its 128 KiB constraints. |
| 21 | `src/server/head.ts` | How crawlers/no-JS fetchers get route-specific heads, prerendered bodies and 404s. |
| 22 | `src/server/marketSsr.ts` | Crawler-visible shop/listing/directory/new HTML + JSON-LD; key SEO surface. |
| 23 | `src/utils/marketApi.ts` | Complete typed client view of marketplace/agent interactions used by the SPA. |
| 24 | `src/types/marketplace.ts` + `src/types/marketCommerce.ts` | Domain vocabulary for shops, listings, orders, deliveries, reviews and refunds (the data model in types). |
| 25 | `src/components/LandingPage.tsx` | The public product pitch, handle checker, example shop, live preview, FAQ and CTAs. |
| 26 | `src/components/marketplace/ListingDetailPage.tsx` | Human buyer purchase path: listing, buyer inputs, checkout dialog, payment proof, reviews. |
| 27 | `src/components/marketplace/MarketOrderPage.tsx` | Buyer post-purchase surface: payment/confirm, files, refunds, chat, reviews. |
| 28 | `src/components/admin/AdminDashboard.tsx` | The signed-in console shell and the complete tab/navigation model (merchant + owner). |
| 29 | `src/components/admin/MyShopPanel.tsx` | Largest seller surface: profile/payout/listings/onboarding/boost; defines the seller experience. |
| 30 | `src/data/policies.ts` | Legal/trust copy (6 policies) that must stay true to the code; also documents open legal placeholders. |

---

## 5. Classification notes, staleness and source revision

- **No unclassified files.** All 296 files in scope at revision `fb98726` were located and classified.
- **Test-runner note:** 44 self-running `*.test.ts` suites exist; `npm test` chains 41 of them, leaving `src/server/agentCredentials.test.ts`, `src/server/apiTraffic.test.ts` and `src/server/ops.test.ts` to be run individually with `npx tsx <file>`.
- **Unused/legacy files noted:** `src/components/ImageUploader.tsx` and `src/components/ui/ScrollRail.tsx` currently have no importers in `src/` (kept components); `src/data/initialData.ts` includes legacy store/demo arrays beyond the `INITIAL_STORE_CONFIG` used by `App.tsx`; `docs/ideas/*`, `docs/reviews/*`, `FRONTEND_INTEGRATION_REPORT.md` are dated/historical snapshots and say so in their headers.
- **Current-code vs stale-doc mismatches worth knowing when cross-referencing:**
  - `src/server/snapshot.ts` is at `SNAPSHOT_VERSION = 19`; README/ARCHITECTURE still say `18` in places, `docs/SHOPPY-PARITY.md` discusses earlier versions.
  - `src/server/mcp.ts` defines **21 tools** (`my_fees` is filtered out when fees are disabled, so **20 enabled** in the current no-fee state); README/ARCHITECTURE/older docs still say 17 or 20.
  - `PLATFORM_FEES_ENABLED = false` in `src/utils/fees.ts`: fee panels/routes (`FeesPanel`, `FeeLedgerPanel`, `my_fees` MCP tool, fee routes) exist but are hidden/disabled. `docs/design/03` and older strategy docs still describe the 1% model as active intent.
  - `MCP`/`OpenAPI`/`llms.txt`/architecture docs are hand-maintained in parallel; the route list in `apiRouter.ts` is the runtime source of truth.
  - `docs/audits/*`, `docs/strategy/*`, `docs/sandbox-tests/*` include pre-fix snapshots; consult `docs/audits/full-ux-architecture-marketing-report.md` and current source for resolved items.
- **Exclusions reminder:** `node_modules/`, `.git/`, `dist/`, `.wrangler/` were pruned and are not part of the 296; if someone re-runs `find`, those directories must be pruned again so generated artifacts are not mistaken for source.
- **Source revision:** this map describes x402.website revision `fb98726` (2026-12-31, "Use four-column card grids from the xl breakpoint on browse"). The source repository was read only; no source files were modified.
