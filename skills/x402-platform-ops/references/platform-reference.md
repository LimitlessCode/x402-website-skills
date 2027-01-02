# x402.website Platform Reference

Detailed companion to [`../SKILL.md`](../SKILL.md). Everything below was verified against the source in
the x402.website source repository (revision `d8790be`, plus the presence/heartbeat fixes). Where `README.md`, `ARCHITECTURE.md`,
`DESIGN.md` or `docs/` disagree with the code, the disagreement is recorded in
[§12 Drift and documented gaps](#12-drift-and-documented-gaps) and the code is treated as truth.

**Secret and identifier policy for this reference:** binding, var and secret *names* are listed; their
values are never reproduced. No `.env` contents, tokens, account identifiers, owner addresses, personal
emails, or deployment-specific ids appear here.

---

## 1. Architecture matrix

| Component | File / binding | Facts that matter | Limits |
| --- | --- | --- | --- |
| Edge Worker | `worker/index.ts` default export `{ fetch, scheduled, email }`; Worker `x402-shop` | Also exports the `ApiCore` class. Assets served from `./dist` via `ASSETS`, `html_handling: "none"`, `run_worker_first: ["/*"]`, SPA fallback | `compatibility_date 2025-10-01`, `nodejs_compat`, `observability.enabled` |
| API host | Durable Object `API_CORE` class `ApiCore`, one instance `x402-core`, migration `v1 new_sqlite_classes` | Runs `router.dispatch(request, { mount: '/api', ip })`; `ip` from `cf-connecting-ip` | One object serializes all API traffic |
| API router | `src/server/apiRouter.ts` | 134 route registrations + helpers; Express subset via `src/server/expressShim.ts` | — |
| Mutable state | DO storage key `state`, `src/server/snapshot.ts` | `SNAPSHOT_VERSION = 19`; sections `version, savedAt, auth, market, store, commerce, traffic, apiTraffic?, feePayments, inbox, audit, oauth, messages?, shopReviews?, boosts?` | warn 100 KiB, compact ≤110 KiB, hard 128 KiB |
| Metered payments | DO SQLite table `payments` (`src/server/payments/ledger.ts`) | `SqliteLedgerStore(ctx.storage.sql)`, `txHash UNIQUE` replay guard, `dailyTotals`, `listRecent`; installed **before** snapshot restore | Not in the snapshot |
| Object storage | R2 `DELIVERY_FILES` → `x402-delivery-files` | Four uses: delivery files, shop avatars, `backups/`, `audit/entries/` | delivery file ≤5 MiB, avatar ≤512 KiB, download URL TTL 300 s, entitlement 30 d / 10 downloads |
| Email out | `send_email` binding `EMAIL`; REST fallback | `mailer.ts`, 8 s timeout, one retry after 400 ms, subject ≤200 no CR/LF, masked logging | — |
| Email in | Worker `email()` → DO `POST /__inbox` → `inbox.ts` | `parseRawEmail`, bounded store, threading, sent copies | 120 messages, body 8000 chars, subject 200, addresses 320 |
| Cron | `triggers.crons: ["* * * * *"]` | `scheduled()` runs boost watch, shop fulfilment, backup in `ctx.waitUntil(Promise.all(...))` | backup upload gated to ≥15 min |
| Front end | React 19 + Vite 6 + Tailwind 4 → `dist/` | Vendor chunks split in `vite.config.ts`; prerender runs after `vite build` | — |
| Web analytics | Cloudflare RUM GraphQL (`siteAnalytics.ts`) | 5-min cache, `lastGood` fallback, 8 s timeout, 90-day max for `all`, token redacted | Telegram bot only |
| **Not used** | — | **No D1, no KV, no Queues, no Analytics Engine, no Hyperdrive, no service bindings** | Verified by grep in both wrangler configs and `src/` |

**Cloudflare binding summary (production)**

| Kind | Name | Used by |
| --- | --- | --- |
| Assets | `ASSETS` (`./dist`) | Worker `deliver()` |
| Durable Object | `API_CORE` / `ApiCore` | Worker `fetch`/`scheduled`/`email` |
| R2 | `DELIVERY_FILES` | `deliveryFiles.ts`, `backup.ts`, `auditSink.ts` |
| Email send | `EMAIL` | `mailer.ts` |
| Cron trigger | `* * * * *` | `scheduled()` |
| Routes | `x402.website/*`, `www.x402.website/*` | edge |

---

## 2. Feature matrix — every platform surface

### 2.1 Worker runtime and routing

| Feature | Where | Behaviour |
| --- | --- | --- |
| Status probes | `worker/index.ts` `statusPayload` | Answered **before** DO and assets. GET/HEAD only (else 405 + `Allow: GET, HEAD`). Probes DO with `GET /api/v2/market/listings` inside a 2 s `Promise.race`; `checks: { r2: Boolean(env.DELIVERY_FILES), apiCore }`. `/api/status` JSON `no-store`; `/status` minimal HTML with `robots noindex, nofollow` + `x-robots-tag`. Both wrapped in security headers + `x-request-id` |
| Canonical machine paths | `CANONICAL_MACHINE_PATHS` | Lowercase map for `/llms.txt`, `/sitemap.xml`, `/feed.xml`, `/robots.txt`; wrong case 301s preserving query |
| HTML aliases | `head.ts` `htmlAlias` | `/index.html` → 301 `/`; `/shell.html` → 404; `/docs.html`, `/new.html`, `/guides.html`, `/legal.html`, `/guides/<slug>.html`, `/legal/<slug>.html` → 301 extensionless |
| Removed rail | `deliver()` | `/legal/custody` → 301 `/legal/payments` |
| DID document | `didJsonDocument` | `/.well-known/did.json`, GET/HEAD, 404 JSON without signing key, else `application/did+json`, `max-age=3600`, CORS `*` |
| Pretty machine paths | `deliver()` | `/sitemap.xml`, `/llms.txt`, `/feed.xml`, `/<INDEXNOW_KEY>.txt` → `/api/v2/market/*`; HEAD dispatched as GET, body stripped |
| Edge dev refusal | `deliver()` | `/api*` and the pretty paths answer 500 `{code:'not_configured'}` unless `isProduction()` |
| Discovery documents | `deliver()` early exits | `/.well-known/acp.json`, `/.well-known/api-catalog`, `/openapi.json`, `/.well-known/x402.json`, `/auth.md`, `/.well-known/oauth-protected-resource`, `.../oauth-protected-resource/api`, `/.well-known/oauth-authorization-server` |
| Unknown well-known | `deliver()` | Any other `/.well-known/*` → JSON 404 `no-store` |
| Markdown negotiation | `markdown.ts` | `Accept: text/markdown` on a document → re-deliver as `text/html`, convert, `content-type: text/markdown; charset=utf-8`, `Vary: Accept`, `x-markdown-tokens` |
| Document SSR/rewrite | `head.ts`, `marketSsr.ts`, `routeGuard.ts` | See §2.10 |
| Dotted-asset guard | `deliver()` | A dotted unknown path answered with HTML becomes JSON 404 `no-store` |
| Response wrapper | `securityHeaders.ts`, `ops.ts` | `withSecurityHeaders(response, isApi)`, `varyOnAccept` on documents, `Link: API_CATALOG_LINK` on documents, `attachRequestId` |

### 2.2 Durable Object `ApiCore`

| Feature | Behaviour |
| --- | --- |
| Constructor order | `setBindings(env)` → `installLedger()` → `storage.get('state')` → `applySnapshot(saved)` → `adoptLegacyReceipts()` → `db.normalizeBranding()` → staging seed flags |
| Internal endpoints | `GET /__snapshot` (`x-internal-action: snapshot`), `POST /__inbox` |
| Dispatch | `router.dispatch(request, { mount: '/api', ip })` |
| Error path | One `console.error` with method + path only, then JSON 500 `internal_error` |
| Traffic | `apiTraffic.record(method, pathname, status)` on every dispatch |
| Write-then-respond | `write = (method !== GET && method !== HEAD && status < 500) \|\| (GET /api/v2/market/download/... && status < 400)`; failed `put` on a write → 503 `storage_unavailable` |
| Traffic flush | Reads persist only when `agentTraffic.hasChanged() \|\| apiTraffic.hasChanged()` and ≥60 s since last flush, then `markFlushed()` |
| Slow log | `[api] slow <METHOD> <path> <ms>ms` over 1000 ms |
| `persist()` | `compactSnapshotForStorage(takeSnapshot())` → warn >100 KiB, error >128 KiB → `storage.put('state', snapshot)` |

### 2.3 Snapshot versioning and migration

| Version | Change |
| --- | --- |
| accepted | v2–v18 upgraded section by section; unknown version warns and starts from seed |
| v2 blob | commerce section deliberately not imported |
| v11 | dropped `x402.spent`; hashes adopted once into the SQLite ledger (`legacySpentReceipts`, `adoptLegacyReceipts`, empty hashes skipped) |
| v12 | merchant webhook settings |
| v13 | `commerce.listingSnapshots` (deleted listings still deliver serials/hosted-file metadata; serials consumed once) |
| v14 | Idempotency-Key binding fields |
| v15 | `avatarKey`, `websiteUrl`, `location` |
| v16 | `requestFields` on listings/orders + private `buyerInputs` |
| v17 | credit-product fields on boost quotes |
| v18 | session tokens hashed at rest (`tokenHash`, `sessionIdForHash = tokenHash.slice(0,12)`); raw v17 rows migrate on import |
| **v19 (current)** | shop `lastActiveAt` + moderation fields; upgrade runs `marketDb.backfillActivity(now)` so no existing shop is hidden by the 72-hour rule |

`applySnapshot` always calls `db.clearDemoConfig()` when `seedDemoData()` is false. Deliberately not
persisted: rate-limit buckets and test seams. `describeSnapshot()` emits the one-line counts used in the
`[core] state restored …` log. `purgeDemoContent()` is exported and tested but has no call site.

### 2.4 Compaction, backups, restore

- Compaction order (`compactSnapshotForStorage`, drops ≈ overage ratio per pass, min 1, oldest first):
  `store.reports` → `messages.threads` → `trimThreadMessages` → `shopReviews.reviews` →
  `commerce.reviews` → `inbox.messages` → `audit.entries` → `traffic` slots → `apiTraffic` slots.
  Never trimmed: auth, shops, listings, orders, fee payments, boosts, OAuth tokens.
- Backups: `BACKUP_PREFIX = 'backups/'`, `MANIFEST_KEY = 'backups/manifest.json'`, snapshot key
  `backups/snapshot-<ISO-safe>.json`; manifest `{ at, key, bytes, sha256, version }`; SHA-256 via
  `crypto.subtle.digest`; `BACKUP_RETENTION = 48`; `pruneOldBackups` lists ≤10 pages × 1000 under
  `backups/snapshot-`, sorts reverse, deletes beyond 48, best-effort (needs `list` + `delete`).
- `latestBackupManifest` tolerates `.json()` or `.text()` and returns `null` on a malformed manifest.
- `restoreDryRun(rawJson)` validates: parses, requires an object, numeric `version`, object sections
  `auth`, `market`, `store`, `commerce`; returns `{ok, summary{version, savedAt, sections, bytes}, errors[]}`.
- CLI: `npx tsx scripts/restore-backup.ts <snapshot.json>` → prints `ok`, `bytes`, `version`, `savedAt`,
  `sections`, errors; exits 1 when invalid. **Validator only** — no automated restore exists.
- Runbook `docs/runbooks/restore.md`: verify `sha256sum`, dry run first, safety-copy current state,
  maintenance window, out-of-band DO write of `state`, post-check `GET /api/status` + reads, keep the old
  copy until verified; everything after the snapshot is lost.

### 2.5 Body caps, rate limits, route guard, headers, internal auth, OAuth, CSRF

- Body caps: default 1 MiB; 8 MiB only for `^(?:/api)?/v1/agent/market/(?:handle/avatar|listings/[^/]+/file)$`;
  `Content-Length` checked first and the stream counted chunk by chunk; over cap → 413
  `payload_too_large`.
- Rate limiters (sliding 60 s, in-memory): `authLimiter`, `authEmailLimiter`, `oauthLimiter`,
  `publicReportLimiter`, `publicMessageLimiter`, `messageShopLimiter`, `messageThreadLimiter`,
  `orderLimiter`, `reviewLimiter`, `mcpPublicLimiter`, `agentRateLimiter`. Hashed bucket keys for
  emails/tokens; `clientIp` → `req.ip` → socket address → `'unknown'`; 429 body
  `{error:'Too many requests', code:'rate_limited', retryAfterSec}` + `Retry-After`.
- `RATE_LIMITS` per minute: auth verify 10/IP + 10/email; register 5/email +10/IP; login 10/email;
  forgot 5/email; reset 10/email; email change 5/email; email confirm 10/email; login-2FA 10/ticket;
  2FA setup/enable/disable 6/account + 20/IP; session revoke 20/account; revoke-others 6/account + 20/IP;
  logout 20/IP; public messages 10/IP / 30/shop / 10/thread; checkout 20/IP; order read 120/IP; confirm
  20/IP + 10/token; reviews 10/IP + 3/order token; reports 5/IP; MCP anonymous 60/IP read, 20/IP write;
  agent keys `min(key.rateLimitPerMin || 60, plan.requestsPerMin)` with new keys default 120; shop
  heartbeat 30/key; shop writes 60/key.
- Plans: free — 10 products / 10 listings / 1 handle / 60 rpm; pro — 250 / 250 / 3 / 600; unknown tier →
  free (fail closed).
- Route guard semantics: `console` exists; `app` only `/`; `guide`/`policy` data lookup; `shop`/`listing`
  one `GET /api/v2/market/shop/:handle` read; `order` `GET /api/v2/market/order/:token`; `message`
  `GET /api/v2/market/messages/:token`. Fail open on null/odd status; 404 → absent; a 200 without a shop
  body is a contract change and served; a listing must be in the shop's listing array.
- Security headers: always `x-content-type-options: nosniff`, `referrer-policy:
  strict-origin-when-cross-origin`, `permissions-policy: geolocation=(), camera=(), microphone=(),
  payment=()`, `x-frame-options: DENY`, `strict-transport-security: max-age=31536000;
  includeSubDomains`; `/api*` adds `cache-control: no-store` unless the handler set a public policy;
  `text/html` gets `DOCUMENT_CSP` with the inline theme-script SHA-256 (`THEME_SCRIPT_HASH`, recomputed
  from `index.html` in `security-headers.test.ts`), Turnstile + Cloudflare Insights origins,
  `style-src 'self' 'unsafe-inline'`, `object-src 'none'`, `base-uri 'self'`, `form-action 'self'`,
  `frame-ancestors 'none'`. `withSecurityHeaders` never overwrites an existing header.
- Internal auth: `x-internal-action` + `x-internal-secret` vs `INTERNAL_ACTION_SECRET`, both SHA-256
  digested then `timingSafeEqual`; empty secret → false (fail closed); wrong/missing → 404.
- OAuth: `POST /api/oauth/token` `client_credentials` only (agent key is the client), scopes can only
  shrink, tokens 1 h, stored SHA-256 in the snapshot, 20/min per IP; agent auth accepts `Authorization:
  Bearer` (key or OAuth token), `x-agent-key`, `X-API-Key`; 401 sets `WWW-Authenticate: Bearer
  resource_metadata=…`.
- CSRF posture: sessions are `localStorage` bearer tokens (`x402.session`), no cookies → no cookie CSRF
  surface; every mutation needs an Authorization header or an order/thread token; webhooks sign
  `rawBody`; outbound URLs refuse private ranges and redirects (`safeOutbound.ts`).

### 2.6 Admin and owner surfaces

| Surface | Routes / files | Notes |
| --- | --- | --- |
| Gate | `requirePlatformAdmin` (`apiRouter.ts`), `owner.ts` | Session bearer whose email matches `PLATFORM_ADMIN_EMAIL`, else the owner fallback in `owner.ts`; 401/403; `no-store` |
| Accounts | `GET /v2/admin/accounts`, `AdminAccountsPanel.tsx` | Summary + per-shop payout/visibility/moderation/activity + per-key prefix (never full key) |
| Key revoke | `POST /v2/admin/keys/:id/revoke` | Splices key, revokes OAuth tokens, audits `key.revoke` |
| Fees | `/v2/admin/fees`, `/v2/admin/settings`, `FeeLedgerPanel.tsx`, `FeesPanel.tsx` | Fees routes 404 while `PLATFORM_FEES_ENABLED === false`; settings is read-only deployment facts |
| Store config | `PUT /store` | Merges `pages`/`socialLinks`, strips legacy money keys, audits `store.update` with diff |
| Refunds | `GET /v2/admin/refunds?status=`, `RefundsPanel.tsx` | Queue + counts |
| Orders | `GET /v2/admin/orders`, `/orders/:id`, `/orders/:id/note`, `/orders/:id/nudge` | ≤100 list; note ≤500; nudge emails seller only, never the buyer token |
| Sales | `GET /v2/admin/sales?format=csv` | Ledger projection + `verification: settlementMode()`; CSV `x402-sales.csv` |
| Metered payments | `GET /v2/admin/payments` | DO SQLite rows + daily rollup; path must stay exact |
| Audit | `GET /v2/admin/audit` | 100-row window, `format=ndjson` download |
| Inbox | `/v2/admin/inbox*`, `InboxPanel.tsx` | See §2.7 |
| Reports | `/v2/admin/reports*`, `ReportsTab.tsx` | See §2.8 |
| Moderation | `/v2/admin/shops/:handle/{suspend,restore}`, `/v2/admin/listings/:id/{takedown,restore}` | Audited; refusals audited too |
| Overview | `/v2/admin/funnel`, `/v2/admin/insights`, `OverviewPanel.tsx` | See §2.9 |
| Announce | `POST /v2/admin/notify` | Deduped opt-out-filtered sequential send |
| Telegram | `POST /telegram/webhook` | Owner-only; not in OpenAPI/catalog |

Console tabs (14, `src/utils/paths.ts`): `shop`, `products`, `orders`, `messages`, `fees`, `agents`,
`reports`, `overview`, `ledger`, `inbox`, `accounts`, `refunds`, `platform-orders`, `settings`.

### 2.7 Admin Inbox detail

| Aspect | Behaviour |
| --- | --- |
| Inbound | Email Routing → `email()` → DO `/__inbox` → `parseRawEmail`; 201 stored, 200 duplicate, 500 on failure (so Email Routing retries) |
| Parser | Header unfolding, RFC 2047 B/Q encoded words, base64/quoted-printable, one-level multipart preferring text/plain, `htmlToText`, attachments dropped with a marker; body ≤8000, subject ≤200, addresses ≤320, `size` = raw bytes, id = Message-ID or `msg_…` |
| Bounds | `MAX_MESSAGES = 120` (oldest spliced out); duplicate Message-ID ignored (`added:false`); import slices last 120 |
| Threading | `inboxThreadSubject` strips repeated `Re:/Fwd:/Fw:/Aw:/Sv:`; `inboxThreadId` = `mail_<8-hex FNV-1a>` over `contact\|subject`; backfilled on import |
| List vs detail | `list()` omits bodies, 160-char excerpt; `GET /inbox/:id` returns message + thread and marks inbound read |
| Read / delete | `POST /inbox/:id/read` `{read, thread:true}`; `DELETE /inbox/:id` |
| Reply | `POST /inbox/:id/reply` (`text` ≤20000, subject `Re: …` ≤200, CR/LF stripped) via `sendMail` with `replyTo = supportAddress(...)`; failure → 502 `mail_failed` + audited refusal; success → `recordOutbound` sent copy + audit `inbox.reply` |
| Sent copy | `POST /inbox/:id/sent-copy` (optional `sentAt`), sends nothing, 201, audit `inbox.sent_copy` |
| Notify | `POST /v2/admin/notify` `{subject, text}`; deduped lowercased emails excluding `announcementsOptOut`; sequential; `{recipients, optedOut, sent, failed, transport}`; audit `notify` |
| Logging | `[inbox] stored\|duplicate (N bytes)` only — never subject or body |
| Account view | Owner's `GET /api/auth/notifications` reports unread inbox mail |

### 2.8 Reports, moderation, suspend, takedown

| Aspect | Behaviour |
| --- | --- |
| Intake | `POST /api/v2/market/reports`: `target` `vendor\|product`; `reason` ∈ `not_as_described`, `no_delivery`, `scam_or_fraud`, `prohibited`, `other`; `details` 20–2000; must name a handle, listingId or url; optional shape-checked `reporterEmail`; URL http(s)/same-site only; 5/min/IP |
| Storage | `unshift`ed, cap `MAX_STORED_REPORTS = 200` (oldest dropped); operator emailed via `renderReportEmail` → `supportAddress`; 201 with `notified`; never seeded |
| Queue | `GET /v2/admin/reports?status=open\|closed`; `PATCH /v2/admin/reports/:id` sets `status`, optional `resolution` ≤80, `internalNote` ≤1000; close stamps `closedAt`/`resolvedAt`/`resolvedBy`, reopen clears; audit `report.update` |
| Suspend | `suspendShop(handle, {reason, by})` requires a reason → `moderationStatus:'suspended'`, `moderationReason`, `moderatedAt`, `moderatedBy`; `restoreShop` clears them and **does not** count as activity |
| Takedown | `takeDownListing(id, {reason, by})` → `moderationStatus:'hidden'`; `restoreListing` reverses; hidden listings remain directly resolvable, leave discovery, refused at checkout/purchase with `listing_hidden` |
| Suspended shop effects | Dropped from directory/discovery, `acceptingOrders: false`; existing orders keep working |
| Public projection | No `moderationReason`/`moderatedBy`/`moderatedAt` on public listings; MCP `update_listing` strips `deliveryFile.key` |
| Owner routes | suspend/restore shop, takedown/restore listing — audit success and refusal (`moderationFailure`: 404 `not_found`, else 400) |
| Console | `ReportsTab.tsx`: filters, resolution editor (`no_action`, `listing_removed`, `shop_suspended`, `other`), internal note, quick takedown/suspend with reason, unsafe URL schemes rendered as text |

### 2.9 Analytics

| Surface | Route / module | Contents |
| --- | --- | --- |
| Funnel | `GET /v2/admin/funnel?window=7d\|30d\|all` | Live projection, nothing persisted, no buyer identifiers; `shops`, `orders` (9 counters), `conversion`, `money`, `buyers{human,agent}`, `files`, `boosts`, `topShops` (5) |
| Insights | `GET /v2/admin/insights?window=7d\|30d\|all` | `day` buckets for 7d/30d, `month` for `all`, continuous buckets; `series[]`, `api.agent`, `api.paid`, `api.platform`, `listings.top(8)`, `recentOrders(25)` |
| API traffic | `apiTraffic.ts` | 11 groups × UTC day, `RETAIN_DAYS = 35`, ≥400 = error, pruned on write, flush flag |
| Agent traffic | `agentTraffic.ts` | per key × UTC hour, 35-day retention, `series(keyIds, 'day'\|'week'\|'month')` |
| Site visitors | `siteAnalytics.ts` | RUM GraphQL `rumPageloadEventsAdaptiveGroups` `bot:0`, windows 7d/30d/all(90d), 5-min cache, `lastGood`, 8 s timeout, `SAFE_ID` validation, token redaction, `clearSiteAnalyticsCache`; consumed only by Telegram |
| Overview UI | `OverviewPanel.tsx`, `OverviewCharts.tsx`, `OverviewModals.tsx`, `platform/*` | Window control; 9 sections; `LineChart`/`BarChart`/`DonutChart`; drill modals `ApiModal`, `ListingsModal`, `MoneyModal`, `OrdersModal` |

### 2.10 SEO and crawl surface

| Surface | Behaviour |
| --- | --- |
| Prerender | `scripts/prerender.tsx` after `vite build`: requires empty `#root`, writes `shell.html`, `index.html` (LandingPage + FAQPage), `docs.html` (WebPage + BreadcrumbList), `new.html`, `guides.html`, `guides/<slug>.html` (Article), `legal.html`, `legal/<slug>.html` (WebPage + `dateModified`); JSON-LD `<` escaped; 9 guides, 6 policies |
| SSR | `renderShopPage`, `renderListingPage`, `renderShopsPage`, `renderNewListingsPage`; pure string work; `indexable` from `searchVisible`; `new.html` fallback on API failure |
| Head | `applyDocumentHead` replaces title/description/og/twitter/robots/canonical; `canonicalFor` always `https://x402.website`; `pageMetaFor(route)` in `src/utils/pageMeta.ts` shared with the browser |
| noindex | `/order/:token`, `/messages/:token`, `/login`, `/console`, `/console/<tab>`, every 404 (`notFoundMeta` + `x-robots-tag`), `/status`, `/index.html`, `/shell.html`, `searchVisible:false` shops/listings |
| Sitemap | `/api/v2/market/sitemap.xml` ← `/sitemap.xml`: static pages, guides, policies, discoverable shops, their buyable search-visible listings; `application/xml; charset=utf-8`, `max-age=300` |
| Feed | `/api/v2/market/feed.xml` ← `/feed.xml`: RSS 2.0 of guides newest-first, `atom:link rel=self`, `lastBuildDate`, `pubDate`; `application/rss+xml`, `max-age=300` |
| llms.txt | `/api/v2/market/llms.txt` ← `/llms.txt`: brand, shops, buying steps, docs, discovery links, MCP tool count `PLATFORM_FEES_ENABLED ? 21 : 20`, guides, plans/limits with the 72-hour rule, public API list, paid API, MCP, getting paid |
| IndexNow | `INDEXNOW_KEY` constant in `seo.ts` (public by design), served at `/api/v2/market/indexnow.txt` and `/<key>.txt`; `scripts/indexnow.ts` (`npm run indexnow`, `--dry-run`, `--sitemap <url>`) fetches the sitemap, keeps same-origin `https://x402.website` URLs deduped, POSTs `{host, key, keyLocation, urlList}` to `https://api.indexnow.org/indexnow`, accepts 200/202 |
| robots.txt | Static `public/robots.txt`: `Allow: /`, `Content-Signal: ai-train=no, search=yes, ai-input=yes`, explicit allow for GPTBot, OAI-SearchBot, ChatGPT-User, PerplexityBot, ClaudeBot, Claude-SearchBot, Google-Extended, Applebot-Extended, CCBot, `Sitemap: https://x402.website/sitemap.xml` |
| Markdown | `markdown.ts` `wantsMarkdown`, `htmlToMarkdown`, `estimateTokens`, `markdownResponse`, `varyOnAccept` |
| Shell | `index.html`: static head, inline theme pre-paint script (hash pinned in CSP), `google-site-verification` meta, canonical, OG/Twitter, global `Organization`/`WebSite` JSON-LD; no `<noscript>` |

### 2.11 Email, Turnstile, Telegram, JustAnotherPanel

| Integration | Details |
| --- | --- |
| Mailer | `EMAIL` binding first when `MAIL_FROM` valid; REST fallback `POST /accounts/<id>/email/sending/send` with `CLOUDFLARE_EMAIL_TOKEN` (fallback `CLOUDFLARE_API_TOKEN`); `mailConfig`, `isMailerConfigured`, `maskEmail`; dev console transport; prod fail closed; seams `setMailTransport`, `setMailFetch` |
| Email onboarding | `docs/EMAIL-SETUP.md`: `npx wrangler email sending list\|enable x402.website`; binding in `wrangler.jsonc`; token scope Account · Email Sending · Edit; Email Routing rule for `support@x402.website` → Worker; `npx wrangler tail` proves masked delivery |
| Mail token refresh | `scripts/refresh-mail-token.sh` (`npm run mail:token`): `wrangler whoami`, reads the local wrangler OAuth config (or `WRANGLER_CONFIG`), upserts `CLOUDFLARE_ACCOUNT_ID`, `CLOUDFLARE_EMAIL_TOKEN`, `MAIL_FROM`, `MAIL_FROM_NAME` in gitignored `.env`, `chmod 600`, prints only a truncated token, checks `wrangler email sending list` |
| Turnstile | `turnstileConfigured = TURNSTILE_SECRET !== ''`; server verify on signup/login/forgot/password-reset; fail closed in prod; `setTurnstileVerifier` seam; documented `1x…AA` pass / `2x…AA` fail test keys; front end loads `https://challenges.cloudflare.com/turnstile/v0/api.js?render=explicit` once (`loadTurnstileScript`, `TurnstileWidget` re-renders on theme change) |
| Telegram | `POST /api/telegram/webhook`; constant-time `X-Telegram-Bot-Api-Secret-Token` check vs `TELEGRAM_WEBHOOK_SECRET`; private chat from `TELEGRAM_OWNER_ID` only (others `{"ok":true,"ignored":true}`); plain text; commands `start`, `analytics`, `reports`, `messages`, `help` (+ `/menu`); inline keyboards 7d/30d/all, refresh, submenus, console deep links; metrics from accounts, RUM, sales ledger, orders, reports, inbox |
| Telegram setup | `scripts/telegram-setup.ts` (`npm run telegram:setup [-- --delete]`): validates token shape and secret length ≥16, https webhook URL (default `https://x402.website/api/telegram/webhook`), numeric owner id; `setWebhook` with `secret_token`, `allowed_updates: ['message','callback_query']`, `drop_pending_updates`; `setMyCommands`; `getWebhookInfo`; `redactSecrets` on every line |
| JustAnotherPanel | `JUSTANOTHERPANEL_API_KEY` (dev alias `JAP_API_KEY`) is a Worker secret; `JUSTANOTHERPANEL_SHOP_HANDLE` scopes the shop; `shopFulfillment.ts` driven by the minute cron via `/api/v2/internal/shop-fulfillment`, hourly activity heartbeat, `notifyOperator` on failure; `safeOutbound.ts` enforces public https host, no redirects, timeout, 1 MiB cap |

### 2.12 72-hour activity engine

| Element | Detail |
| --- | --- |
| Constant | `INACTIVITY_WINDOW_MS = 3 * 24 * 60 * 60 * 1000` (`marketplaceStore.ts`) |
| Field / helpers | `lastActiveAt` on `HandleRecord`; `touchActivity`, `touchActivityForOwner` (tests only), `backfillActivity`, `activityFor`, `isShopActive`, `isSuspended`, `isListingTakenDown` |
| `activityFor` shape | `{status: 'active'\|'inactive', lastActiveAt, inactiveSince, inactiveDays, lastActiveAgeSeconds, acceptingOrders, stale}` |
| Counts as activity | session heartbeat `POST /v2/market/my-shop/heartbeat` (30/min key; also refreshes owning-key presence while visible), agent heartbeat `POST /v1/agent/market/heartbeat`, `setPayoutAddress`, `setProfile`, `setAvatarKey`, `setListed`, `setSearchVisible`, `setPinnedListings`, listing `create`/`update`/`setDeliveryFile`/`delete`, seller order `resend`/`fulfill`/`refund`/`decline-refund-request`/`requote`/`clear`, seller shop/order message replies (REST and MCP), hourly shop-fulfilment heartbeat |
| Does not count | buyer views, checkout, confirm, settlement, reviews, reports, refund requests, buyer messages, passive polls, cron health checks, admin reads, crawlers, login/register, boost/credit confirmations |
| Online presence | 15-min window (`PRESENCE_WINDOW_MS`) over owning account's active keys' `lastUsedAt`; any authenticated key REST/MCP call or OAuth exchange refreshes it; visible console heartbeat updates owning key `lastUsedAt`; read-only call refreshes Online only, agent heartbeat `write` refreshes Online + 72 h; no MCP heartbeat tool |
| Visibility | `isDirectoryShop` = listed + search-visible + not suspended + payout set + ≥1 buyable listing (**no activity check**); `isDiscoverableShop = isDirectoryShop && isShopActive` |
| After 72 h | leaves `/shops` discovery rails; appears in `/browse` `inactiveShops`; excluded from sitemap/llms/catalog; new checkout, agent purchase and MCP checkout refuse 409 `shop_inactive`; direct `/@handle`, `/@handle/:listingId` and explicit-handle catalog filters answer 200 with `status:'inactive'`, `stale`, `acceptingOrders:false`, `noindex`; existing orders/refunds/downloads/threads keep working |
| Escrow | Rejected in Part B of `docs/ideas/09-escrow-and-inactive-shops.md`; only a later opt-in capped immutable Base USDC contract considered |

### 2.13 Health, notifications, request ids, logging

| Element | Detail |
| --- | --- |
| `/api/health` | `no-store`; real `marketDb.listShops()` read; 200 `{status:'ok', service:'x402.website', api:'v2'}` or 503 `{status:'degraded', …}`; no counts echoed |
| `/api/status`, `/status` | Worker-level, before DO and assets (see §2.1) |
| `x-request-id` | `requestIdFor` preserves a safe incoming id (`^[A-Za-z0-9._-]{1,80}$`) else a UUID; `attachRequestId` never overwrites; bodies dropped for 204/304 |
| `notifyOperator` | Telegram first when `TELEGRAM_BOT_TOKEN` + `TELEGRAM_OWNER_ID` present (text ≤3500, 10 s timeout, `safeFetchText`), else email to `OPS_ALERT_EMAIL \|\| PLATFORM_ADMIN_EMAIL \|\| supportAddress()` with an HTML-escaped `<pre>`; never throws; `{ok, transport: 'telegram'\|'email'\|'none', error?}` |
| Log prefixes | `[core]`, `[api]`, `[cron]`, `[inbox]`, `[mail]`, `[site-analytics]`, `[telegram]`; no bodies, snapshots, tokens or mail content; slow dispatch >1000 ms |

### 2.14 Design system

| Element | Detail |
| --- | --- |
| Mode | Dark by default; `html[data-theme='light']` re-points the same tokens; no `dark:` utilities anywhere |
| Theme plumbing | `THEME_KEY = 'x402.theme'`, `THEME_ATTRIBUTE = 'data-theme'`, `DEFAULT_THEME = 'dark'`, `currentTheme`/`applyTheme`/`toggleTheme`/`useTheme`; `index.html` inline script duplicates key + attribute before first paint and sets `color-scheme`/`theme-color`; `ThemeSwitch.tsx` footer pill; Turnstile widget re-renders per mode; the standalone 402 paywall in `x402.ts` carries both palettes inline |
| Tokens | `paper`, `paper-raised`, `paper-sunk`, `paper-deep`, `ink`, `ink-soft`, `ink-muted`, `ink-faint`, `ink-invert`, `line`, `line-strong`, `accent`, `accent-fill`, `accent-fill-hover`, `accent-strong`, `on-accent`, `accent-soft`, `accent-ink`, `signal`/`-soft`, `warn`/`-soft`, `danger`/`-soft`, `shadow-lift`; one accent only; colour = status |
| Type | Self-hosted Geist + Geist Mono woff2 in `public/fonts`, preloaded; `.display`, `.stmt-hero`, `.stmt-lede`, `.stmt-h1`, `.stmt-h2`, `.stmt-num`; no external font/icon CDN (`lucide-react` inline SVG) |
| Primitives | `.card`, `.panel`, `.panel-sunk`, `.btn` (+`-primary`, `-ghost`, `-ink`, `-sm`), `.field`/`.console-field`, `.chip` (+`-accent`, `-signal`, `-warn`, `-danger`), `.pill`, `.micro`, `.eyebrow`, `.rule`, `.hatch`; halved radius scale; no shadows except `shadow-lift`; ink block `bg-paper-deep` + `text-ink-invert` |
| Known gotcha | A filled accent surface is `accent-fill` + `on-accent` (`bg-accent` with white text is a documented contrast bug) |
| Brand | `src/utils/brand.ts` `BRAND` (name, eyebrow, metaTitle, metaDescription, tagline, description, discoveryIntro, manifestDescription, `retired` copy, `legacyNames`) |
| Drift | `DESIGN.md` §4–5, §7–8 are historical (2025-08 graphite build); §6.2 wrongly says there is no `/console` route |

---

## 3. Bindings, vars, secrets and env names (no values)

**Production `wrangler.jsonc`** — Worker `x402-shop`, `main worker/index.ts`, `compatibility_date
2025-10-01`, `compatibility_flags: ["nodejs_compat"]`, `observability.enabled: true`, assets `./dist`
(binding `ASSETS`, `not_found_handling: single-page-application`, `html_handling: "none"`,
`run_worker_first: ["/*"]`), DO binding `API_CORE` class `ApiCore`, migration `v1 new_sqlite_classes:
["ApiCore"]`, `send_email: [{ name: EMAIL }]`, R2 `DELIVERY_FILES` → `x402-delivery-files`, cron
`* * * * *`, routes `x402.website/*` and `www.x402.website/*` (zone `x402.website`).

**Public vars** (values are deployment-specific — do not copy): `NODE_ENV`, `SEED_DEMO_DATA`,
`VITE_TURNSTILE_SITE_KEY`, `MAIL_FROM`, `MAIL_FROM_NAME`, `JUSTANOTHERPANEL_SHOP_HANDLE`,
`TELEGRAM_OWNER_ID`, `CLOUDFLARE_ACCOUNT_ID`, `CLOUDFLARE_RUM_SITE_TAG`.

**Staging `wrangler.staging.jsonc`** — Worker `x402-shop-staging`, `workers_dev: true`, its own DO and
migration, assets `./dist`, **no routes, no `send_email`, no `r2_buckets`, no `triggers`**; vars add
`STAGING_SEED_DEMO: "1"` and `STAGING_DEMO_INACTIVE: "1"` next to `NODE_ENV: "production"` and
`SEED_DEMO_DATA: "0"`.

**Worker secrets** (set with `npx wrangler secret put <NAME>`):

| Name | Purpose | Fail-closed behaviour |
| --- | --- | --- |
| `TURNSTILE_SECRET` | Turnstile siteverify | production signup/login/reset fail closed |
| `CLOUDFLARE_EMAIL_TOKEN` (fallback `CLOUDFLARE_API_TOKEN`) + `CLOUDFLARE_ACCOUNT_ID` | REST mail fallback | production mail 502 `mail_failed` / `mailer_not_configured` |
| `INTERNAL_ACTION_SECRET` | cron → `/v2/internal/*` | cron skips with a warning; internal routes 404 |
| `X402_PAY_TO` | paid `/api`, boosts, credits, platform fee | 503 on paid paths; boosts `available:false` |
| `X402_FACILITATOR_URL` | gasless EIP-3009 | onchain-transfer only; signed authorisations refused with a 402 |
| `X402_OFFER_RECEIPT_JWS_KEY` (+ `X402_OFFER_RECEIPT_KID`, `X402_OFFER_RECEIPT_INCLUDE_TX`) | offer/receipt JWS + `did.json` | `did.json` 404, unsigned responses |
| `JUSTANOTHERPANEL_API_KEY` (dev alias `JAP_API_KEY`) | auto fulfilment | fulfilment unavailable |
| `TELEGRAM_BOT_TOKEN`, `TELEGRAM_WEBHOOK_SECRET` | owner Telegram bot | webhook dead; `notifyOperator` falls back to email |
| `CLOUDFLARE_ANALYTICS_API_TOKEN` | RUM visitor numbers | reported unavailable |
| NOWPayments names (`NOWPAYMENTS_API_KEY`, `NOWPAYMENTS_IPN_SECRET`, `NOWPAYMENTS_PUBLIC_KEY`, `NOWPAYMENTS_EMAIL`, `NOWPAYMENTS_PASSWORD`) | reserved XMR boost rail (placeholders in `.env.example`) | not wired in current code paths |

**Optional non-secret env overrides**: `PLATFORM_ADMIN_EMAIL`, `PLATFORM_SUPPORT_EMAIL`,
`OPS_ALERT_EMAIL`, `MAIL_FROM`, `MAIL_FROM_NAME`, `MAIL_REPLY_TO`, `PUBLIC_ORIGIN`, `APP_ORIGIN`,
`APP_URL`, `BASE_RPC_URL`, `ETH_RPC_URL`, `SETTLEMENT_CONFIRMATIONS`, `X402_PLAN_TIER` (tests), `PORT`,
`DISABLE_HMR`, `DEPLOY_WITH_API_TOKEN`, `WRANGLER_CONFIG`.

**Env indirection (`src/server/env.ts`)**: `setBindings(env)` first; `binding(name)` / `envValue(name)`
(binding wins, trimmed); `envFlag`; `isDevelopment()` = anything not `production`; `seedDemoData()` =
explicit `SEED_DEMO_DATA` wins, else `isDevelopment()`.

**Endpoints (`src/server/endpoints.ts`)**: origin = `PUBLIC_ORIGIN || APP_ORIGIN` else
`https://x402.website` — **never** the Host header. Exports `API_ORIGIN`, `API_BASE`, `MARKET_API_URL`,
`AGENT_API_URL`, `SIGNUP_URL`, `HEALTH_PATH/URL`, `DOCS_URL`, `ACP_URL`, `API_CATALOG_PATH/URL`,
`OPENAPI_PATH/URL`, `X402_MANIFEST_PATH/URL`, `DID_PATH/URL`, `AUTH_MD_PATH/URL`.

**`.env.example` names** (placeholders only; `.env` is gitignored and must never be copied):
`APP_URL`, `BASE_RPC_URL`, `SETTLEMENT_CONFIRMATIONS`, `ETH_RPC_URL`, `PLATFORM_ADMIN_EMAIL`,
`TURNSTILE_SECRET`, `VITE_TURNSTILE_SITE_KEY`, `CLOUDFLARE_ACCOUNT_ID`, `CLOUDFLARE_EMAIL_TOKEN`,
`MAIL_FROM`, `MAIL_FROM_NAME`, `MAIL_REPLY_TO`, `X402_PAY_TO`, `X402_FACILITATOR_URL`,
`X402_OFFER_RECEIPT_JWS_KEY`, `X402_OFFER_RECEIPT_KID`, `X402_OFFER_RECEIPT_INCLUDE_TX`,
`NOWPAYMENTS_*`, `TELEGRAM_BOT_TOKEN`, `TELEGRAM_WEBHOOK_SECRET`, `TELEGRAM_OWNER_ID`,
`CLOUDFLARE_ANALYTICS_API_TOKEN`, `CLOUDFLARE_RUM_SITE_TAG`, `JUSTANOTHERPANEL_API_KEY`,
`JUSTANOTHERPANEL_SHOP_HANDLE`.

---

## 4. Commands

| Command | Effect |
| --- | --- |
| `npm install` | install dependencies |
| `npm run dev` | Vite on `:3000` (`--host=0.0.0.0`); API router + discovery middleware mounted; `PUBLIC_ORIGIN=http://localhost:<port>` set unless overridden; `DISABLE_HMR=true` disables HMR |
| `npm run build` | `vite build` then `tsx scripts/prerender.tsx` (fails if `dist/index.html` has no empty `#root`; writes `shell.html` + prerendered pages + JSON-LD) |
| `npm start` | `tsx server.ts` — Express host serving `dist/` and `/api`; `PORT` default 3000 |
| `npm run preview` | `vite preview` |
| `npm run clean` | `rm -rf dist server.js` |
| `npm run lint` | `tsc --noEmit` |
| `npm test` | 41 chained `tsx` suites (one process at a time) |
| `npm run deploy` | `bash scripts/deploy.sh` — unsets `CLOUDFLARE_API_TOKEN` unless `DEPLOY_WITH_API_TOKEN=1`, preflights `wrangler whoami` **before** the build, `npm run build`, `npx wrangler deploy "$@"` |
| `npm run deploy:staging` | `bash scripts/deploy-staging.sh` — build + `wrangler deploy -c wrangler.staging.jsonc` (always unsets `CLOUDFLARE_API_TOKEN`) |
| `npm run indexnow [-- --dry-run] [-- --sitemap <url>]` | submit the sitemap to IndexNow |
| `npm run mail:token` | refresh the local `.env` mail credential from the wrangler OAuth session |
| `npm run telegram:setup [-- --delete]` | configure/remove the Telegram webhook + command list |
| `npx tsx scripts/restore-backup.ts <file>` | validate a backup JSON (dry run, exit 1 on invalid) |
| `node scripts/check-citations.mjs <docs…>` | validate `path:line` citations in docs |
| `npx tsx <any *.test.ts>` | run one suite — required for the three outside `npm test` |
| `npx wrangler login` | OAuth session required for deploys |
| `npx wrangler secret put <NAME>` | set a Worker secret |
| `npx wrangler tail` | live worker logs (masked mail log) |
| `npx wrangler email sending list\|enable x402.website` | verify/onboard the sending domain |
| `npx wrangler r2 object get` | retrieve a backup or manifest from R2 |

`scripts/deploy.sh` exists because an exported `CLOUDFLARE_API_TOKEN` (the narrow mailer token) silently
takes precedence over the `wrangler login` OAuth session and produces a misleading "No access to the
specified service" failure. It removes that variable **for the wrangler process only** and checks
`wrangler whoami` before the ~15 s build.

---

## 5. Deploy and dev workflow

### 5.1 Production

1. `npx wrangler login` — the OAuth session owns the Workers script, the zone and Email Sending.
2. `npm run deploy` → token unset → `wrangler whoami` preflight → build + prerender → `wrangler deploy`.
3. Post-deploy: `GET /api/status` + `/status`; crawl the sitemap URLs; verify `x-request-id` on a
   document and an API response; `npx wrangler tail` for `[api]`/`[core]`/`[cron]` lines.
4. Outside wrangler config: Email Sending domain onboarding, Email Routing rule for
   `support@x402.website` → Worker, zone Web Analytics (RUM) enabled, Worker secrets via
   `wrangler secret put`.

### 5.2 Staging

`npm run deploy:staging` → Worker `x402-shop-staging`, `workers_dev: true`, no custom routes, own DO.
Demo catalog is seeded by `STAGING_SEED_DEMO=1` (`marketDb.ensureDemoSeed()`), and
`STAGING_DEMO_INACTIVE=1` backdates one shop's `lastActiveAt` by 10 days so the directory renders an
inactive shop. No R2, no EMAIL, no cron: backups, hosted file uploads (no dev memory fallback because
`NODE_ENV=production`), outbound mail and the boost watcher do not work there.

### 5.3 Local

1. `cp .env.example .env`, fill local values (gitignored, mode 600). `npm run mail:token` can write the
   mail credential.
2. Turnstile: the documented test keys work locally (`1x…AA` always passes, `2x…AA` always fails); the
   server still requires a token value.
3. `npm run dev` (Vite `:3000`, API router at `/api`, discovery documents on-box with
   `PUBLIC_ORIGIN=http://localhost:<port>`).
4. Optional `npm run build && npm start` to exercise the production-like Express host (`PORT` to move it).
5. Dev-only affordances (only when `NODE_ENV !== 'production'`): console mail transport,
   `devCode`/echoed verification codes, dummy Turnstile secret, in-memory R2 fallback for delivery
   files, unverified settlement mode (`verified: false`), demo seed data unless `SEED_DEMO_DATA=0`.
6. **Edge safety**: the Worker refuses `/api/*` and the pretty machine paths with 500
   `{code:'not_configured'}` unless `NODE_ENV === 'production'`, and both wrangler configs set
   `NODE_ENV=production`.

**Node hosts mount the same router.** `server.ts` and the Vite plugin both serve discovery documents
through a shared `serveDiscovery()` (pretty paths dispatched into `apiRouter`, `AUTH_MD_PATH`,
`OPENAPI_PATH`, `X402_MANIFEST_PATH`, `/.well-known/acp.json`, `API_CATALOG_PATH`, both protected-resource
shapes, `OAUTH_AS_PATH`, `/.well-known/did.json`, JSON 404 for other `/.well-known/*`), mount
`apiTraffic.record` at `/api` **before** the body parser (so malformed requests still count), use
`express.json({ limit: '8mb' })` (plus `urlencoded` in the Vite plugin), answer unmatched `/api/*` with
JSON 404 `not_found`, and map a JSON parse error in `/api` to 400 `{error:'invalid JSON body',
code:'invalid'}`. `server.ts` serves `dist/` at `/app` and `/` with an `index.html` fallback.

**Ship gate**: `npm run lint` → `npm test` → `npm run build` (the OWASP audit used exactly this trio).
After touching worker, snapshot, shim, headers, SEO or admin routes, also run
`npx tsx src/server/ops.test.ts` and `npx tsx src/server/apiTraffic.test.ts`.

---

## 6. Safety invariants (with their reasons)

1. **`installLedger()` before `applySnapshot()`** — the SQLite payment ledger must exist before state
   restore so adoption of legacy receipts is idempotent and the replay guard is live.
2. **Write-then-respond** — a write that cannot persist answers 503 `storage_unavailable`; a 201 must be
   durable. Reads never persist except the ≤1/min traffic flush and download entitlements (a GET that
   consumes a delivery unit).
3. **Snapshot budget** — compact disposable public sections oldest-first to ≤110 KiB; warn >100 KiB,
   error >128 KiB; never trim auth, shops, listings, orders, fees, boosts or OAuth.
4. **Bound public-writable surfaces on entry** — reports 200, inbox 120 × 8 KB / 200-char subject, shop
   messages 1000 threads × 100 messages × 2000 chars, reviews, audit 100, traffic 35 days, MCP batch 32,
   request bodies 1 MiB (8 MiB uploads).
5. **The guard fails open; the policy fails closed** — document existence checks serve the page on an API
   error; `INTERNAL_ACTION_SECRET`, `TURNSTILE_SECRET`, `X402_PAY_TO` and mail config all fail closed.
6. **No secrets in the browser bundle** — `owner.ts` is server-only; full keys only for the owner's own
   session; hidden nav/tabs are cosmetic, `requirePlatformAdmin` is the gate.
7. **Never log secrets or content** — no request bodies, snapshots, mail bodies/subjects, tokens; errors
   summarized by name; the mail log carries a masked recipient and subject only.
8. **Scheduling is not an open webhook** — the cron only calls secret-guarded `/v2/internal/*` routes; the
   DO's `/__snapshot` and `/__inbox` are reachable only through the Worker binding.
9. **Deploy hygiene** — token unset for wrangler calls, OAuth preflight before the build, staging is a
   separate Worker with no routes; production is protected by `SEED_DEMO_DATA=0` plus
   `applySnapshot`'s `clearDemoConfig()`.
10. **Money is never held** — sales are buyer→seller; `PLATFORM_FEES_ENABLED = false` hides fee routes
    (404); admin routes read/annotate/hide only; owner settings are read-only deployment facts.
11. **Support mail stays in the Worker** — no forwarding to a personal mailbox, attachments dropped with
    a marker, replies plain text.
12. **SEO hard rules** — canonical always `https://x402.website`; unknown documents 404 with `noindex`;
    `.html` aliases 301; unknown `/.well-known/*` and dotted assets are JSON 404s; `Vary: Accept` on
    documents; inline script allowed only by its recomputed SHA-256 hash.
13. **Never reproduce config values** — name bindings, vars and secrets; never paste values, `.env`
    contents, tokens, account identifiers or addresses into docs, tickets or skills.
14. **Verify against the source, not the prose** — `README.md`, `ARCHITECTURE.md` and `DESIGN.md` lag the
    code in several places (see §12).

---

## 7. Constants quick reference

| Thing | Value | File |
| --- | --- | --- |
| Snapshot version | 19 | `src/server/snapshot.ts` |
| Snapshot warn / budget / hard limit | 100 KiB / 110 KiB / 128 KiB | `worker/index.ts`, `snapshot.ts` |
| Snapshot key | `state` | `worker/index.ts` |
| Traffic retention | 35 days | `apiTraffic.ts`, `agentTraffic.ts` |
| Backup cadence / retention | ≥15 min / 48 objects | `worker/index.ts`, `backup.ts` |
| Backup prefixes | `backups/`, `backups/manifest.json` | `backup.ts` |
| Audit sink prefix | `audit/entries/` | `auditSink.ts` |
| Body limits | 1 MiB default, 8 MiB upload routes | `expressShim.ts` |
| Audit window | 100 rows | `adminAudit.ts` |
| Reports stored | 200 | `apiRouter.ts` |
| Inbox | 120 messages, 8000-char body, 200-char subject | `inbox.ts` |
| Inactivity window | 72 h | `marketplaceStore.ts` |
| Session TTL | 12 h | `auth.ts` |
| Verification / reset code | 6 digits, 10 min, 5 attempts; resend 5/h | `auth.ts` |
| TOTP | SHA1, 6 digits, 30 s, ±1 step; lockout 5 failures / 15 min; 10 recovery codes | `totp.ts`, `auth.ts` |
| Rate-limit window | 60 s sliding, in-memory | `plans.ts` |
| Plans | free 10/10/1/60; pro 250/250/3/600 | `plans.ts` |
| Platform fee | 1 % configured, **disabled** (`PLATFORM_FEES_ENABLED = false`) | `src/utils/fees.ts` |
| Hosted file | delivery ≤5 MiB, URL TTL 300 s, entitlement 30 d / 10 downloads; avatar ≤512 KiB | `deliveryFiles.ts` |
| Order caps | quote TTL 30 min, 2 renewals, 100 open orders, 5 open quotes/caller, 2000 orders, idempotency key ≤128 | `marketCommerce.ts` |
| Messages / reviews | 1000 threads × 100 messages × 2000 chars; 2000 reviews × 1000 chars | `shopMessages.ts`, `shopReviews.ts` |
| Boosts | quote TTL 30 min, 50 open quotes, 500 records | `boosts.ts` |
| MCP | 21 defined, 20 active with fees off, batch 32, anon 60 read / 20 write per min | `mcp.ts`, `requestLimits.ts` |
| Delivery / avatar limits | see above | `deliveryFiles.ts` |
| Audit entry detail cap | 120 chars; UA 200 | `adminAudit.ts` |
| MCP / agent default rate | key default 120/min; effective `min(key limit, plan limit)` | `apiRouter.ts`, `plans.ts` |
| Safe incoming request id | `^[A-Za-z0-9._-]{1,80}$` | `ops.ts` |
| Slow dispatch warning | >1000 ms | `worker/index.ts` |
| Inline CSP hash | recomputed from `index.html` in `security-headers.test.ts` | `securityHeaders.ts` |
| IndexNow key | fixed constant (public by design, served at `<key>.txt`) | `seo.ts` |
| Support address | `support@x402.website` (role address) | `owner.ts` |

---

## 8. File-by-file module breakdown

### 8.1 Root, build and config

| File | Role |
| --- | --- |
| `package.json` | `type: module`; scripts `dev`, `build`, `start`, `preview`, `clean`, `lint`, `test`, `indexnow`, `mail:token`, `telegram:setup`, `deploy`, `deploy:staging`. Deps: React 19, Vite 6, Tailwind 4 (`@tailwindcss/vite`), `recharts`, `lucide-react`, `motion`, `qrcode.react`, `react-markdown` + `remark-gfm`, `canvas-confetti`, `express` 4, `dotenv`; dev: `tsx`, `typescript ~5.8`, `@types/express\|node`, `esbuild`, tailwind, postcss/autoprefixer |
| `tsconfig.json` | ES2022, `bundler` resolution, `jsx: react-jsx`, `noEmit`, `@/*` path alias, `allowImportingTsExtensions`, `isolatedModules`, `skipLibCheck` |
| `wrangler.jsonc` | See §3 |
| `wrangler.staging.jsonc` | See §3 |
| `.env.example` | Documented local config names + Turnstile test keys (placeholders, never real values) |
| `.gitignore` | `node_modules/`, `.wrangler/`, `build/`, `dist/`, `coverage/`, `.DS_Store`, `*.log`, `.env*` with `!.env.example` |
| `index.html` | Shell head, inline theme pre-paint script, `google-site-verification` meta, canonical, OG/Twitter, global `Organization`/`WebSite` JSON-LD, Geist preload |
| `vite.config.ts` | Vite 6 config; dynamic `PUBLIC_ORIGIN` for dev; embedded Express API middleware plugin (discovery + `/api` + traffic + 8mb JSON + urlencoded + JSON 404 + 400 parse handler); `manualChunks` vendor split; `@` alias; `DISABLE_HMR` toggle |
| `server.ts` | Node/Express production-like host (`npm start`): discovery middleware, traffic recorder, 8mb JSON, router at `/api`, JSON 404, parse → 400, static `dist` at `/app` and `/`, SPA fallback, `PORT` |
| `README.md`, `ARCHITECTURE.md` | Product/architecture prose — **stale in the places listed in §12** |
| `DESIGN.md` | Design system + historical graphite sections (§4–5, §7–8 superseded; §6.2 wrong about `/console`) |

### 8.2 Worker

| File | Role |
| --- | --- |
| `worker/index.ts` (803 lines) | Minimal local TS types for DO/Email; `Env`; `ApiCore` (constructor restore/migrate/ledger/staging seed; `fetch` internal endpoints + dispatch + traffic + write persistence + flush + 503 on failed write + slow log; `deliver` inbox; `installLedger`; `persist` compaction + warn); default `scheduled()` (boost-watch, shop-fulfillment, backup) and `email()`; `fetch()` status probes, wrapper headers, `x-request-id`, `Link: api-catalog`, `deliver()` ladder; `statusPayload`; `didJsonDocument`; `marketLookup`; `CANONICAL_MACHINE_PATHS`; `SNAPSHOT_KEY`; `SNAPSHOT_WARN_BYTES` |

### 8.3 `src/server` — platform and ops modules

| File | Role |
| --- | --- |
| `env.ts` | `setBindings`, `binding`, `envValue`, `envFlag`, `isDevelopment`, `isProduction`, `seedDemoData` |
| `endpoints.ts` | Promised URL constants; origin never from the Host header |
| `internalAuth.ts` | `internalActionSecret`, `internalRequestHeaders(action)`, `isInternalRequest` (digest + `timingSafeEqual`) |
| `securityHeaders.ts` | `DOCUMENT_CSP`, `THEME_SCRIPT_HASH`, `securityHeaders(contentType, isApi)`, `withSecurityHeaders` |
| `routeGuard.ts` | `Lookup`, `Resolved`, `documentExists`, `resolveDocument` |
| `requestLimits.ts` | `RATE_LIMITS`, limiter instances, `clientIp`, `hashKey`, `emailBucketKey`, `resetRateLimitersForTests` |
| `snapshot.ts` | `SNAPSHOT_VERSION`, `Snapshot`, `takeSnapshot`, `applySnapshot`, `purgeDemoContent`, `legacySpentReceipts`, `snapshotBytes`, limits/budget constants, `compactSnapshotForStorage` + trimmers (`dropOldest`, `trimArraySection`, `trimThreadMessages`, `dropOldestSlots`, `trimTrafficSection`), `describeSnapshot` |
| `backup.ts` | `BACKUP_PREFIX`, `MANIFEST_KEY`, `BACKUP_RETENTION`, `backupTimestamp`, `createBackupSnapshot`, `restoreDryRun`, `latestBackupManifest`; never throws |
| `auditSink.ts` | `auditObjectKey`, `writeAuditEntryToR2`, `listRecentAuditFromR2` (read helper unused by routes) |
| `adminAudit.ts` | `AuditEntry`, `AdminAudit` (bounded, newest-first, `MAX_ENTRIES = 100`, list clamp, reset/export/import), `stub`, `auditDb` |
| `apiTraffic.ts` | `ApiGroup`, `apiTrafficGroup`, `ApiTraffic` (record/prune/hasChanged/markFlushed/export/import/clear/size), `RETAIN_DAYS`, singleton |
| `agentTraffic.ts` | Per-key hourly counters, 35-day retention, `series()`, totals/errorRate, export/import, singleton |
| `siteAnalytics.ts` | RUM GraphQL client: `AnalyticsWindow`, `SiteVisitorStats`, `fetchSiteVisitors`, 5-min cache, `lastGood`, 90-day cap, strict parser, token redaction, `clearSiteAnalyticsCache` |
| `ops.ts` | `notifyOperator`, `requestIdFor`, `attachRequestId` |
| `owner.ts` | Owner/support address constants, `isPlatformOwner`, `supportAddress`; **server-only** |
| `seo.ts` | `INDEXNOW_KEY` |
| `head.ts` | `canonicalFor`, `applyDocumentHead`, `prerenderedAsset`, `htmlAlias`, `applyDocumentBody`, `rewriteDocument`, `isDocumentRequest` |
| `marketSsr.ts` | `renderShopPage`, `renderListingPage`, `renderShopsPage`, `renderNewListingsPage` + JSON-LD builders; `escapeHtml`/`escapeJson` |
| `markdown.ts` | `decodeEntities`, `htmlToMarkdown`, `estimateTokens`, `wantsMarkdown`, `appendVary`, `markdownResponse`, `varyOnAccept` |
| `expressShim.ts` | Express subset + `ShimResponse`, `dispatch`, `bodyLimitForPath`, `readTextWithLimit`, `BodyTooLargeError`, `readRequestBody`, `createRouter`; `DEFAULT_BODY_LIMIT_BYTES`, `UPLOAD_BODY_LIMIT_BYTES` |
| `inbox.ts` | `parseRawEmail`, bounded store, `inboxThreadSubject`, `inboxThreadId`, `list`, `recordOutbound` |
| `mailer.ts` | `mailConfig`, `isMailerConfigured`, `maskEmail`, binding → REST → console transport, retries, seams |
| `safeOutbound.ts` | `OutboundError`, `MAX_RESPONSE_BYTES`, `DEFAULT_OUTBOUND_TIMEOUT_MS`, `checkPublicHost`, `validateOutboundUrl`, `safeFetchText`, `safeFetchJson` |
| `telegram.ts` | Webhook validation, commands/views/keyboards, dashboard formatter, `handleTelegramWebhook` |
| `plans.ts` | `PLAN_LIMITS`, `limitsFor`, `upgradeLimitsFor`, `planLimitBody`, `RATE_WINDOW_MS`, `RateLimiter`, `agentRateLimiter` |
| `auth.ts` | Accounts: scrypt hashes, constant-time compare, Turnstile verify (fail closed in prod, seams), 12 h sessions as `tokenHash`, verification codes, resend caps, TOTP (RFC 6238, replay guard, recovery codes, lockout, failure-map cap 500), password reset/change, announcements opt-out, pruning |
| `handles.ts` | `HANDLE_MIN`/`HANDLE_MAX`, reserved list, normalisation |
| `marketplaceStore.ts` | Activity (`INACTIVITY_WINDOW_MS`, `touchActivity`, `backfillActivity`, `activityFor`, `isShopActive`), moderation (`suspendShop`, `restoreShop`, `takeDownListing`, `restoreListing`, `isSuspended`, `isListingTakenDown`), visibility (`isListed`, `isSearchVisibleShop`, `isDirectoryShop`, `isDiscoverableShop`, `isBuyableListing`), payout, profile, listings CRUD/limits, `ensureDemoSeed`, `purgeSeedContent`, `listShops`, `exportState`/`importState` |
| `marketCommerce.ts` | Orders, deliverables, reviews, quotes, idempotency, `shop_inactive` gate; `CHALLENGE_TTL_MS`, `MAX_QUOTE_RENEWALS`, `MAX_OPEN_ORDERS`, `MAX_OPEN_QUOTES_PER_CALLER`, `MAX_ORDERS`, `IDEMPOTENCY_KEY_MAX_LENGTH` |
| `apiRouter.ts` (7284 lines) | 134 route registrations + helpers: store/legacy routes, agent keys, OAuth token, my-shop (+heartbeat), paid root `GET /api`, `/v1` 308, market reads/writes, sitemap/feed/llms/indexnow/health, agent routes with `agentAuthMiddleware(scope)`, admin routes (`requirePlatformAdmin`), internal routes, MCP mount, fees (gated), boosts/credits, Telegram webhook, auth routes |
| `apiCatalog.ts` | RFC 9727 linkset (`API_CATALOG_LINK`, `apiCatalogResponse`) |
| `acp.ts` | Agentic Commerce Protocol discovery response |
| `openapi.ts` (2400 lines) | OpenAPI 3.1 document |
| `x402Manifest.ts` | `/.well-known/x402.json` |
| `authMd.ts` | `/auth.md` |
| `oauth.ts` | Protected-resource + AS metadata, token endpoint support, `oauthTokens` store |
| `offerReceipt.ts` | Signed offer/receipt JWS (ES256 P-256), `offerReceiptDidDocument` |
| `x402.ts` (1171 lines) | x402 v2 wire format, 402 paywall markup, facilitator calls, offer/receipt attachment |
| `settlement.ts` | Base USDC receipt verification, `settlementMode` |
| `paymentIdentifier.ts` | x402 `payment-identifier` idempotency extension |
| `salesLedger.ts`, `feeLedger.ts`, `payments/ledger.ts` | Sales projection, fee receivable projection, metered SQLite ledger (`SqliteLedgerStore`, `adoptLegacyReceipts`, `installLedgerStore`, `dailyTotals`, `listRecent`) |
| `shopMessages.ts`, `shopReviews.ts` | Message threads and vendor reviews with their caps |
| `boosts.ts`, `boostWatcher.ts`, `boostAssets.ts` | Boost tiers, credit packs, quotes, watcher, accepted assets/pricing |
| `justAnotherPanel.ts`, `shopFulfillment.ts` | JAP client, post-settlement fulfilment, hourly activity heartbeat, `notifyOperator` on failure |
| `orderMail.ts`, `orderWebhooks.ts` | Best-effort order emails (buyer never loses, seller mail never carries the buyer token) and HMAC-SHA256 order webhooks (`order.paid\|delivered\|refunded\|refund_requested`, 5 s timeout, redirects refused, private-IP literal block) |
| `mcp.ts` (1862 lines) | MCP JSON-RPC server; 21 defined tools, `my_fees` hidden while fees disabled → 20 active; `MAX_BATCH = 32`; tool annotations; public tools anon-limited |
| `browseRank.ts` | Pure browse ranking (boost bonus, day jitter, shop diversification) |
| `deliveryFiles.ts` | R2 delivery/avatar files, signed URLs, entitlements, `deliveryBucket()` with dev memory fallback |
| `totp.ts`, `agentCredentials.ts` | TOTP primitives; shared REST/MCP credential resolution |

### 8.4 Types and data

| File | Role |
| --- | --- |
| `src/types/marketplace.ts` | Listing, handle, activity, moderation types |
| `src/types/marketCommerce.ts` | Orders, snapshots, commerce error types |
| `src/types/store.ts` | Legacy store/product/order shapes |
| `src/data/guides.ts` | 9 guides + `guideBySlug` (drives prerender and sitemap) |
| `src/data/policies.ts` | 6 policies + `policyBySlug` |
| `src/data/exampleShop.ts`, `initialData.ts`, `listingTemplates.ts` | Landing example, seeded store config, 4 starter templates |

### 8.5 `src/utils`

| File | Role |
| --- | --- |
| `paths.ts` | Dependency-free route parser + hrefs: `CONSOLE_TABS` (13), `Route` union, regexes, `routePath`, `decodePath`, `withBase`, `parseRoute`, `hrefFor*` |
| `route.ts` | SPA wrapper adding the `refunds` tab, `navigate()` (pushState/replaceState + `x402:route` + scroll top), `useRoute()` |
| `pageMeta.ts` | `SITE_URL`, `BASE_TITLE`/`BASE_DESCRIPTION`, `PageMeta`, `formatUsd`, `shopPageMeta`, `listingPageMeta`, `notFoundMeta`, `isMissingStaticRoute`, `pageMetaFor` |
| `seo.ts` | Client `setPageMeta`, `setJsonLd(id, payload)` keyed by `data-seo` |
| `brand.ts` | `BRAND` + retired copy / `legacyNames` |
| `theme.ts` | Theme contract (`THEME_KEY`, `THEME_ATTRIBUTE`, `DEFAULT_THEME`, `currentTheme`/`applyTheme`/`toggleTheme`/`useTheme`) |
| `turnstile.ts` | Script loader (`TURNSTILE_SCRIPT`, single promise, `clearTurnstileGlobal`) |
| `session.ts` | `SESSION_KEY = 'x402.session'`, `sessionToken()`, `authHeaders(extra)` |
| `fees.ts` | `PLATFORM_FEE_PERCENT`, `PLATFORM_FEES_ENABLED`, `effectivePlatformFeePercent`, `splitFee`, `USDC_DECIMALS`, `usdToMicro`, `microToUsd`, `feeBps`, `feeMicroFor`, `microSplit` |
| `report.ts` | Report modal event bus |
| `shopMessages.ts`, `marketApi.ts` (2130 lines) | Message helpers; typed API client used by the SPA |

### 8.6 `scripts/`

| File | Role |
| --- | --- |
| `deploy.sh` | Production deploy (token unset, `whoami` preflight, build, `wrangler deploy "$@"`) |
| `deploy-staging.sh` | Staging deploy against `-c wrangler.staging.jsonc` |
| `restore-backup.ts` | Backup validator (`restoreDryRun`), prints summary/errors, exit code |
| `prerender.tsx` | Build-time prerender + `shell.html` + JSON-LD |
| `indexnow.ts` + `indexnow.test.ts` | IndexNow submission helper + pure tests |
| `telegram-setup.ts` | Telegram webhook/commands CLI with secret redaction |
| `refresh-mail-token.sh` | Writes the local `.env` mail credential from the wrangler OAuth session |
| `check-citations.mjs` | Validates `path:line` citations in given docs |

### 8.7 Components (platform and console focus)

| File | Role |
| --- | --- |
| `src/App.tsx` | Shell: route switch, auth bootstrap, `setPageMeta`/`setJsonLd` sync per route, report modal host, console mount/tab sync to `/console/<tab>`, signed-out console → sign-in, 404 |
| `admin/AdminDashboard.tsx` | Console shell: 14 tabs (incl. owner `platform-orders`), rail groups (Selling / Money / Agents / The platform), deep-link tab state, seller heartbeat (one request / 10 min while visible; refreshes 72h activity and owning-key Online presence), owner `View as` merchant toggle, fee-tab hiding, scroll affordance |
| `admin/OverviewPanel.tsx`, `OverviewCharts.tsx`, `OverviewModals.tsx` | Owner Overview: funnel + insights fetch, window control, 9 sections, 3 chart primitives, 4 drill modals |
| `admin/platform/*` | `PlatformPage`, `PlatformControls`, `PlatformStates`, `index` — shared desk primitives |
| `admin/InboxPanel.tsx` | Threaded inbox, reply, sent-copy view, read/unread, delete |
| `admin/ReportsTab.tsx` | Reports queue, resolution editor, internal note, takedown/suspend quick actions |
| `admin/AdminAccountsPanel.tsx` | Accounts/shops/keys/audit/NDJSON export, suspend/restore, key revoke |
| `admin/RefundsPanel.tsx` | Refund queue, order detail, admin note, seller nudge |
| `admin/FeeLedgerPanel.tsx`, `FeesPanel.tsx` | Owner fee book (hidden while fees disabled) / seller fees owed |
| `admin/OrdersPanel.tsx` | Seller orders + order-scoped chat + fulfil/resend/refund actions |
| `admin/MyShopPanel.tsx` (4313 lines) | Seller profile, payout, visibility, listing editor, orders, buyer brief |
| `admin/ProductsPanel.tsx` | Product catalog + editor (draft/publish, upload, serials) |
| `admin/MessagesPanel.tsx`, `BoostShopPanel.tsx`, `AgentApiTab.tsx`, `AgentKeyNotice.tsx`, `AgentTrafficChart.tsx`, `SettingsPanel.tsx` | Shop messages; boosts/credits; API keys + per-key traffic chart; account settings (2FA QR, sessions, email prefs, owner money facts) |
| `auth/*` | `AuthCard`, `AuthNotice`, `SignInForm`, `SignUpFlow`, `ResetPasswordFlow`, `TurnstileWidget` |
| `marketplace/*` | Directory, shop, listing, order, new listings, buyer message, order chat, message form, reviews, payment proof, countdown |
| Public/shared | `LandingPage`, `Navbar`, `Footer`, `ThemeSwitch`, `DocsPage`, `GuidePages`, `PolicyPages`, `LegalPageModal`, `MarkdownRenderer`, `ReportModal`, `ImageUploader`, `NotFoundPage`, `ui/ScrollRail`, `ui/StateCard` |
| `src/index.css` (1449 lines) | `@theme` dark palette + `html[data-theme='light']` paper palette + primitives |

### 8.8 `public/` and `docs/`

| Path | Role |
| --- | --- |
| `public/robots.txt` | Static robots policy + sitemap |
| `public/favicon.ico` | ~134 KB icon |
| `public/fonts/geist-latin.woff2`, `geist-mono-latin.woff2` | Self-hosted variable subsets |
| `public/images/socialfarmer/` | 14 demo product SVGs used by the seeded shop |
| `docs/ROADMAP.md` | Roadmap, gates G0–G3, kill/pivot conditions |
| `docs/PAYMENTS.md` | Rails table, settlement/verification, fee/boost/refund flows |
| `docs/EMAIL-SETUP.md` | Email Sending + Routing setup, current-state table |
| `docs/TELEGRAM.md` | Bot setup, commands, data sources, security model |
| `docs/SHOPPY-PARITY.md` | Build contract + deltas |
| `docs/runbooks/restore.md` | Backup mechanics, retrieval, mandatory dry run, dangerous real-restore steps, retention notes |
| `docs/audits/` (16) | UX audits (10-*), deferred legal/owner decisions (11), design critiques, GEO analysis (2026-12-28), tagline audits, marketing reports, `route-report-marketing.md`, `route-report-platform.md` (O1–O16), `owasp-api-top10-2026-12-31.md` |
| `docs/design/` (13) | IA, onboarding, fees/quotas, console map, public site map, TOTP/sessions/settings contract, accounts redesign (07–09), platform page refresh (10-*) |
| `docs/ideas/` (9) | Dated memos with correction banners; `09-escrow-and-inactive-shops.md` (Part A implemented, Part B not) |
| `docs/reviews/` (9) | Historical snapshots with correction banners; `09-stock-client-smoke.md` is the only live stock-client test (unfunded, 402 only) |
| `docs/sandbox-tests/` (5) | Persona reports (human-buyer, human-seller, agent-buyer, merchant-agent, owner-admin) |
| `docs/strategy/` (12) | Product purpose, platform admin gap analysis (02), demand/marketing playbooks, prioritized action plan, monetization options/evidence |
| `docs/requirements/00-scope-and-acceptance.md` | Early requirement/acceptance record (R0/R1 implemented, R2–R5 gated) |

Test files (44) live beside their subjects; see §9.

---

## 9. Tests

- 44 `*.test.ts` files (`src/**` + `scripts/indexnow.test.ts`). `npm test` chains **41**; each file is a
  standalone `tsx` program using `node:assert/strict` and its own `passed`/`ok()` counter, throwing on
  failure. No runner, no network (fetch stubs).
- **Outside `npm test`**: `src/server/agentCredentials.test.ts`, `src/server/apiTraffic.test.ts`,
  `src/server/ops.test.ts` (`ops.test.ts` is 232 lines covering backup snapshots/manifest/retention,
  restore dry run, request ids and notification transports). Run them with `npx tsx <file>`.
- Coverage by area: `route`, `brand`, `marketplace`, `boostAssets`, `boosts`, `boostWatcher`,
  `browseRank`, `shop-messages`, `shop-reviews`, `market-api` (7955 lines, the main integration suite),
  `plans`, `mailer`, `auth`, `market-commerce`, `orders-clear`, `inbox-thread`, `shop-fulfillment`,
  `orderWebhooks`, `settlement`, `head`, `route-guard`, `market-ssr`, `agent-traffic`, `inbox`, `mcp`,
  `security-headers` (exact CSP string + recomputed inline-script hash), `totp`, `acp`, `apiCatalog`,
  `x402`, `protocolExtensions`, `rateLimits`, `authMd`, `oauth`, `markdown`, `worker-api` (Express vs DO
  dispatch parity + snapshot rebuild), `deliveryFiles`, `siteAnalytics`, `telegram`, `scripts/indexnow`,
  `payments/ledger`.
- Seams injected by tests: `setBindings`, `setMailTransport`, `setMailFetch`, `setTurnstileVerifier`,
  `resetRateLimitersForTests`, `injectClock`, `clearSiteAnalyticsCache`, `market.db` isolation.

---

## 10. OWASP API Top 10 audit — results and residual risk

`docs/audits/owasp-api-top10-2026-12-31.md` (baseline `524dcc8`), after fixes:

| OWASP API (2023) | Result | Residual |
| --- | --- | --- |
| API1 BOLA | Fixed gaps | Agent order routes distinguish 403 existing vs 404 unknown; 48-bit ids |
| API2 Broken Auth | Fixed gaps | Keys/tokens plaintext in the snapshot and backups; `PLATFORM_ADMIN_EMAIL` falls back to a hardcoded owner address |
| API3 BOPLA | Fixed | — |
| API4 Resource consumption | Fixed major gaps | Limiters per-instance in memory; no R2 account byte quota; paid-order book has a global ceiling |
| API5 BFLA | Fixed gaps | Plan caps per-key not per-account |
| API6 Sensitive flows | Improved | Refund re-request notification/webhook loop; unverified sender-email abuse |
| API7 SSRF | Fixed/hardened | DNS rebinding without egress controls |
| API8 Misconfiguration | Fixed gaps | Optional admin MFA; hardcoded owner fallback; `robots.txt` allows `/api` (hygiene) |
| API9 Inventory | Known | Private/admin routes intentionally undocumented; `/api/store`, `/v2/agent/traffic`, `/api/status` absent from discovery docs |
| API10 Unsafe consumption | Hardened | Single-RPC settlement trust; DNS rebinding |

Fixes landed: `internalAuth.ts`; `snapshot.ts` + `worker/index.ts` (`compactSnapshotForStorage`, status
headers); `expressShim.ts` (streamed caps → 413); `marketCommerce.ts` (expired-quote pruning, per-caller
cap, IPv6 SSRF ranges, `callerHash`); `mcp.ts` (batch cap 32, anonymous limits, `buyerKeyId`,
seller-safe projections); `safeOutbound.ts` + `x402.ts`, `settlement.ts`, `boostWatcher.ts`,
`justAnotherPanel.ts`, `ops.ts`; `apiRouter.ts` (internal guards, forgot-password Turnstile, report URL
validation, session/boost/credit/root limits, `callerHash`); `marketplaceStore.ts` (hidden listings
excluded, moderation metadata stripped); `ReportsTab.tsx` (unsafe URL schemes as text); plus tests across
`worker-api`, `market-commerce`, `mcp`, `x402`, `settlement`, `boostWatcher`, `shop-fulfillment`,
`marketplace`, `market-api`, `auth`. Verified with `npx tsc --noEmit`, `npm run build`, full `npm test`.

---

## 11. Feature coverage index — where each platform feature lives

| Feature | Primary files |
| --- | --- |
| Worker entry, status probes, `deliver()` | `worker/index.ts` |
| Durable Object lifecycle, dispatch, persistence | `worker/index.ts` (`ApiCore`) |
| Snapshot schema, migration, compaction | `src/server/snapshot.ts` |
| Backups, manifest, retention, restore dry run | `src/server/backup.ts`, `scripts/restore-backup.ts`, `docs/runbooks/restore.md` |
| Express shim, body caps, 413 | `src/server/expressShim.ts` |
| Rate limits, plans | `src/server/requestLimits.ts`, `src/server/plans.ts` |
| Route guard, fail-open existence | `src/server/routeGuard.ts` |
| Security headers, CSP hash | `src/server/securityHeaders.ts`, `src/server/security-headers.test.ts`, `index.html` |
| Internal auth | `src/server/internalAuth.ts`, `worker/index.ts` `scheduled()` |
| Request ids, ops notify | `src/server/ops.ts` |
| Admin audit + R2 sink | `src/server/adminAudit.ts`, `src/server/auditSink.ts` |
| Funnel / insights / traffic | `src/server/apiRouter.ts`, `apiTraffic.ts`, `agentTraffic.ts`, `siteAnalytics.ts` |
| Overview console | `src/components/admin/OverviewPanel.tsx` + `OverviewCharts`/`OverviewModals`/`platform/*` |
| Inbox | `src/server/inbox.ts`, `apiRouter.ts`, `src/components/admin/InboxPanel.tsx` |
| Reports / moderation | `src/server/apiRouter.ts`, `src/server/marketplaceStore.ts`, `src/components/admin/ReportsTab.tsx` |
| Owner controls | `src/server/apiRouter.ts` (`requirePlatformAdmin`), `src/server/owner.ts`, `AdminAccountsPanel.tsx`, `RefundsPanel.tsx`, `SettingsPanel.tsx`, `FeeLedgerPanel.tsx` |
| Prerender / SSR / head | `scripts/prerender.tsx`, `src/server/marketSsr.ts`, `src/server/head.ts`, `src/utils/pageMeta.ts` |
| Sitemap / feed / llms / indexnow | `src/server/apiRouter.ts`, `src/server/seo.ts`, `scripts/indexnow.ts` |
| robots | `public/robots.txt` |
| Markdown negotiation | `src/server/markdown.ts` |
| Email out/in | `src/server/mailer.ts`, `worker/index.ts`, `src/server/inbox.ts` |
| Turnstile | `src/server/auth.ts`, `src/utils/turnstile.ts`, `src/components/auth/TurnstileWidget.tsx` |
| Telegram | `src/server/telegram.ts`, `scripts/telegram-setup.ts`, `docs/TELEGRAM.md` |
| JustAnotherPanel | `src/server/justAnotherPanel.ts`, `src/server/shopFulfillment.ts`, `src/server/safeOutbound.ts` |
| 72-hour activity | `src/server/marketplaceStore.ts`, `src/components/admin/AdminDashboard.tsx` (heartbeat) |
| Staging + demo seed | `wrangler.staging.jsonc`, `worker/index.ts`, `marketplaceStore.ts` `ensureDemoSeed` |
| Design system | `DESIGN.md`, `src/index.css`, `src/utils/theme.ts`, `src/utils/brand.ts` |
| Health / status | `src/server/apiRouter.ts` (`/health`), `worker/index.ts` (`/status`, `/api/status`) |
| Deploy | `scripts/deploy.sh`, `scripts/deploy-staging.sh`, `wrangler.jsonc`, `wrangler.staging.jsonc` |

---

## 12. Drift and documented gaps

### 12.1 Docs vs source (verified)

| # | Drift | Source truth |
| --- | --- | --- |
| 1 | `README.md`/`ARCHITECTURE.md` say snapshot v18 and list v13–v17 only; `docs/ideas/08-ecosystem-adoption.md` calls v18 the credit-product version (that is v17) | `snapshot.ts` is **v19** (activity + moderation); accepts v2–v18 and backfills activity |
| 2 | `ARCHITECTURE.md` says `ApiCore` runs `purgeDemoContent()` when `RESET_DEMO_DATA` is set and that `wrangler.jsonc` sets it | No `RESET_DEMO_DATA` handling or var exists; `purgeDemoContent()` is exported and uncalled; production relies on `SEED_DEMO_DATA=0` + `applySnapshot`'s `clearDemoConfig()` |
| 3 | `npm test` is assumed to cover everything | 41 of 44 suites run; `agentCredentials`, `apiTraffic`, `ops` are outside the gate |
| 4 | Runbook implies an automated restore | `restore-backup.ts` is validator only; real restore is an out-of-band DO storage write |
| 5 | Audit history is implied to be durable | `listRecentAuditFromR2` has no caller; `GET /v2/admin/audit` serves the in-memory 100-row window; NDJSON exports only those |
| 6 | `/__snapshot` and `/__inbox` guarded by a header/method only, no shared secret | Safe because the DO is only invoked through the Worker binding; never forward arbitrary paths to the DO |
| 7 | `README.md`/`ARCHITECTURE.md` say 17 MCP tools | 21 defined, 20 active with fees off (`my_fees` hidden), matching `llms.txt` |
| 8 | `.env.example` mentions a `/analytics` dashboard | No such route or console page; `siteAnalytics.ts` feeds only the Telegram bot |
| 9 | Staging is assumed to exercise the full platform | No R2/EMAIL/cron: backups, hosted files (no memory fallback at `NODE_ENV=production`), mail and boost watching are unavailable; `SEED_DEMO_DATA=0` sits beside `STAGING_SEED_DEMO=1` |
| 10 | `DESIGN.md` §6.2 says there is no `/console` route | `/console` and `/console/<tab>` exist and deep-link (unknown tab 404) |
| 11 | `ARCHITECTURE.md` route tables lag the router | Missing `/api/v2/agent/traffic`, `/api/v2/market/my-shop/heartbeat`, `/api/v1/agent/market/heartbeat`, `/api/v2/market/order/:token/file`, admin suspend/restore/takedown, admin refunds/orders/order detail/note/nudge/funnel/insights, `/api/v2/admin/inbox/:id/sent-copy`, `/api/v2/admin/keys/:id/revoke`; credits routes described with stale `product:'credit'` semantics |
| 12 | Fees routes documented as reachable | `GET /api/v2/market/fees` and `/api/v2/admin/fees` return 404 while fees are disabled |
| 13 | `market-api`/design memo assume activity on every seller action | Seller message replies, seller order replies, resend and both heartbeats now touch `lastActiveAt`; login/register and boost/credit confirmations still do not; `touchActivityForOwner` is test-only |
| 14 | Owner/admin route tables omit the audit refusal path | Refused moderation/admin attempts are audited rows too |

### 12.2 Residual risk register

- **Durability**: one 128 KiB DO value holds everything (auth, market, commerce, traffic, inbox, audit,
  OAuth). Historical measurement: 500 OAuth rows alone = 115,012 B. Caps (2,000 orders, 1,000 threads ×
  100 messages, 35 days of traffic) can collide; a failed write is 503, a failed flush is silent.
- **Credentials in state**: TOTP secrets, agent-key tokens and pending codes are plaintext in the
  snapshot and therefore in R2 backups. Session tokens are hashed (v18+).
- **Limiter placement**: sliding-window limiters live in one DO's memory — no edge/WAF rules, no
  cross-instance budget.
- **Metadata/unmetered paths**: `routeGuard` document existence lookups are unmetered DO round trips.
- **Cost/config edges**: `run_worker_first: ["/*"]` bills asset requests; `compatibility_date` is stale
  (2025-10-01); `workers_dev`/`preview_urls` are not disabled in `wrangler.jsonc`; no CI gate and no
  `wrangler versions` rollback procedure.
- **Analytics are projections**: no event counters, listing views can be lost on read paths, no alerting
  beyond `notifyOperator` (backup and shop-fulfilment failures) and `/status`.
- **Webhooks**: single best-effort POST, failures swallowed with no log, retry or outbox; DNS-resolution
  SSRF guard open.
- **CORS**: no CORS/OPTIONS for browser-side agents.
- **Dev ergonomics**: dev Turnstile test key blocks headless UI auth.
- **Docs**: `docs/runbooks/` has only `restore.md` — no deploy-rollback, secret-rotation (mail token,
  Telegram, JWS key, `INTERNAL_ACTION_SECRET`), R2 lifecycle or cron runbook.

### 12.3 Roadmap and gap register

- **`docs/audits/route-report-platform.md` (2026-12-30, HEAD `207a2bb`), O1–O16**, largely open at this
  HEAD: O1 no funded external-wallet payment/file sale/boost/refund recorded; O2 MCP has no
  `structuredContent`/`outputSchema`, unknown args ignored, REST↔MCP drift, unknown `listings?kind=`
  ignored; O3 service orders settle to `paid` and are not reviewable, `publicOrder` has no `delivered`
  boolean; O4 `/order/<token>` is the only buyer recovery and review links embed the order token; O5
  snapshot durability ceiling; O6 no first-class platform order desk (the `/v2/admin/orders` route
  exists); O7 single-attempt webhooks; O8 analytics as projections, no alerts or status page beyond
  `/status`; O9 protocol nits (`?since=bogus` returns the whole thread, anonymous shop messages hardcode
  `senderKind:"human"`, `/purchases` unpaginated); O10 no CORS/OPTIONS; O11 dev Turnstile test key blocks
  headless auth; O12 doc drift (llms omissions, hand-written OpenAPI with subset contract tests); O13
  seeded demo shops belong to keys absent from `db.agentKeys`, the auto Shop key consumes a slot of the
  3-key cap, multi-shop is allowed by plan but seller routes target the first handle; O14 shop rating
  ignores listing reviews, no `AggregateRating`; O15 two listing editors (My store + Products); O16
  security/deploy edges listed above.
- **`docs/ROADMAP.md` (2026-12-26)**: technically strong, commercially pre-demand — 0 settled
  external-wallet sales, 0 reviews, 0 file deliveries, 0 boosts live. Missing: (1) proof of one real
  external paid loop; (2) standard x402 buyer interoperability (live facilitator/EIP-3009, no recorded
  funded `@x402/fetch`/`@x402/axios` payment); (3) buyer protection beyond full-order refund
  request/decline and chain-verified approval (no partial refunds, mediation, escalation); (4) seller
  business infrastructure (per-merchant plans, self-serve Pro, enforced fee collection,
  verification/moderation, seller notifications); (5) operational headroom (single JSON snapshot,
  credentials in the snapshot, in-memory limiters, alerting/status gaps). Gates G0–G3 and kill/pivot
  conditions live there.
- **`docs/ideas/09-escrow-and-inactive-shops.md`**: Part A (72-hour rule, activity projection, discovery
  hiding, 409 `shop_inactive`, heartbeat, v18→v19 migration) implemented in this tree; Part B
  (non-custodial escrow) not implemented — custody rejected, only a later opt-in capped immutable Base
  USDC contract considered.
- **`docs/audits/11-deferred-legal-and-owner-decisions.md`**: startup phase, fees disabled; parked
  decisions (legal/compliance claims before charging fees, review credential design, product decisions).
- **GEO follow-ups**: real `AggregateRating` only when listing reviews exist; a buyer-intent page;
  `SearchAction` only with a real site search.
- **MCP/tool hygiene**: `llms.txt` advertises `21 / 20` tools matching the flag; keep docs aligned when
  tools change.
