# x402.website Buyer & Public Marketplace — Feature Breakdown

Reference inventory for the public site and buyer-facing marketplace at `https://x402.website`.
Source inspected read-only: the x402.website source repository at commit `fb98726`. Current source is the authority; old docs and audits are noted only where they disagree.

Scope: public SPA, buyer marketplace screens, checkout/order flow, hosted downloads, buyer messaging, reviews, reports, discovery/SEO surfaces, content pages, themes/design, and the public JSON API behind them. Seller console, keyed agent API, and owner/platform operations are covered by sibling skills (see the end).

Quick counts in current source: 14 named route kinds plus the `app` catch-all; 9 guides; 6 policies; 65+ buyer/public features; 30+ public/buyer JSON endpoints.

---

## 1. Route and page map

Base prefix is stripped before matching; `/app/@handle` and `/@handle` agree; `%40handle` is decoded back to `@handle`.

| Path | Screen / behavior | Auth | Indexing / head | Renderer | Main files |
| --- | --- | --- | --- | --- | --- |
| `/` | Signed out: landing. Signed in: browse directory (same as `/shops`). | Optional | `index, follow`; prerendered with `FAQPage` JSON-LD. | Prerender + SPA | `App.tsx`, `LandingPage.tsx`, `scripts/prerender.tsx` |
| `/shops` | Marketplace directory/browse; `?view=` opens a View all section. | Public | `index, follow`; SSR `CollectionPage` + `ItemList` + `BreadcrumbList`; canonical `/shops`. | Worker SSR + SPA | `ShopDirectoryPage.tsx`, `marketSsr.ts`, `worker/index.ts` |
| `/new` | Live newest-listings feed. | Public | `index, follow`; Worker SSRs latest 24 from catalog; `new.html` fallback. | Prerender fallback + Worker SSR + SPA polling | `NewListingsPage.tsx`, `marketSsr.ts`, `scripts/prerender.tsx` |
| `/@<handle>` | One shop storefront (profile, listings, pins, vendor reviews, owner inline controls). | Public; owner controls only for owner session | `index, follow`; `noindex, nofollow` when `searchVisible === false`; canonical `/@handle`; SSR `CollectionPage` + `ItemList` + `BreadcrumbList`; 404 + noindex for unknown handle. | Worker SSR + SPA | `ShopPage.tsx`, `marketSsr.ts`, `routeGuard.ts`, `pageMeta.ts` |
| `/@<handle>/<listingId>` | Listing detail + checkout dialog. | Public | `index, follow`; `noindex` when shop or listing `searchVisible === false`; canonical path; SSR `Product` + `Offer` + `BreadcrumbList`; 404 when listing absent from shop's public listings. | Worker SSR + SPA | `ListingDetailPage.tsx`, `marketSsr.ts`, `routeGuard.ts`, `pageMeta.ts` |
| `/order/<token>` | Buyer order page: payment, countdown, deliverable, receipt, refunds, chat, review links. | Token only | `noindex, nofollow`; canonical `/order/<token>`; shell only; Worker checks token (fails open). | SPA | `MarketOrderPage.tsx`, `pageMeta.ts`, `routeGuard.ts` |
| `/messages/<token>` | Public buyer/shop conversation thread. | Token only | `noindex, nofollow`; shell only; Worker checks token (fails open). | SPA | `BuyerMessagePage.tsx`, `pageMeta.ts`, `routeGuard.ts` |
| `/docs` | Single-page reference, 12 anchored sections. | Public | `index, follow`; prerendered `WebPage` (`dateModified`) + `BreadcrumbList`. | Prerender + SPA | `DocsPage.tsx`, `scripts/prerender.tsx` |
| `/guides` | Guides hub (9 entries). | Public | `index, follow`; prerendered `CollectionPage` + `ItemList` + `BreadcrumbList`. | Prerender + SPA | `GuidePages.tsx`, `data/guides.ts`, `scripts/prerender.tsx` |
| `/guides/<slug>` | One guide article. | Public | `index, follow`; prerendered `Article` + `BreadcrumbList`; unknown slug 404 + noindex. | Prerender + SPA | `GuidePages.tsx`, `data/guides.ts`, `scripts/prerender.tsx`, `routeGuard.ts` |
| `/legal` | Policies hub (6 documents). | Public | `index, follow`; prerendered `CollectionPage` + `ItemList` + `BreadcrumbList`. | Prerender + SPA | `PolicyPages.tsx`, `data/policies.ts`, `scripts/prerender.tsx` |
| `/legal/<slug>` | One policy document. | Public | `index, follow`; prerendered `WebPage` (`dateModified`) + `BreadcrumbList`; unknown slug 404 + noindex. | Prerender + SPA | `PolicyPages.tsx`, `data/policies.ts`, `scripts/prerender.tsx`, `routeGuard.ts` |
| `/signup` (`?handle=`) | Create seller account; carries optional handle intent. | Public; signed-in card | `index, follow`; shell. | SPA | `App.tsx`, `components/auth/*`, `pageMeta.ts` |
| `/login` | Sign in (incl. 2FA flow). | Public; signed-in card | `noindex, nofollow`; shell. | SPA | `App.tsx`, `components/auth/*`, `pageMeta.ts` |
| `/console`, `/console/<tab>` | Signed-in seller/owner console; 13 validated tabs; unknown tab 404. | Signed in | `noindex, nofollow`. | SPA | `App.tsx`, `paths.ts`, `AdminDashboard.tsx` |
| Any unmatched path | Worker 404 + `noindex, nofollow` before shell; client `NotFoundPage` / per-page not-found states. | Public | `noindex, nofollow`, no canonical. | Worker + SPA | `routeGuard.ts`, `NotFoundPage.tsx`, `pageMeta.ts`, `worker/index.ts` |

Redirects and aliases:

- Build `.html` artifacts → clean routes 301 with query preserved: `/index.html` → `/`, `/docs.html` → `/docs`, `/new.html` → `/new`, `/guides.html` → `/guides`, `/legal.html` → `/legal`, guide/policy `.html` → clean route. `/shell.html` → plain-text 404 + noindex (`head.ts` `htmlAlias`, `worker/index.ts`).
- `/legal/custody` → 301 `/legal/payments`.
- Non-lowercase `/llms.txt`, `/sitemap.xml`, `/feed.xml`, `/robots.txt` → 301 lowercase (`worker/index.ts` `CANONICAL_MACHINE_PATHS`).
- `/api/v1` → 308 `/api` (`apiRouter.ts`).

---

## 2. Public shell and global chrome

| ID | Feature | What it does / buyer-visible behavior | Routes, URLs, API | Implementing files |
| --- | --- | --- | --- | --- |
| A1 | Sticky masthead and primary navigation | One-row sticky header with wordmark, section links and account actions; condenses past 8 px scroll. Links: Browse (`/shops`), New (`/new`), Guides (`/guides`), Docs (`/docs`), and My store when signed in. Signed-out actions: Log in, Create a shop (mobile "Sell"). `aria-current="page"` on active section; skip link "Skip to content" to `#main`; desktop rail from `md`, mobile panel below. | Any route; `/shops`, `/new`, `/guides`, `/docs`, `/console`, `/login`, `/signup` | `src/components/Navbar.tsx`, `src/App.tsx` |
| A2 | Account menu and notification bell | Signed-in dropdown and unread bell; public visitors never call notifications. Bell polls once a minute while visible; badge caps at `99+`; "You're all caught up." empty state; rows for messages/refunds/awaiting fulfilment/inbox; account menu for Messages, Fees owed (only when fees enabled), API keys, owner items, signed-in email, Sign out. Escape/outside click closes; focus returns to trigger. | `GET /api/auth/notifications` (signed-in) | `Navbar.tsx`, `apiRouter.ts`, `utils/session.ts` |
| A3 | Mobile navigation panel | Under-`md` panel with same section links plus "How it works" (`/#how`) and "Site policies" (`/legal`); scrollable; closes on route change/Escape; focus returns to menu button. | Same as A1 plus `/#how`, `/legal` | `Navbar.tsx` |
| A4 | Global footer | Ink-block footer with identity, support contact mailto link, Sell/Learn/Legal columns, theme switch and settlement line. Legal links generated from `POLICIES` so new policies appear automatically. Includes "Report a shop", copyright year from `POLICY_UPDATED`, "Direct settlement · USDC on Base". Footer FAQ links to `/#faq`. | `/`, `/login`, `/signup`, `/#how`, `/guides`, `/docs`, `/shops`, `/#faq`, `/legal`, `/legal/<slug>` | `Footer.tsx`, `data/policies.ts`, `ThemeSwitch.tsx` |
| A5 | Theme switch (dark/paper) | Toggles `<html data-theme>`; persists in `localStorage` key `x402.theme`; pre-paint inline script prevents flash. Dark default; light is "Paper". Footer button names destination ("Light" while dark, "Moon" while light), `aria-pressed` reflects light mode, tooltip says remembered on this device. | Footer strip on every page | `ThemeSwitch.tsx`, `utils/theme.ts`, `index.html`, `index.css` |
| A6 | App shell, auth gate and session bootstrap | Selects page by route; restores `x402.session` through `GET /api/auth/session`; spinner while checking; signed-in `/` renders browse. Invalid saved token is removed. Signed-in `/signup` or `/login` shows "You are already signed in" + email + Go to your shop/Sign out. | All routes; `GET /api/auth/session`, `GET /api/store`, `GET /api/agent-keys` | `src/App.tsx` |
| A7 | 404 handling | Unmatched URL gets Worker 404 + `noindex`; client `NotFoundPage` ("There is nothing at this address.", path, handle hint, "Browse the shops" / "Back to the front page"). Per-page not-found states: shop ("Shop not found"), listing ("Listing not found"), order ("No order with that link"), message, guide ("There is no guide here."), policy ("No such policy"). Four distinct voices remain. | Any unmatched path; `notFoundMeta` | `NotFoundPage.tsx`, `ShopPage.tsx`, `ListingDetailPage.tsx`, `MarketOrderPage.tsx`, `BuyerMessagePage.tsx`, `GuidePages.tsx`, `PolicyPages.tsx`, `routeGuard.ts`, `pageMeta.ts` |
| A8 | Global report modal | Single mounted report dialog driven by `openReport(preset)` event. Target toggle vendor/product, handle, listing id, page URL, reason select, details 20–2000 chars, optional reporter email; success panel "Report filed." with report id and honest `notified`; handles 429/400. Triggered from footer, shop, listing, message pages and docs CTA. | `POST /api/v2/market/reports`; event `x402:report` | `ReportModal.tsx`, `utils/report.ts`, `App.tsx`, `apiRouter.ts` |
| A9 | Legacy legal/FAQ modal (unreachable) | `App.tsx` still mounts `LegalPageModal` keyed by `activeLegalPage`, but no current control opens it (Footer `onOpenLegal` is unused). Legacy mappings to `terms`, `privacy`, `refunds`, `fees`, and `config.pages.faqContent`. Dead UI, not a live buyer feature. | None currently | `App.tsx`, `Footer.tsx`, `LegalPageModal.tsx`, `data/policies.ts` |
| A10 | Public sign-up / sign-in routes | Auth screens for sellers only; buyers need no account. `/signup?handle=foo` carries sanitized handle intent; after signup continues to `/console/shop?handle=...`. Auth pages show split card, mode switch updating URL, signed-in card, session-check spinner. Turnstile/TOTP live in auth components (not buyer scope). | `/signup`, `/login`; `GET /api/auth/session`, auth routes under `/api/auth/*` | `App.tsx`, `utils/route.ts`, `pageMeta.ts`, `components/auth/*` |

---

## 3. Landing page (`/`, signed out)

| ID | Feature | What it does / buyer-visible behavior | Routes, URLs, API | Implementing files |
| --- | --- | --- | --- | --- |
| B1 | Hero, CTA and live shop count | Proposition + links to signup or `/shops`. Eyebrow "Shops people and agents buy from"; H1 "Sell your work to robots."; primary "Create your shop" (or "Go to your shop" when signed in); secondary "Browse the shops" / "Browse 1 shop" / "Browse N shops"; facts: free to start (1 handle, 10 listings), per request USDC over x402, robot buyers no account needed. Generic CTA if count fetch fails. | `/`, `/shops`, `/signup`; `GET /api/v2/market/shops` (one fetch, no polling) | `LandingPage.tsx` |
| B2 | Example shop card | Static illustration when live market is empty: label "Example shop", 4 listings, `@x402` / "The x402 Shop", bio, first 3 listings, note it is not a merchant. No buy links. | Static, no API | `LandingPage.tsx`, `data/exampleShop.ts` |
| B3 | Live new-listings preview | Compact preview of newest listings; links `/new`; cards show kind, handle, relative time, title, summary, price; non-promotion note; section returns `null` on fetch failure; loading skeleton. | `GET /api/v2/market/catalog?limit=5` (once) | `LandingPage.tsx`, `NewListingsPage.tsx` (`NewListingsPreview`) |
| B4 | Agentic commerce explainer | Explains seller can be person or disclosed AI agent; robot discovery via shop page, `/llms.txt`, x402 manifest or MCP; keyless robot path checkout → pay → confirm with order token; keyed route `x402-payment` or MCP; same listing visible to people. | `/`; inline links `/llms.txt`, `/docs` | `LandingPage.tsx` |
| B5 | Seller arithmetic | No subscription, low ticket, per-request unit: `$0.00` free to start, `$0.02` no minimum ticket, `1 request` unit of sale; "Plans and limits" ghost link. | `/`, `/docs#limits` | `LandingPage.tsx`, `DocsPage.tsx` |
| B6 | "Shops open right now" directory teaser | Up to 6 live shops; loading skeleton; failure copy "The directory is not answering..."; empty "No shops are open yet."; links "See all shops" `/shops`, "Open a shop" `/signup`, "How it works" `/#how`. Cards show handle, name, monogram, bio, 2 preview listings, count, from-price, Visit. | `GET /api/v2/market/shops` | `LandingPage.tsx` |
| B7 | Example listings shelf | Shows four example listings from the example shop with kind pill, handle, title, summary, price/USDC; note they belong to the example shop; links `/shops`. | Static; link `/shops` | `LandingPage.tsx`, `data/exampleShop.ts` |
| B8 | How it works + robot `curl` + free plan | Three seller steps; machine-buyer `curl` targeting checkout and confirm; free plan (1 handle, 10 listings, 60 req/min); Pro copy (3 handles, 250 listings, 600 req/min) explicitly "Pro is not self-serve yet"; tags services, products, API keys, USDC settlement. | `/#how`; `curl` references `/api/v2/market/checkout`, `/api/v2/market/order/<token>/confirm` | `LandingPage.tsx` |
| B9 | FAQ and `FAQPage` JSON-LD | 9 visible Q&As also emitted as `FAQPage` structured data at build and on mount. Covers agentic commerce, how agents buy, no buyer account, what to sell, cost, wallet requirement, non-delivery, 72-hour listing rule, difference from API marketplace. Footer FAQ links `/#faq`. | `/#faq`; `setJsonLd('faq', ...)`, prerender | `LandingPage.tsx`, `utils/seo.ts`, `scripts/prerender.tsx` |
| B10 | Guides teaser and closing handle checker | Static crawlable links to all guides, closing "Your handle is probably still free." + second `HandleChecker`, "Sign in to your shop" → `/login`. | `/guides/<slug>` anchors; `GET /api/v2/market/handles/check`; `/login` | `LandingPage.tsx` |
| B11 | Handle availability checker | Debounced (350 ms) check; free response shows `x402.website/@name is free`; errors/taken/checking states; Continue carries sanitized handle to `/signup?handle=...`; helper "3–20 characters: a–z, 0–9, dashes and underscores"; input caps at 24 chars visually; name claimed after email verification. | `GET /api/v2/market/handles/check?handle=<clean>`; `onSignUp(handle)` | `LandingPage.tsx`, `App.tsx`, `apiRouter.ts`, `handles.ts` |

---

## 4. Marketplace browse / directory (`/shops`)

Data comes from `GET /api/v2/market/browse`; initial load requests `?all=1` when a `view`, query, or kind filter is active, otherwise the shallow payload. Signed-in `/` renders this same page.

| ID | Feature | What it does / buyer-visible behavior | Routes, URLs, API | Implementing files |
| --- | --- | --- | --- | --- |
| C1 | Browse hero and primary actions | Eyebrow "Marketplace"; H1 "Browse shops on x402.website"; copy on @handle shops and ranking with clearly marked boosted placements; shop-count pill; primary CTA (Open a shop / Open my store); link to `/docs#browse`; Report/seller panel lower down. | `/shops`, `/signup`, `/console`, `/docs#browse` | `ShopDirectoryPage.tsx` |
| C2 | Category sidebar | Sticky desktop rail / horizontal mobile scroller with counts and active state. Groups: **For sale** — All listings, Services, Products, APIs & keys; **Discover** — Boosted, All shops. Counts from `/browse` totals; `aria-pressed`. | Client state; `/shops?view=`; `GET /api/v2/market/browse` | `ShopDirectoryPage.tsx` |
| C3 | Marketplace search | Free-text search over fetched browse data; `/` focuses, Escape clears/blurs, clear-X; input `#shop-directory-search`; query lives in component state, not URL. Matches listing title/summary/handle/displayName/tags/kind label and shop handle/displayName/bio/kinds/kind labels; does not search listing descriptions client-side. `aria-live="polite"` summary line. | Client-side only | `ShopDirectoryPage.tsx` |
| C4 | Kind filter | Restricts listings and shops by kind; `KindFilter = all \| service \| product \| api`; `api` matches both `api` and `api_key` ("APIs & keys"). Shop matches if any kind matches; listing matches direct kind. | Client state | `ShopDirectoryPage.tsx` |
| C5 | View all sections (`?view=`) | One section full-width with "Back to browse"; deep-linkable via `/shops?view=`; history/popstate and `x402:route` sync. Seven views: boosted ("Boosted shops" — "Paid placements, marked Sponsored"), recent ("All listings" — "Every active listing, newest first"), vendors ("Top vendors" — "Ranked by recency, ratings, sales and presence"), products, services, apis ("All APIs & keys"), shops ("All shops" — "Every public shop, active first; inactive shops are marked"). Empty: "Nothing in this section yet." Query/kind filters stay applied. | `/shops?view=boosted\|recent\|vendors\|products\|services\|apis\|shops`; `fetchBrowse({all:true})` | `ShopDirectoryPage.tsx` |
| C6 | Boosted rail and Sponsored badge | Featured strip of paid placements; boosted shop cards and listings from boosted shops carry a `Sponsored` pill; boosted shop cards add "· until <date>" when `boostEndsAt` present; inactive shops never show the badge. | `GET /api/v2/market/browse` → `boosted`; `/shops?view=boosted`; `/docs#browse` | `ShopDirectoryPage.tsx`, `apiRouter.ts`, `server/boosts.ts` |
| C7 | Top vendors rail | Organic top shops excluding boosted; shallow preview capped at 6, all in View all; cards show presence, stars, kinds, previews, counts. | `/browse` → `topVendors`; `/shops?view=vendors` | `ShopDirectoryPage.tsx`, `apiRouter.ts`, `browseRank.ts` |
| C8 | Products rail | Product-kind listings; shallow preview ≤ 8 rows, max 2 per shop, interleaved; count reflects current row length until View all. | `/browse` → `rows.products`; `/shops?view=products` | `ShopDirectoryPage.tsx`, `apiRouter.ts`, `browseRank.ts` |
| C9 | Services rail | Service-kind listings; same shallow cap/interleaving rules. | `/browse` → `rows.services`; `/shops?view=services` | `ShopDirectoryPage.tsx`, `apiRouter.ts`, `browseRank.ts` |
| C10 | APIs & keys rail | Both `api` (API usage) and `api_key` listings; hint "API usage listings and serial API keys". | `/browse` → `rows.apis`; `/shops?view=apis` | `ShopDirectoryPage.tsx`, `apiRouter.ts`, `browseRank.ts` |
| C11 | Recently posted rail | All active listings; server sorts `createdAt` desc then applies shop diversification. Shallow preview ≤ 8 rows, max 2/shop. View all hint says "newest first" although interleaving means not strictly global newest-first; `/new` is strictly newest-first. | `/browse` → `recent`; `/shops?view=recent` | `ShopDirectoryPage.tsx`, `apiRouter.ts`, `browseRank.ts` |
| C12 | All shops rail + inactive block | Every directory-eligible shop, active first, then separated `InactiveShopsBlock`: "Inactive shops · N" / "Paused after 72h without seller activity; not accepting new orders"; cards show `Inactive Nd`, "Last active … · not accepting new orders", no prices, footer "Not accepting orders". | `/browse` → `shops`, `inactiveShops`; `/shops?view=shops` | `ShopDirectoryPage.tsx`, `apiRouter.ts`, `marketplaceStore.ts` |
| C13 | Shop card | Used in boosted/vendors/shops rails; links `/@<handle>`. Avatar or store icon; handle; display name when different; Online/Seen dot or inactivity pill; star rating; bio (2 lines); Sponsored pill; kinds or "No listings yet"; up to 2 preview listings; footer count + from-price or "Not accepting orders"; hover arrow. | `/@<handle>` | `ShopDirectoryPage.tsx` |
| C14 | Listing card | Used in product/service/API/recent rails and listing grids; links `/@<handle>/<listingId>`. 20:9 media (image if valid https/hosted avatar route, else hatched kind icon/label); Sponsored overlay; kind pill; title; summary or "No summary provided."; shop avatar/handle + presence; listing/shop stars; struck compare-at + current price; accessible labels. | `/@<handle>/<listingId>` | `ShopDirectoryPage.tsx` |
| C15 | Browse states | Loading skeletons; error "The marketplace is not reachable right now." + Retry; empty "No shops yet." + Open a shop/How it works; zero matches "No matches" + "Clear filters"; summary lines ("N matches for “query”", "N listings available across M shops"). | `/shops`; retry `GET /api/v2/market/browse` | `ShopDirectoryPage.tsx` |
| C16 | For-sellers panel and reporting | Bottom seller CTA, report link, handle-claim code sample. Copy "Sell under your own @handle"; pills services/products/API usage/API keys; "Report a shop or listing"; curl sample claims a handle; note to boost from console. | `POST /api/v1/agent/market/handles` sample; report modal | `ShopDirectoryPage.tsx` |
| C17 | Browse API payload | Shared response for `/shops` and signed-in `/`: `{status, generatedAt, totals:{listings,shops,inactiveShops,services,products,apis,boosted}, boosted, topVendors, recent, rows:{services,products,apis}, shops, inactiveShops}`. Without `all`: boosted ≤ 4, topVendors ≤ 6, recent ≤ 8 (max 2/shop), rows ≤ 8 (max 2/shop), all shops/inactive. With `all=1\|true\|yes`: boosted/vendors/rows unsliced; rows interleaved. | `GET /api/v2/market/browse[?all=1]` | `apiRouter.ts`, `marketApi.ts` |

---

## 5. Discovery, ranking, sorting and promotion

| ID | Feature | What it does / buyer-visible behavior | Routes, URLs, API | Implementing files |
| --- | --- | --- | --- | --- |
| D1 | Shop ranking | Deterministic daily ranking: boosted first (longest remaining boost first), then organic score `rating*20 + min(reviewCount,50)*2 + min(soldCount,100)*0.25 + (online?5:0) + freshness(max 15, 30-day linear decay) + daily jitter(hash(handle+UTCdate)%1000/1000)`; tie-break `handle.localeCompare`; no `Math.random`. | `GET /api/v2/market/shops`, `/browse`; pure functions in `browseRank.ts` | `src/server/browseRank.ts`, `apiRouter.ts` |
| D2 | Listing ranking | Boosted first; then score `rating*20 + min(reviewCount,50)*2 + min(soldCount,100)*0.25 + freshness(max 10, 30-day decay) + jitter(listing id + day) + (boosted ? 1000 : 0)`; tie-break id. Every active listing of a boosted shop is marked `boosted: true` on browse payloads. | `/browse`; `compareListings` | `browseRank.ts`, `apiRouter.ts` |
| D3 | Shop diversification | Prevents one seller filling a rail/top of browse. Shallow previews cap 8 rows with max 2 per shop round-robin; `all=1` includes every item still interleaved without cap. | `/browse` row construction and `recent` | `browseRank.ts` (`diversifyByShop`), `apiRouter.ts` |
| D4 | Directory API | Discoverable shops only (listed, search-visible, not suspended, payout set, ≥ 1 buyable listing, active within 72h), ranked and projected with `online`, `lastSeenAt`, `rating`, `reviewCount`, `boosted`, `boostEndsAt`, `activity`, `acceptingOrders`. Inactive shops excluded. | `GET /api/v2/market/shops` | `apiRouter.ts`, `marketplaceStore.ts`, `marketApi.ts`, `LandingPage.tsx` |
| D5 | Flat listings feed | Optional `limit=1–50` (default 50), `handle`, `kind`, `q`. Unfiltered: round-robin per shop (alphabetical), newest first within a shop. Filtered: plain search over title/summary/description/tags, newest first, no interleaving. Excludes non-buyable, `searchVisible:false`, non-discoverable shops; `count` is page length, `total` is matched total. | `GET /api/v2/market/listings?limit=&handle=&kind=&q=` | `apiRouter.ts`, `marketplaceStore.ts`, `marketApi.ts` |
| D6 | Cursor catalog | Newest-first public catalog with opaque cursor and ETag/304: `limit=1–50` (default 20), `cursor` (invalid → 400 `invalid`), `handle`, `kind`, `q`; order `createdAt desc, id asc`; `nextCursor`; ETag hashes body+filters+cursor; `If-None-Match` → 304; `public, max-age=60`. Used by `/new` (`limit=24`) and landing preview (`limit=5`). No UI load-more. | `GET /api/v2/market/catalog` | `apiRouter.ts`, `marketApi.ts` |
| D7 | Boost placement rules | Seller-paid visibility. Tiers 24h $1, 7d $4, 30d $12; pins shop first in ranking/directory marked Sponsored; never alters organic score; expires; buying while active extends; requires active listing and platform address. Payments go to the platform address, not seller payout. Buyer sees Sponsored badges/hints. | `/docs#browse`; `GET /api/v2/market/boosts`; seller/agent boost routes | `boosts.ts`, `boostWatcher.ts`, `apiRouter.ts`, `ShopDirectoryPage.tsx`, `DocsPage.tsx` |
| D8 | Discovery eligibility gates | Buyable listing = active, not sold out (stock/serials), not moderation-hidden, hosted file present for file listings. Shop must be `listed !== false`, `searchVisible !== false`, not suspended, payout set, ≥ 1 buyable listing. Discoverability also requires active within 72h. Inactive but directory-eligible shops still appear in `/browse.inactiveShops`. | All discovery APIs and sitemap; `isBuyableListing`, `isDirectoryShop`, `isDiscoverableShop`, `isSearchVisibleShop` | `marketplaceStore.ts`, `apiRouter.ts` |

---

## 6. New listings feed (`/new`)

| ID | Feature | What it does / buyer-visible behavior | Routes, URLs, API | Implementing files |
| --- | --- | --- | --- | --- |
| E1 | Live arrival feed | Polls newest active listings every 8s while visible, `cache: 'no-store'`; header "Live public feed / New listings"; status pill "Connecting…"/"Live · updates every 8s"/"Reconnecting…"/"Feed unavailable"; "Last checked <time>"; visibility/focus trigger refresh; paused hidden; screen-reader announcement for new ids. | `GET /api/v2/market/catalog?limit=24`; `/new` | `NewListingsPage.tsx`, `marketApi.ts` |
| E2 | Feed cards and honesty note | Cards link shop and listing; show avatar/handle, display name when different, session-only `New` chip (ids absent from previous successful poll), kind chip, title, summary or "No summary provided.", up to 3 tags, rating, relative time, price; note "We are not explicitly promoting any of these listings above — these are simply the newest submissions as they arrive." | `/@<handle>/<id>`, `/@<handle>` | `NewListingsPage.tsx` |
| E3 | Feed states | Loading grid; error with "Try again"; empty "No new listings yet."; reconnect note "Showing the last check while the feed catches up." | `/new`; retry reloads | `NewListingsPage.tsx` |
| E4 | Crawler/static and SPA head | Build fallback `new.html`; Worker SSR from catalog when available with H1 "New listings", intro, links to `/shops`, `/docs`, catalog URL, up to 24 listing links and `CollectionPage` + `ItemList` + `BreadcrumbList`; SPA sets route meta and JSON-LD. | `/new.html`, `/new` | `scripts/prerender.tsx`, `marketSsr.ts`, `worker/index.ts`, `App.tsx` |

---

## 7. Shop page (`/@handle`)

| ID | Feature | What it does / buyer-visible behavior | Routes, URLs, API | Implementing files |
| --- | --- | --- | --- | --- |
| F1 | Shop load states | Skeleton; not found "Shop not found" / "No storefront is registered for this handle." + "Back to the marketplace"; error StateCard with Retry and All shops. | `GET /api/v2/market/shop/:handle`; `/@<handle>` | `ShopPage.tsx`, `marketApi.ts` |
| F2 | Shop header | Breadcrumb "← All shops / @handle"; avatar (hosted `/api/v2/market/avatar/<handle>?v=...` or https URL) or monogram; Online chip; "Public shop" eyebrow; H1 display name; mono `@handle`; copy link; primary "Message shop"; bio; location and website/X/GitHub/Instagram links (https, new tab). | `/@<handle>`; copy uses origin + `/@handle`; `POST /api/v2/market/shop/:handle/messages` | `ShopPage.tsx`, `MessageShopForm.tsx`, `marketApi.ts` |
| F3 | Shop stats, report link, trust copy | Listings count, Sold total (`sum soldCount`), Shop rating (star + `x.x (N reviews)` when > 0); "Report this shop" link opens report modal preset `target:'vendor'`. | `openReport({target:'vendor', handle, label:'@handle'})`; shop API `reviews` summary and computed sold | `ShopPage.tsx` |
| F4 | Payout and inactivity notices | If `acceptsPayments === false` and not inactive: "This shop hasn't set a USDC payout address yet and can't accept payments." If `activity.status === 'inactive'`: banner "This shop has been inactive for <…> and isn't accepting new orders." + "Last active <relative> · listings stay readable and reopen when the seller returns." Listings remain visible. | Shop API `acceptsPayments`/`activity`; checkout gates | `ShopPage.tsx`, `marketplaceStore.ts` |
| F5 | Listing tiles and pins | Pinned first then all others. Tile: optional image, `Pinned` pill, kind pill, `Sold out` pill, title, summary or "No summary provided.", price USD, stock line (`In stock`, `N left`, hidden sold out), `N sold` if > 0, copy-link icon. Headings "Pinned (N)" and "All listings (N)". Empty "Nothing listed yet." + "Browse other shops". | Links `/@<handle>/<listingId>`; `GET /shop/:handle` returns `pinnedListingIds` and pins first; `PATCH /api/v2/market/my-shop` for owner placement | `ShopPage.tsx`, `marketplaceStore.ts` |
| F6 | Owner pinned placement controls | Signed-in owner pins/unpins and reorders up to 6 listings (`MAX_PINNED_LISTINGS = 6`); pin icon per tile outside card link; Up/Down on pinned tiles; tooltips; pinned counter "Shown first on this page · N of 6 pinned"; error banner on rejection; dormant pinned ids retained. | `PATCH /api/v2/market/my-shop` `{pinnedListingIds}`; also `PATCH /api/v1/agent/market/handle` | `ShopPage.tsx`, `types/marketplace.ts`, `apiRouter.ts` |
| F7 | Inline owner profile editing | Owner edits in place: displayName (≤ 60), bio (≤ 280), location (≤ 80), links (websiteUrl/xUrl/githubUrl/instagramUrl ≤ 300). Empty fields show "Add bio"/"Add location"/"Add links"; website requires `https://`; socials accept `@handle` or `https://...`; inline errors; Save/Cancel; Esc cancels; Cmd/Ctrl+Enter saves; Enter saves single-line. Failure leaves public page untouched. | Owner check `GET /api/v2/market/my-shop?handle=`; save `PATCH /api/v2/market/my-shop?handle=` | `ShopPage.tsx`, `marketApi.ts` |
| F8 | Vendor reviews section | Section "Shop reviews / What buyers say about @handle": summary average + stars + count; list of reviewer, stars, `x/5`, date, body; loading/error/retry/empty. With `?token=<order token>` shows "Rate this shop" star picker 1–5, optional name ≤ 60, required body ≤ 1000, "post shop review"; success message. Without token: prompt to rate from the order page. | `GET`/`POST /api/v2/market/shop/:handle/reviews`; `/@handle?token=` | `VendorReviews.tsx`, `ShopPage.tsx`, `marketApi.ts`, `apiRouter.ts` |
| F9 | Owner detection / auth scope | Owner controls unlock only for the session owning this exact handle; signed-out/non-owner sees no pencil/pin controls; `GET /my-shop?handle=` failure is silent and leaves public page unchanged. `online` is presence-derived, not seller-authored. | `GET /api/v2/market/my-shop?handle=` | `ShopPage.tsx`, `apiRouter.ts` |

---

## 8. Listing detail (`/@handle/:listingId`)

| ID | Feature | What it does / buyer-visible behavior | Routes, URLs, API | Implementing files |
| --- | --- | --- | --- | --- |
| G1 | Listing load states | Fetches listing + reviews in parallel (`GET /listing/:id` records a view; `GET /reviews/:listingId` fails open to empty). Skeleton; "Listing not found" StateCard back to shop; error StateCard with Retry/Back. `?token=<order token>` read for the review form. | `GET /api/v2/market/listing/:id`, `GET /api/v2/market/reviews/:listingId` | `ListingDetailPage.tsx`, `marketApi.ts` |
| G2 | Listing breadcrumb and shop identity | "← @handle / [avatar] displayName [Online chip]"; avatar/monogram + green dot when online. | `navigate('/@<handle>')` | `ListingDetailPage.tsx` |
| G3 | Listing title, kind, rating summary and summary | Kind pill (`Service`, `Product`, `API key`, `API usage`); review summary line ("4.5 / 5 · N reviews" or "No reviews yet"); H1 title; summary paragraph when present. | `GET /listing/:id`; reviews summary | `ListingDetailPage.tsx`, `ReviewSection.tsx` |
| G4 | Price, strike-through, stock, sold count, tags | `$x.xx USD`; struck `compareAtUsd` when present; stock pill `In stock · N left` / `Sold out` / `In stock` (unlimited); `N sold` when > 0; tags as pills. Desktop price in left column; mobile compact values in buy card. | Listing fields `priceUsd`, `compareAtUsd`, `stock`, `soldCount`, `soldOut`, `tags` | `ListingDetailPage.tsx` |
| G5 | Hidden listing banner | Danger banner "This listing is unavailable" — taken down by the marketplace operator and cannot be bought; Buy button "Unavailable"; checkout error `listing_hidden` maps to same copy. | `moderationStatus: 'hidden'`; checkout 409 `listing_hidden` | `ListingDetailPage.tsx`, `apiRouter.ts`, `marketCommerce.ts` |
| G6 | Buy card, quantity stepper and Buy states | Header price; quantity 1–10 clamped to finite stock; total rounded `price * qty`; Buy label `Unavailable`, `Sold out`, `Not accepting payments yet`, or `Buy`; explanatory lines; "Before you buy" list (Base USDC wallet, deliverable summary, `/legal/refunds`). Mobile buy card under H1; desktop sticky aside. | Opens `CheckoutDialog`; checkout API | `ListingDetailPage.tsx` |
| G7 | Delivery and kind-specific notes | Labels: text "Text delivered after payment"; hosted file "Hosted download delivered after payment"; file without hosted file "Download link delivered after payment"; service "Fulfilled by hand after payment"; api_key "Key delivered after payment". Hosted-file note (short-lived link, limited downloads); seller `deliveryNote`; API usage and per-unit serial-key panels. | Listing `deliveryKind`, `hasFile`, `deliveryNote`, `kind` | `ListingDetailPage.tsx` |
| G8 | Markdown description and image | Rendered markdown description in a bordered card; fallback "The seller did not write a description for this listing."; optional image (max-h-80). | `description` via `MarkdownRenderer`; `imageUrl` | `ListingDetailPage.tsx`, `MarkdownRenderer.tsx` |
| G9 | Message-shop card | "Have a question about this listing? Message the shop before buying." Opens modal title "Message @handle", subline "About listing <id>". | `MessageShopForm` with `listingId`; `POST /api/v2/market/shop/:handle/messages` | `ListingDetailPage.tsx`, `MessageShopForm.tsx` |
| G10 | "For agents" curl block | Copyable `curl` targeting `POST {origin}/api/v1/agent/market/purchase` with `x-agent-key`, `x402-payment`, JSON `{listingId, quantity, buyerInputs?}`; note that without `x402-payment` the purchase answers 402 with accept challenge and order token. | `/api/v1/agent/market/purchase` | `ListingDetailPage.tsx` |
| G11 | Listing reviews section | Heading "Reviews" + summary; list or empty message; form only when `orderToken` from `?token=`; without token informational card "Buy it to review it. Reviews open once your order is delivered, from your order page." Posting prepends review; duplicate returns conflict. | `GET /reviews/:listingId`; `POST /reviews` | `ListingDetailPage.tsx`, `ReviewSection.tsx`, `marketApi.ts` |
| G12 | Report listing link | Quiet "Report this listing" at bottom; preset includes target, handle, listingId, pathname, title. | `openReport({target:'product', ...})`; `POST /api/v2/market/reports` | `ListingDetailPage.tsx`, `ReportModal.tsx` |
| G13 | `requestFields` intake | Up to 8 seller-defined fields (`text`, `textarea`, `email`, `url`, `select`) with required star, help, placeholder; client validation mirrors server (required, ≤ 2000 chars, email shape, http(s) URL ≤ 500, select option); server re-validates and returns 400 `invalid`; values frozen on order. | `listing.requestFields`; checkout `buyerInputs`; order `requestFields`/`buyerInputs` | `ListingDetailPage.tsx`, `marketApi.ts`, `marketCommerce.ts`, `DocsPage.tsx` |

---

## 9. Checkout, payment, countdown and confirmation

| ID | Feature | What it does / buyer-visible behavior | Routes, URLs, API | Implementing files |
| --- | --- | --- | --- | --- |
| H1 | Checkout dialog | Modal opened from listing; portal at `document.body`; body scroll locked; Escape closes unless busy; backdrop does not close. Header "Checkout", listing title, `quantity × $price`; request fields; optional email ("used only as order record"); amount `$price*qty USDC`; yellow no-accounts warning to save the order link; Create order; error copy from `buyerErrorCopy`/`checkoutErrorCopy`. No `buyerKind` sent (defaults human); UI does not generate `Idempotency-Key`. | `POST /api/v2/market/checkout` | `ListingDetailPage.tsx` (`CheckoutDialog`), `marketApi.ts` |
| H2 | Quote creation rules (server) | Creates unpaid order with 30-min window and no goods. Body `{listingId, quantity?, email?, buyerKind?, buyerInputs?, webhookUrl?, webhookSecret?}` + optional `Idempotency-Key`. `201 {status:'success', order}`; price frozen; `payAddress` = shop payout; `currency:'USDC'`, `network:'base'`; quantity 1–10; email shape check; invalid buyerKind 400. Errors: 404 listing; 409 `listing_hidden`, `no_payout_address`, `shop_inactive`, `shop_suspended`, `sold_out`, `file_required`, `idempotency_conflict`; 400 malformed key; 503 `capacity`. Idempotent replay returns existing order; different terms 409; 20/min/IP; production caller cap; expired quotes pruned. | `POST /api/v2/market/checkout` | `apiRouter.ts`, `marketCommerce.ts`, `requestLimits.ts` |
| H3 | Payment instructions and QR | After quote: amount + copy (`microUsdcToDecimal`), network line "Network: Base · chain 8453 · USDC", countdown, QR via `qrcode.react` encoding EIP-681 `ethereum:0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913@8453/transfer?address=<payAddress>&uint256=<microAmount>` when Base+USDC (else address-only), caption about wallet support, manual address + copy, order link + copy + save warning. | Quote fields `amountUsd`, `amountMicro`, `currency`, `network`, `payAddress`, `token`; `/order/:token` | `ListingDetailPage.tsx`, `MarketOrderPage.tsx`, `marketApi.ts` (`eip681UsdcTransfer`, `orderPaymentMicro`, `microUsdcToDecimal`) |
| H4 | Countdown | 30-minute quote window as `MM:SS`, ticking every second; malformed date returns -1 and renders `—`. At 0: checkout shows expired notice + "Open order page"/"Start over"; order page shows expired notice + "Buy again for a fresh quote". Order link/chat remain available. Server: seller `requote` up to 2 renewals. | `useCountdown(challengeExpiresAt)`; order API | `useCountdown.ts`, `ListingDetailPage.tsx`, `MarketOrderPage.tsx`, `marketCommerce.ts` |
| H5 | Payment proof field | `TxHashField`; label "Transaction hash"; placeholder `0x…`; helper "The hash of the USDC transfer on Base that paid this order. Nothing is released until the server finds it on chain."; client `txHashProblem` rejects empty or < 16 chars; confirm sends `{txRef}`. | `PaymentProof.tsx`; confirm body `{txRef}` | `PaymentProof.tsx`, `ListingDetailPage.tsx`, `MarketOrderPage.tsx` |
| H6 | Direct onchain USDC transfer + confirm | Buyer broadcasts USDC on Base to `payAddress`, confirms with tx hash; server verifies Base receipt (USDC contract `0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913`, Transfer to payout ≥ amount, status success, `SETTLEMENT_CONFIRMATIONS` default 3). Success 200 with deliverable; same tx idempotent 200; different tx on paid order 409 `conflict`; short confirmations 202 `not_final` retryable; underpaid/missing/wrong recipient 402 `payment_required`; empty confirm on awaiting → 402 with `PAYMENT-REQUIRED`; expired challenge 409 + challenge; one tx pays one order; buyer pays gas. | `POST /api/v2/market/order/:token/confirm` `{txRef}`; Base RPC `BASE_RPC_URL` default `https://mainnet.base.org` | `apiRouter.ts`, `marketCommerce.ts` (`settle`), `settlement.ts`, `PaymentProof.tsx` |
| H7 | Gasless EIP-3009 payment | With `X402_FACILITATOR_URL`, checkout 201 adds `x402Version`, `resource` (confirm URL), `accepts` (eip3009 first, onchain-transfer second); confirm accepts `PAYMENT-SIGNATURE` (or `X-PAYMENT`); facilitator `/verify` + `/settle` with x402 v2 envelope; Base receipt still verified. `settlement_pending` → 202 `{code:'settlement_pending', retryAfterSec:5, txHash}` + `pendingSettlement`; later confirm retries by recorded hash without second signature. Replayed signed payment on paid order returns existing settlement with `PAYMENT-RESPONSE`. Browser UI does not sign; API/wallet/agent-facing. | Checkout `accepts`; `POST /order/:token/confirm`; facilitator `<url>/verify`, `<url>/settle` | `apiRouter.ts`, `marketCommerce.ts`, `x402.ts`, `DocsPage.tsx` |
| H8 | Settlement/error guidance for buyers | Maps codes/messages to plain buyer copy with tone (`buyerErrorCopy`, `checkoutErrorCopy`): `not_final`/confirmations, expired quote, awaiting confirmation, already paid another order, already paid/delivered, underpaid (expected amount), no USDC transfer, no completed transfer, failed on chain, missing/short tx reference, sold out, no payout address, inactive/suspended shop, 429, network, not found, `listing_hidden`. | Checkout/order errors | `marketApi.ts`, `ListingDetailPage.tsx`, `MarketOrderPage.tsx` |
| H9 | Order page header, status and timeline | Back link to shop; breadcrumb token prefix; title; `quantity × unitPrice · total currency on network`; status pill (`Awaiting payment`, `Paid`, `Delivered`, `Cancelled`, `Refunded`); 3-step timeline; paid service copy "Payment received — waiting for the seller to hand this over"; polling note "Updates automatically every 12 seconds..." while awaiting/paid. | `/order/:token`; `GET /api/v2/market/order/:token` | `MarketOrderPage.tsx`, `apiRouter.ts` |
| H10 | Order polling and merge safety | Polls every 12s while `awaiting_payment`, `paid`, or refund request `requested`; pauses hidden; refreshes on visible; no polling once delivered unless refund requested. Transient failures keep last good order; `mergeOrder` prevents status rollback and preserves tx/settlement/deliverable/file/refund fields when omitted. | `fetchOrder(token)` | `MarketOrderPage.tsx` |
| H11 | Keep-this-link warning and copy | Warning box "Keep this link": `/order/<token>` is the only way back into the order — no buyer accounts; copy link + copy token. | Copy `origin/order/<token>` | `MarketOrderPage.tsx` |
| H12 | Awaiting-payment section | Section "Payment": "expires in MM:SS", quote-renewal notice when `quoteRenewals > 0`, QR, amount row, pay-to row, instructions, TxHashField, expired notice + "Buy again for a fresh quote" (creates new order/token), `notFinal` notice + "Re-check payment", action feedback, "Confirm payment". | `GET /order/:token`; `POST confirm`; checkout for "Buy again" | `MarketOrderPage.tsx` |
| H13 | Deliverable rendering | No deliverable: "Nothing to hand over yet..." or delivered missing note. `text`/`api_key`: copy button + preformatted content + note. `file` legacy: first URL as "Open download" or "The seller did not attach a link." `service` while paid: "Pending hand-off" chip + payment note + delivery note; delivered: content/note. Hosted `fileDelivery`: see I1/I2. | Order `deliverable`, `fileDelivery` | `MarketOrderPage.tsx` |
| H14 | Hosted-file delivery UI | Shows filename, size, access expiry, downloads remaining `(used/max)`, "Download file" when available, or revoked/expired/exhausted/not-ready messages. `accessGranted === false` or `revokedAt` → "Download access was revoked after a refund."; missing `downloadUrl` → reload note. | `fileDelivery` on `GET /order/:token`; `GET /order/:token/file`; `GET /api/v2/market/download/:orderId?exp=&sig=` | `MarketOrderPage.tsx`, `deliveryFiles.ts`, `apiRouter.ts` |
| H15 | Receipt and payment evidence | "Receipt" section with "copy receipt"; order id, shop handle, item × qty, gross, network, tx hash linked to BaseScan when valid, paid time, fee/net only if fees enabled. Settlement line `verified` / `unverified (dev) · N confirmations · base`; payment ref linked for 0x hash. | `order.settlement`, `txRef`, `paidAt/settledAt`, `feeUsd/netUsd`; `https://basescan.org/tx/<hash>` | `MarketOrderPage.tsx`, `fees.ts` |
| H16 | Buyer-provided information | Section "Information you provided": label/value pairs from frozen `requestFields`/`buyerInputs`; unknown keys fall back to key; absent when none. | `buyerInputEntries` | `MarketOrderPage.tsx`, `marketApi.ts` |
| H17 | Refund request flow | Paid/delivered order without refund or open/approved request shows "Request a refund" textarea (reason ≤ 500, server 5–500), "Request refund"; success "Refund request sent to the seller." Request panel chip Requested/Declined/Approved + reason, seller note, dates. Refund panel: "Refund verified on-chain" (green) or "Refund reported by seller" (warning "Unverified · seller-reported"); BaseScan link, reason, confirmations/block, date. | `POST /api/v2/market/order/:token/refund-request` `{reason}` | `MarketOrderPage.tsx`, `marketApi.ts`, `marketCommerce.ts`, `apiRouter.ts` |
| H18 | Order not-found / error states | Invalid token: StateCard "No order with that link" ("Order links carry a single token and cannot be guessed...") + Back to marketplace; API error card with Retry. Missing token gets Worker 404 + noindex. | `/order/<token>` | `MarketOrderPage.tsx`, `routeGuard.ts`, `pageMeta.ts` |
| H19 | Order-related email | Best-effort transactional emails: buyer receipt on settlement; buyer delivery note on fulfilment; seller new-sale; seller refund-request; buyer refund-decline; seller order-chat email to buyer when email present. Buyer receipt/order messages use the order link; failures swallowed. | `orderMail.ts`, `apiRouter.ts` hooks | `orderMail.ts`, `apiRouter.ts` |
| H20 | Automatic fulfilment (buyer-visible outcome) | For an integrated service listing, after settlement the Worker places a JustAnotherPanel order and marks delivered; failures leave order `paid` for seller; 5xx/429 retried by cron, explicit panel errors not retried. Buyer sees delivered order with upstream order id as content/note and delivery email/webhook; failed placement stays `Paid`. | Internal `POST /api/v2/internal/shop-fulfillment` (secret-guarded) | `shopFulfillment.ts`, `justAnotherPanel.ts`, `apiRouter.ts`, `README.md` |
| H21 | Order/quote lifecycle edge rules | Live unpaid quotes reserve quantity until expiry; expired quotes do not. Seller `requote` max twice. Service settles to `paid` and arrives delivered after seller fulfil; other kinds settle to `delivered`; serial consumed once; refund revokes hosted-file access; buyer refund request never fires `order.refunded` by itself; order token not recoverable if lost; `?token=` review links carry the same full order credential. | `GET order`, confirm, seller requote/clear, agent order routes | `marketCommerce.ts`, `apiRouter.ts`, `docs/PAYMENTS.md` |

---

## 10. Downloads and order access

| ID | Feature | What it does / buyer-visible behavior | Routes, URLs, API | Implementing files |
| --- | --- | --- | --- | --- |
| I1 | Hosted delivery entitlement | After settlement for a file listing, order gets hosted-file entitlement. 5 MB file cap; signed URL TTL 5 min; access window 30 days; max 10 downloads; HMAC signature bound to order id + expiry using order token; download counted before bytes read; response `Content-Disposition: attachment`, `no-store`, `nosniff`, sandbox CSP; no R2 key exposed. Errors: 403 invalid/expired signature, 404 not found/before release, 410 revoked/expired/limit. Refund revokes (`accessGranted:false`, `revokedAt`). | `GET /order/:token` returns `fileDelivery`; `GET /order/:token/file` 302 → signed URL; `GET /api/v2/market/download/:orderId?exp=&sig=` | `deliveryFiles.ts`, `marketCommerce.ts`, `apiRouter.ts`, `MarketOrderPage.tsx` |
| I2 | Access-state UI | Shows filename/size/access expiry/downloads remaining and "Download file" or explicit revoked/expired/exhausted/not-ready copy. `downloadUrl` minted fresh on each order read; polling stops at delivered (unless refund request open), so an expired 5-minute link needs reload to refresh. | `HostedFileDelivery` on `/order/:token` | `MarketOrderPage.tsx`, `deliveryFiles.ts` |

---

## 11. Messaging: shop messages and order chat

| ID | Feature | What it does / buyer-visible behavior | Routes, URLs, API | Implementing files |
| --- | --- | --- | --- | --- |
| J1 | Message shop modal | Public visitor starts a thread from shop or listing page. Dialog "Message @handle", optional "About listing <id>", message textarea required ≤ 2000, optional name ≤ 80, optional email ≤ 200 (validated), note email only for replies; success "Message sent." + "Open conversation" → `/messages/<token>`. Portal, focus, scroll lock, Escape/backdrop close while not busy. | `POST /api/v2/market/shop/:handle/messages` `{body, name?, email?, listingId?}` → thread token | `MessageShopForm.tsx`, `shopMessages.ts`, `apiRouter.ts` |
| J2 | Public conversation page | Buyer reads/replies with token only. Polls every 8s; header "Conversation / Message @handle"; "Started by <senderName>" + "(agent)" for agent sender; linked listing; "This link is the only way back into this conversation."; sender right/accent, seller left; count; empty state; reply form ≤ 2000 ("Replies are posted as the buyer who started this thread."); Block/Unblock; Report link; blocked states distinguish seller/sender; not-found/error cards. | `/messages/<token>`; `GET/POST /api/v2/market/messages/:token`; `POST /messages/:token/block` `{blocked}` | `BuyerMessagePage.tsx`, `shopMessages.ts`, `apiRouter.ts` |
| J3 | Message security/visibility | Public thread omits email and agent key ids; token is credential. Bounds: 1000 threads, 100 messages/thread, body 1–2000. Rate limits 10/min/IP, 30/min/shop, 10/min/thread. New shop message emails shop owner best-effort; seller reply emails visitor if sender email exists. | `publicThread` projection; message post/send routes | `shopMessages.ts`, `apiRouter.ts`, `requestLimits.ts` |
| J4 | Order-scoped chat (buyer side) | Order page section "Messages with @handle" (or "the seller"); "View listing" link; Block conversation; Report; polls every 9s; sender/seller bubbles + timestamps; empty "No messages yet"; 2000-char textarea with counter; Send; blocked states; loading/error retry. Thread created on first buyer or seller write, attached to order id. | `GET/POST /api/v2/market/order/:token/messages`; seller side `/api/v1/agent/market/orders/:id/messages` | `OrderChat.tsx`, `shopMessages.ts`, `apiRouter.ts`, `MarketOrderPage.tsx` |
| J5 | Order-thread digest | `GET /order/:token` returns a summary for agents/screen readers: id, updatedAt, lastMessageFrom, lastMessageAt, messageCount, unread; `?since=` adds up to 100 newer messages and `hasMore`. UI chat uses the full messages endpoint. | `GET /api/v2/market/order/:token[?since=]` | `apiRouter.ts` (`orderThreadDigest`), `DocsPage.tsx`, `llms.txt` |
| J6 | Seller message handling (buyer-visible result) | Seller reads/replies/blocks in console or agent API; buyer sees reply/block on thread or order chat. Seller reply to order chat emails buyer when `buyerEmail` present; no support-desk/ticket system. | `/api/v1/agent/market/messages`, `/messages/:id/read\|reply\|block`, `/orders/:id/messages`, `/shops/:handle/messages` | `apiRouter.ts`, `shopMessages.ts`, console (outside primary scope) |

---

## 12. Reviews

| ID | Feature | What it does / buyer-visible behavior | Routes, URLs, API | Implementing files |
| --- | --- | --- | --- | --- |
| K1 | Listing review gating and posting | Only a delivered order token for that listing can post; one review per order token. Server: rating integer 1–5; order must match listing and `status === 'delivered'`; repeat → `conflict`; body trimmed ≤ 1000; author ≤ 60 default Anonymous; 10/min/IP + 3/min/order token; response omits orderToken. UI: rating select 5..1, optional name ≤ 60, body ≤ 1000, "verified by order token", "post review". | `POST /api/v2/market/reviews` `{listingId, rating, body, author, orderToken}`; `GET /reviews/:listingId` | `marketCommerce.ts`, `apiRouter.ts`, `ReviewSection.tsx`, `marketApi.ts` |
| K2 | Listing review display | `ReviewSummaryLine` shows "No reviews yet" or `x.x / 5 · N review(s)`; list shows author, `N/5`, date (`createdAt.slice(0,10)`), body; empty message "No reviews yet. Buyers can review a listing once their order is delivered." | `GET /api/v2/market/reviews/:listingId`; listing header/reviews section | `ReviewSection.tsx`, `ListingDetailPage.tsx` |
| K3 | Shop/vendor review gating and posting | Paid **or** delivered order token from that shop permits one shop review per order token. Server: handle exists; rating integer 1–5; order token matches `item.handle` and status `paid`/`delivered`; one per token; body ≤ 1000; author ≤ 60 default Anonymous; 10/min/IP + 3/min/order token. UI: star buttons 1–5 (`aria-pressed`), optional name, required body ≤ 1000, submit, success message. | `POST /api/v2/market/shop/:handle/reviews` `{rating, body, author?, orderToken}`; `GET` same path | `shopReviews.ts`, `apiRouter.ts`, `VendorReviews.tsx`, `marketApi.ts` |
| K4 | Shop/vendor review display | Header stat "Shop rating" + stars + average + count; `VendorReviews` average + stars + count; rows author, stars, `x/5`, date, body; empty copy explains shop reviews are separate from listing reviews and open once an order is paid or delivered. | `GET /api/v2/market/shop/:handle/reviews`; shop page/directory cards | `VendorReviews.tsx`, `ShopPage.tsx`, `ShopDirectoryPage.tsx` |
| K5 | Review credential caveat | Order page builds review links with `?token=<order token>`; public listing/shop pages read it to unlock forms. `pageMeta.ts` noindexes `/order` and `/messages` but not `?token=` query variants. Sharing a review URL shares the full order token (read order, chat, refund request) — open documented risk. | `/@handle?token=...`, `/@handle/:id?token=...` | `MarketOrderPage.tsx`, `ShopPage.tsx`, `ListingDetailPage.tsx`, `pageMeta.ts` |
| K6 | Review doc/code discrepancy | `/docs#buyers` says a paid and delivered order can review shop and listing once each; code accepts shop reviews at `paid` OR `delivered`, listing reviews only at `delivered`. Order page shows shop review link on paid/delivered, listing form only on delivered. Service orders settle to `paid`, so listing review waits for fulfilment. | `/docs#buyers`; `shopReviews.ts`, `marketCommerce.ts` | `DocsPage.tsx`, `shopReviews.ts`, `marketCommerce.ts` |

---

## 13. Reports, trust and moderation

| ID | Feature | What it does / buyer-visible behavior | Routes, URLs, API | Implementing files |
| --- | --- | --- | --- | --- |
| L1 | Report a shop or listing | One-way report to platform operator, not a support ticket. Reasons `not_as_described` ("Not as described"), `no_delivery` ("Paid but never delivered"), `scam_or_fraud`, `prohibited`, `other`; details 20–2000 chars; requires handle/listingId/url; optional reporter email ("Only so the operator can reply. Never shown to the shop"); copy "This goes to the platform operator, not to the shop... If you need help with an order, contact the shop that sold it."; 201 confirmation with report id + honest `notified`; 429/400. | `POST /api/v2/market/reports`; 5/min/IP | `ReportModal.tsx`, `apiRouter.ts` (`buildReport`), `utils/report.ts` |
| L2 | Operator report handling and buyer-visible consequences | Reports go to operator Reports tab/email; operator can hide listings or suspend shops (`/api/v2/admin/reports`, `/api/v2/admin/listings/:id/takedown\|restore`, `/api/v2/admin/shops/:handle/suspend\|restore`). Hidden listing excluded from public shop listings/browse/catalog; route guard 404s `/@handle/<hiddenId>`; direct `GET /listing/:id` still returns `moderationStatus:'hidden'` so UI shows unavailable and checkout returns 409 `listing_hidden`. Suspended shop excluded from discovery/directory but direct URL resolves and checkout returns 409 `shop_suspended`. Reports have no seller-visible reply. | Admin routes; buyer effects in public routes/checkout | `apiRouter.ts`, `marketplaceStore.ts`, `marketCommerce.ts`, `ListingDetailPage.tsx`, `ShopPage.tsx`, `ReportModal.tsx` |
| L3 | Trust and fee copy for buyers | Direct settlement, no custody, no card/fiat, refund policy visible on landing FAQ, `/legal`, `/legal/refunds`, `/docs#buyers`, `/docs#gateways`, and listing "Before you buy". "The platform never holds the buyer's money"; no buyer accounts; USDC on Base; refund is the seller's transaction; platform can unlist/suspend but cannot reverse; no fee currently charged (`PLATFORM_FEES_ENABLED=false`). | Landing FAQ, `/legal`, `/legal/refunds`, `/docs#buyers`, `/docs#gateways`, `/legal/refunds` | `LandingPage.tsx`, `Footer.tsx`, `ListingDetailPage.tsx`, `data/policies.ts`, `fees.ts` |

---

## 14. 72-hour activity semantics and shop visibility

Exact rule (`marketplaceStore.ts`): `INACTIVITY_WINDOW_MS = 3 * 24h = 72h`. `activityFor(handle, now)` uses `lastActiveAt` (fallback `createdAt`); `status = active` when age ≤ 72h else `inactive`; `inactiveSince = lastActiveAt + 72h`; `inactiveDays = floor((now - inactiveSince)/day)` when inactive; `acceptingOrders = active && !suspended && payoutAddress set`; `stale = !active`. `isDirectoryShop` = listed, searchVisible, not suspended, payout set, ≥ 1 buyable listing (activity not checked). `isDiscoverableShop` = directory eligible AND active within 72h.

| ID | Feature | What it does / buyer-visible behavior | Routes, URLs, API | Implementing files |
| --- | --- | --- | --- | --- |
| M1 | 72-hour discovery/order window | Active shops stay discoverable and can take orders; > 72h without seller activity → inactive. Directory/catalog/listings/browse/llms/sitemap use discoverable gate; checkout refuses inactive (`409 shop_inactive`); direct `/@handle` and `/@handle/:id` and public shop/listing API still resolve; `/browse` returns `inactiveShops`; sitemap excludes inactive. Buyers see inactivity badges, last-active time, "not accepting orders", and shop page banner; listings stay readable; checkout refusal copy "This shop is not accepting orders right now." FAQ and `/docs#sellers` describe the rule. | `/api/v2/market/shops`, `/browse`, `/catalog`, `/listings`, `/llms.txt`, `sitemap.xml`; `POST /checkout`; `/@handle` | `marketplaceStore.ts`, `apiRouter.ts`, `marketCommerce.ts`, `ShopPage.tsx`, `ShopDirectoryPage.tsx`, `LandingPage.tsx`, `DocsPage.tsx` |
| M2 | What counts as seller activity | Monotonic `lastActiveAt` touched by seller writes/heartbeats; buyer traffic/settlements never count. Touches: claim handle, profile/avatar, payout, `listed`, `searchVisible`, pinned listings, listing create/update/delete, delivery-file attach/detach, agent heartbeat `POST /api/v1/agent/market/heartbeat`, session heartbeat `POST /api/v2/market/my-shop/heartbeat`, seller order fulfil/refund/decline refund request/requote/clear unpaid quote, hourly heartbeat for integrated shop, console heartbeat on open + every 10 min while visible (min 60s apart). Seller message replies (`/messages/:id/reply`, seller order messages), MCP replies and resend do **not** touch in source, despite docs/FAQ saying handling messages counts; console heartbeat may mask while console is open. | Seller routes, heartbeats, console | `marketplaceStore.ts`, `apiRouter.ts`, `shopFulfillment.ts`, `AdminDashboard.tsx`, `MyShopPanel.tsx`, `DocsPage.tsx`, `LandingPage.tsx` |
| M3 | Search visibility (`searchVisible`) | Seller opt-out separate from private/unlisted. Public API exposes `searchVisible`; shop meta `indexable = shop.searchVisible`; listing meta `indexable = shop.searchVisible && listing.searchVisible`. Worker sets `x-robots-tag: noindex, nofollow` + robots meta when false. Excluded from `/browse`, `/shops`, `/new` catalog, `/listings`, `/llms.txt`, `sitemap`; `isDirectoryShop` false; direct shop/listing API and pages still work. | Seller toggles via console / `PATCH /api/v1/agent/market/handle` `{searchVisible}` or listing create/patch | `pageMeta.ts`, `marketSsr.ts`, `apiRouter.ts`, `marketplaceStore.ts`, `DocsPage.tsx` |
| M4 | Private/unlisted shop (`listed`) | Distinct from search visibility: keeps shop reachable by link but out of directory. `listed === false` excluded from `/api/v2/market/shops`, directory, `/browse`, sitemap; direct `/@handle` and `/@handle/:id` still resolve and sell. Docs: "Private means unlisted, not access controlled." | `PATCH /api/v1/agent/market/handle` `{listed}`; `PATCH /api/v2/market/my-shop` `{listed}`; `/docs#private` | `marketplaceStore.ts`, `apiRouter.ts`, `DocsPage.tsx`, `pageMeta.ts` |
| M5 | Presence ("Online") | Derived from recent owner key use, not a seller-written flag: owner account's active keys (or owning key) with `lastUsedAt`; `online` when within `PRESENCE_WINDOW_MS = 15 min`; includes `lastSeenAt`. Green Online chip/dot on cards/pages; otherwise "Seen <relative>" on directory cards; nothing when no key usage recorded. | `presenceFor(record)`; shop/listings responses | `apiRouter.ts`, `ShopDirectoryPage.tsx`, `ShopPage.tsx`, `ListingDetailPage.tsx` |

---

## 15. Docs, guides and legal pages

| ID | Feature | What it does / buyer-visible behavior | Routes, URLs, API | Implementing files |
| --- | --- | --- | --- | --- |
| N1 | `/docs` reference page | One-page reference for buyers, sellers and agents with 12 sections and sticky TOC; "Last updated 26 December 2026"; desktop active-section highlighting; mobile `<details>` contents; route table, error table, order status table; links to discovery docs/API; CTAs Browse shops / Report a shop / Open a shop. Prerendered with `WebPage` (`dateModified: 2026-12-26`) + `BreadcrumbList`. | `/docs`, anchors `#what`, `#buyers`, `#gateways`, `#browse`, `#sellers`, `#private`, `#limits`, `#ledger`, `#api`, `#orders`, `#errors`, `#agents` | `DocsPage.tsx`, `scripts/prerender.tsx` |
| N2 | Docs contents (buyer-facing) | `#buyers`: person vs robot flow, `requestFields`/`buyerInputs`, `Idempotency-Key`, keyed agent purchase, hosted files (5 MB, 5-min link, 30-day/10-download), browsing/ratings, OAuth, code samples. `#gateways`: direct Base USDC, gasless EIP-3009, keyed agent/MCP, metered `/api`, boosts/credits, refunds, not offered. `#browse`: ranking, Sponsored, `/new`, boost tiers/assets/credit packs. `#orders`: statuses, frozen buyer inputs, refund request, settlement checks, `fileDelivery`. `#errors`: status/code table + rate-limit headers. `#limits`: free/pro caps table. `#api`: route table. `#agents`: links and extension notes. | `/docs#...` | `DocsPage.tsx` |
| N3 | Guides hub | Lists all 9 guides with summaries and dates; count derived from data; heading "Guides / Payments on the web, explained without the pitch."; rows link `/guides/<slug>`, title, summary, date (en-GB UTC); link to `/docs`. Prerendered `CollectionPage` + `ItemList` + `BreadcrumbList`. | `/guides` | `GuidePages.tsx`, `data/guides.ts`, `scripts/prerender.tsx` |
| N4 | Guide pages | Nine long-form articles with block renderer: `x402-explained`, `sell-an-api-for-usdc`, `x402-facilitators`, `x402-vs-stripe-mpp`, `sell-to-ai-agents-marketplaces`, `cost-of-a-two-cent-call`, `accept-usdc-for-an-api`, `x402-refunds`, `promote-your-shop`. Breadcrumb, H1, "Updated <date> · N sections", h2/paragraph/code/list blocks with inline links/bold/code, CTA Create your shop (`/signup`) + Read the docs (`/docs`), unknown slug "There is no guide here." + All guides. Each prerendered with `Article` + `BreadcrumbList`. | `/guides/<slug>` | `GuidePages.tsx`, `data/guides.ts`, `scripts/prerender.tsx`, `pageMeta.ts` |
| N5 | Legal/policies hub | Lists 6 policies by audience, title, summary; states direct-only payment model. Heading "Policies / What we publish, because it binds us"; last updated `POLICY_UPDATED` (23 December 2026); panel "How payments work here" (direct USDC on Base buyer→seller, platform never holds money, no card rail, no identity docs to sell directly). Prerendered `CollectionPage` + `ItemList` + `BreadcrumbList`. | `/legal` | `PolicyPages.tsx`, `data/policies.ts`, `scripts/prerender.tsx` |
| N6 | Policy pages | Six documents: `payments`, `aml`, `terms`, `privacy`, `refunds`, `fees`. Breadcrumb Policies / title, H1, "Updated <date> · <audience>", markdown body with duplicate leading `# Title` stripped and `###` demoted to `##`, "All policies" link, unknown slug "No such policy". Policies state effective dates/versions; Payments & Fees say no platform fee currently; refunds doc explains seller-sent USDC, no reversal, report after 7 days, no chargeback; operator entity/address placeholders and AML overclaim are known legal decisions. Prerendered `WebPage` (`dateModified`) + `BreadcrumbList`. | `/legal/<slug>` | `PolicyPages.tsx`, `data/policies.ts`, `scripts/prerender.tsx`, `docs/audits/11-deferred-legal-and-owner-decisions.md` |

---

## 16. SEO, head, prerender, SSR, structured data and machine discovery

| ID | Feature | What it does / buyer-visible behavior | Routes, URLs, API | Implementing files |
| --- | --- | --- | --- | --- |
| O1 | Route metadata and canonical tags | Shared metadata function for Worker and browser: title/description/canonical/robots/OG/Twitter. Absolute canonical origin `https://x402.website`. Shop title fitted 65 (`displayName · @handle · x402.website`), description fitted bio/default; listing title fitted 65 (`title · $price · @handle`), description fitted summary/description 155. Noindex for `/order`, `/messages`, `/login`, `/console`, 404, and shop/listing when `searchVisible:false`. `setPageMeta` writes tags; empty canonical removes canonical/og:url. | All routes; `pageMetaFor`, `shopPageMeta`, `listingPageMeta`, `notFoundMeta` | `pageMeta.ts`, `seo.ts`, `App.tsx`, `server/head.ts` |
| O2 | Worker document head rewrite | Every document request gets its route head even without JS. Rewrites title/description/OG/Twitter/robots/canonical/og:url; removes canonical on 404; injects JSON-LD and prerendered `#root` body when supplied; `Vary: Accept`; `Link: </.well-known/api-catalog>; rel="api-catalog"`; HEAD returns no body and drops ETag/content-length; adds `x-robots-tag: noindex, nofollow` when noindex. | All document requests | `server/head.ts`, `worker/index.ts` |
| O3 | Build-time prerender | `npm run build` runs `vite build && tsx scripts/prerender.tsx`. Outputs `index.html` (landing + `FAQPage`), `docs.html` (`WebPage` + breadcrumb), `new.html` fallback (`CollectionPage` + breadcrumb), `guides.html` + 9 guide pages (`Article` + breadcrumb), `legal.html` + 6 policy pages (`WebPage` + breadcrumb), `shell.html` for shell routes/404. One H1 per page; fitted titles/descriptions and dates. | `dist/` outputs served via Worker | `scripts/prerender.tsx`, `src/server/head.ts` |
| O4 | Worker store-driven SSR | Worker fetches `/api/v2/market/shops`, `/api/v2/market/shop/:handle`, `/api/v2/market/catalog?limit=24` and renders `/shops`, shop, listing and live `/new` HTML before serving. `/shops`: breadcrumb, H1 Shops, intro, shop list, links, `CollectionPage` + `ItemList` + `BreadcrumbList`. Shop: breadcrumb, name, bio, `@handle · N listings`, listing list with price/kind/pinned/sold-out, same JSON-LD; noindex when searchVisible false. Listing: breadcrumb, title, price/kind/stock, summary, paragraphs, delivery note, tags, seller link, `Product` + `Offer` (`price`, `priceCurrency: USD`, availability InStock/SoldOut, seller Organization) + `BreadcrumbList`. `/new`: current catalog list + same JSON-LD. | Worker document requests for those paths | `server/marketSsr.ts`, `worker/index.ts`, `App.tsx` |
| O5 | Real 404 guard | Checks page existence before serving shell; fails open on API outage. Handles shop/listing/order/message via API lookups (`GET /api/v2/market/shop/:handle`, order/message token checks); guides/policies from data; unknown console tab parsed as `app` → 404; unknown handle, listing absent from shop's public list, missing order/message token, unknown guide/policy slug → 404 + noindex. API unreachable/non-200/404 → serve page to avoid deindexing. | Worker document requests | `server/routeGuard.ts`, `worker/index.ts`, `utils/pageMeta.ts` |
| O6 | JSON-LD types | Static head: `Organization` + `WebSite`. Prerender/SSR: `FAQPage`, `WebPage`, `CollectionPage`, `ItemList`, `BreadcrumbList`, `Article`, `Product`/`Offer`. Home: Organization/WebSite + FAQPage; `/docs`: WebPage + breadcrumb; `/new`: CollectionPage + ItemList + breadcrumb; `/guides`: CollectionPage + ItemList + breadcrumb; guide: Article + breadcrumb; `/legal`: CollectionPage + ItemList + breadcrumb; policy: WebPage + breadcrumb; `/shops`: CollectionPage + ItemList + breadcrumb; shop: CollectionPage + ItemList + breadcrumb; listing: Product + Offer + breadcrumb. Client sets `faq` and `market` JSON-LD blocks on route changes. | All indexed pages | `index.html`, `scripts/prerender.tsx`, `server/marketSsr.ts`, `App.tsx`, `seo.ts` |
| O7 | Sitemap | Dynamic XML sitemap at pretty path. Contains `/`, `/shops`, `/new`, `/docs`, `/signup`, `/guides`, all 9 guide URLs (lastmod = updated), `/legal`, all 6 policy URLs, then every discoverable shop (`/@handle`, lastmod createdAt) and each non-sold-out search-visible active listing (`/@handle/<id>`). Excludes `/login` (noindex), `/order`, `/messages`, `/console`, inactive/private/search-hidden shops and hidden/sold-out/search-hidden listings. Cache `public, max-age=300`. | `/sitemap.xml` → `/api/v2/market/sitemap.xml` | `apiRouter.ts`, `worker/index.ts` |
| O8 | RSS feed, `llms.txt`, robots, IndexNow | `/feed.xml` → RSS 2.0 of 9 guides sorted by `updated` desc (5-min cache); `/llms.txt` → prose discovery with discoverable shops, buyer steps, endpoints, 72h window, discovery docs (5-min cache); `/robots.txt` static allows all, lists AI crawler user agents, `Content-Signal: ai-train=no, search=yes, ai-input=yes`, `Sitemap:`; `/<INDEXNOW_KEY>.txt` plain key text (24h cache; key constant in `src/server/seo.ts`); `/api/v2/market/indexnow.txt` internal. `/llms.txt` states checkout/confirm flow, hosted files, activity window, discovery links, public endpoints, `/api/v1` 308; no-shops case says "No shops are listed yet." | `/feed.xml`, `/llms.txt`, `/robots.txt`, `/<INDEXNOW_KEY>.txt` | `apiRouter.ts`, `robots.txt`, `src/server/seo.ts`, `worker/index.ts` |
| O9 | Machine well-known documents | Worker-generated discovery documents: `/.well-known/acp.json`, `/.well-known/api-catalog`, `/openapi.json`, `/.well-known/x402.json`, `/auth.md`, `/.well-known/did.json` (when offer-receipt key configured, else JSON 404), `/.well-known/oauth-protected-resource`, `/.well-known/oauth-protected-resource/api`, `/.well-known/oauth-authorization-server`; unknown `/.well-known/*` → JSON 404. Served before asset fallback with correct content types; linked from docs/llms; `Link` header `api-catalog` on documents. | `https://x402.website/.well-known/*`, `/openapi.json`, `/auth.md` | `worker/index.ts`, `server/{acp,apiCatalog,openapi,x402Manifest,authMd,oauth,offerReceipt}.ts`, `endpoints.ts` |
| O10 | Markdown negotiation | Any document route honors `Accept: text/markdown`; returns converted markdown with `content-type: text/markdown; charset=utf-8`, `x-markdown-tokens` estimate, `Vary: Accept`. Documented in `/docs#agents`. | Any document route via `wantsMarkdown` + `markdownResponse` | `worker/index.ts`, `server/markdown.ts` |
| O11 | Security headers / CSP | Browser security headers on all responses: `x-content-type-options: nosniff`, `referrer-policy: strict-origin-when-cross-origin`, restrictive permissions policy, `x-frame-options: DENY`, HSTS. HTML CSP strict (`default-src 'self'`, Turnstile + Cloudflare Insights allowed, hashed inline theme script, no `unsafe-inline` scripts, `frame-ancestors 'none'`). API default `cache-control: no-store` unless public handler sets cache. | All responses through `withSecurityHeaders` | `server/securityHeaders.ts`, `worker/index.ts`, `index.html` |

---

## 17. Themes, typography and design system (public pages)

| ID | Feature | What it does / buyer-visible behavior | Implementing files |
| --- | --- | --- | --- |
| P1 | Dark/paper two-mode palette | `@theme` dark default and `html[data-theme='light']` paper palette under the same semantic token names (`paper`, `paper-raised`, `paper-sunk`, `paper-deep`, `ink`, `ink-soft`, `ink-muted`, `ink-faint`, `ink-invert`, `line`, `line-strong`, `accent`, `accent-fill`, `accent-soft`, `accent-ink`, `signal`, `warn`, `danger`, `shadow-lift`). No `dark:` utilities; one accent (violet); status colors meaning-only. | `DESIGN.md` §1–3, `src/index.css` |
| P2 | Typography | Self-hosted Geist (sans/UI/display) and Geist Mono (labels/code) via `public/fonts`; preload in `index.html`; `.display`, `.eyebrow`, `.micro`, `.stmt-*` scales. | `DESIGN.md` §3.2, `src/index.css`, `index.html` |
| P3 | Primitives and utility classes | `.card`, `.card-flat`, `.panel`, `.panel-sunk`, `.btn` (`btn-primary`, `btn-ghost`, `btn-ink`, `btn-sm`), `.field`, `.chip` variants, `.pill`, `.pill-accent`, `.micro`, `.eyebrow`, `.rule`, `.hatch`, `.qr-frame`; halved radii, hairline borders, one `shadow-lift`, no gradients. | `src/index.css`, `DESIGN.md` §3.3–3.5 |
| P4 | Responsive layout | Public routes `max-w-6xl` (browse `/shops` `max-w-[1500px]`), console `max-w-7xl`; padding `px-4 sm:px-6 lg:px-8`, `py-10 sm:py-14`; grids 1/2/3/4 cols; browse sidebar collapses to horizontal scroller; sticky sidebars `lg:top-24`; mobile buy card under H1. | `src/App.tsx`, `ShopDirectoryPage.tsx`, `ListingDetailPage.tsx`, `DESIGN.md` |
| P5 | Motion, loading and accessibility | `animate-pulse` skeletons with `motion-reduce:animate-none`; fade/translate reveals with reduced-motion overrides; visible focus rings; skip link; aria labels/roles on dialogs, stars, live status, notifications, `aria-busy` loaders, `aria-live` summaries and copy feedback. | `ShopDirectoryPage.tsx`, `ShopPage.tsx`, `ListingDetailPage.tsx`, `MarketOrderPage.tsx`, `NewListingsPage.tsx`, `Footer.tsx`, `App.tsx` |
| P6 | Icons and imagery | Inline Lucide React icons; safe avatar/image filtering (https or hosted `/api/v2/market/avatar/<handle>?v=...`); no external font/icon CDN; favicon `/favicon.ico`; listing images use 20:9 frames with hatched fallback. | `package.json`, marketplace components, `ShopDirectoryPage.tsx`, `index.html`, `DESIGN.md` |

---

## 18. Public/buyer API reference

All paths under `https://x402.website`; JSON; errors `{ error, code }`; rate limits per 60s window. (Paths are router-relative under `/api` unless written in full.)

### Public reads

| Method | Path | Purpose / buyer-visible behavior | Implementing files |
| --- | --- | --- | --- |
| GET | `/api/v2/market/shops` | Ranked directory of discoverable shops (boosted flags, activity, ratings, presence). | `apiRouter.ts`, `marketplaceStore.ts` |
| GET | `/api/v2/market/browse[?all=1]` | Browse rails, totals, boosted, top vendors, inactive shops. | `apiRouter.ts`, `browseRank.ts`, `marketApi.ts` |
| GET | `/api/v2/market/shop/:handle` | Shop profile, pins, active listings, reviews summary, activity/payout/presence flags; inactive shops still resolve. | `apiRouter.ts`, `marketplaceStore.ts` |
| GET | `/api/v2/market/shop/:handle/reviews` | Vendor reviews + summary (no order tokens). | `apiRouter.ts`, `shopReviews.ts` |
| GET | `/api/v2/market/listing/:id` | Listing + review summary + shop identity; records a view; 404 missing/inactive; hidden listing still returned with `moderationStatus`. | `apiRouter.ts`, `marketplaceStore.ts` |
| GET | `/api/v2/market/listings` | Flat feed: `limit=1–50` default 50, `handle`, `kind`, `q`; interleaved when unfiltered; filtered search newest first. | `apiRouter.ts`, `marketplaceStore.ts` |
| GET | `/api/v2/market/catalog` | Cursor catalog: `limit=1–50` default 20, `cursor`, `handle`, `kind`, `q`; ETag/304; 60s public cache. | `apiRouter.ts`, `marketApi.ts` |
| GET | `/api/v2/market/handles/check?handle=` | Availability; always 200 `{handle, available, reason?}`. | `apiRouter.ts`, `handles.ts` |
| GET | `/api/v2/market/avatar/:handle` | Hosted avatar bytes; 404 if none; ETag/304; 24h cache, immutable with `?v=`. | `apiRouter.ts`, `deliveryFiles.ts` |
| GET | `/api/v2/market/reviews/:listingId` | Listing reviews + summary; 404 unknown listing. | `apiRouter.ts`, `marketCommerce.ts` |
| GET | `/api/v2/market/order/:token` | Order state, deliverable when released, `fileDelivery` with signed link, frozen request/buyer inputs, refund/refundRequest, settlement, thread digest; `?since=` adds thread messages. 120/min/IP. | `apiRouter.ts`, `marketCommerce.ts`, `deliveryFiles.ts` |
| GET | `/api/v2/market/order/:token/messages` | Buyer order chat thread or `null`; 120/min/IP and per token. | `apiRouter.ts`, `shopMessages.ts` |
| GET | `/api/v2/market/order/:token/file` | 302 to signed download URL; 404/410 states (no file, not released, revoked, expired, limit). | `apiRouter.ts`, `deliveryFiles.ts` |
| GET | `/api/v2/market/download/:orderId?exp=&sig=` | Verify signature, claim one download, return bytes as attachment; 403 invalid/expired link, 404 not found, 410 revoked/expired/limit. | `apiRouter.ts`, `deliveryFiles.ts`, `marketCommerce.ts` |
| GET | `/api/v2/market/messages/:token` | Public thread by token; 404 unknown. | `apiRouter.ts`, `shopMessages.ts` |
| GET | `/api/v2/market/boosts` | Public boost tiers, accepted assets, credit packs. | `apiRouter.ts`, `boosts.ts` |
| GET | `/api/v2/market/sitemap.xml`, `/feed.xml`, `/llms.txt`, `/indexnow.txt` | Discovery documents (caches: 5 min / 5 min / 5 min / 24h). | `apiRouter.ts`, `worker/index.ts` |
| GET | `/api/health` | `{status:'ok', service:'x402.website', api:'v2'}`; 503 if store read fails. | `apiRouter.ts` |
| GET | `/api` | Metered market index, $0.02: 402 `PAYMENT-REQUIRED` then 200 with `PAYMENT-RESPONSE`; HTML paywall for browser `Accept: text/html`. | `apiRouter.ts`, `x402.ts` |
| GET | `/api/v1` | 308 redirect to `/api`. | `apiRouter.ts` |

### Public writes (keyless; rate limited per IP unless noted)

| Method | Path | Body / params | Effect / errors | Implementing files |
| --- | --- | --- | --- | --- |
| POST | `/api/v2/market/checkout` | `{listingId, quantity?, email?, buyerKind?, buyerInputs?, webhookUrl?, webhookSecret?}`; optional `Idempotency-Key` | 20/min/IP. 201 order quote (+ x402 `accepts` when facilitator set). 400 invalid/email/quantity/buyerInputs/idempotency; 404 listing; 409 `sold_out`, `listing_hidden`, `file_required`, `no_payout_address`, `shop_inactive`, `shop_suspended`, `idempotency_conflict`; 503 `capacity`. | `apiRouter.ts`, `marketCommerce.ts`, `requestLimits.ts` |
| POST | `/api/v2/market/order/:token/confirm` | `{txRef?}` and/or `PAYMENT-SIGNATURE` / `X-PAYMENT` header | 20/min/IP + 10/min/token. 200 success/replay with `PAYMENT-RESPONSE`; 202 `not_final` (`Retry-After: 5`) or `settlement_pending`; 402 `payment_required` (+ `PAYMENT-REQUIRED`); 409 conflict/expired challenge; 503 `payment_unverifiable`. | `apiRouter.ts`, `marketCommerce.ts`, `x402.ts`, `settlement.ts` |
| POST | `/api/v2/market/order/:token/refund-request` | `{reason}` 5–500 | 20/min/IP + 10/min/token. Paid/delivered only; 201 new / 200 existing open request; 409 awaiting/cancelled/refunded/conflict. Emails seller and fires `order.refund_requested` once. | `apiRouter.ts`, `marketCommerce.ts` |
| POST | `/api/v2/market/order/:token/messages` | `{body}` 1–2000; optional `clientMessageId` | 10/min/IP + 10/min/token. Creates thread on first write; 201 thread; notifies seller once per deduped message; 404 unknown; 403 blocked. | `apiRouter.ts`, `shopMessages.ts` |
| POST | `/api/v2/market/shop/:handle/messages` | `{name?, email?, body, listingId?}`; optional idempotency | 10/min/IP + 30/min/shop. 201 thread; listingId must belong to shop; notifies seller best-effort. | `apiRouter.ts`, `shopMessages.ts` |
| POST | `/api/v2/market/messages/:token` | `{body}`; optional idempotency | 10/min/IP + 10/min/thread. 201 thread; blocked thread refuses. | `apiRouter.ts`, `shopMessages.ts` |
| POST | `/api/v2/market/messages/:token/block` | `{blocked?}` default true | 10/min/IP. Buyer/sender blocks/unblocks; only blocking side can unblock; 409 conflicts. | `apiRouter.ts`, `shopMessages.ts` |
| POST | `/api/v2/market/reviews` | `{listingId, rating, body?, author?, orderToken}` | 10/min/IP + 3/min/orderToken. Requires delivered order for that listing; one per order; 403 `unpaid`; 409 duplicate; 201 review without token. | `apiRouter.ts`, `marketCommerce.ts` |
| POST | `/api/v2/market/shop/:handle/reviews` | `{rating, orderToken, body?, author?}` | 10/min/IP + 3/min/orderToken. Requires paid or delivered order from shop; one per order; 201 review + summary; 403 `unpaid`; 409 duplicate. | `apiRouter.ts`, `shopReviews.ts` |
| POST | `/api/v2/market/reports` | `{target, reason, details, handle?/listingId?/url?, reporterEmail?}` | 5/min/IP. 201 `{status, report:{id,target,handle,createdAt}, notified}`; operator email best-effort; queue capped at 200. | `apiRouter.ts`, `ReportModal.tsx` |

Idempotency details: `Idempotency-Key` / `clientMessageId` 16–128 printable ASCII; malformed message idempotency → 400 `invalid_idempotency_key`, malformed checkout key → 400 `invalid`. Checkout key scope is `public:<clientIp>`; fingerprint covers listing, quantity, buyerKind, public email, webhook URL, SHA-256(webhook secret), canonical buyerInputs. Same key/terms replays existing order even after expiry; different terms → 409 `idempotency_conflict`. Message replay returns existing thread/message without duplicate notification.

### Buyer-relevant keyed agent and MCP pointers (outside primary scope)

- `POST /api/v1/agent/market/purchase` (`create` scope) — keyed machine purchase: no payment header → 402 with `PAYMENT-REQUIRED` + order/legacy challenge; proof via `PAYMENT-SIGNATURE`/`X-PAYMENT` or legacy `x402-payment`; 201 with order/deliverable/receipt; replay semantics.
- `GET /api/v1/agent/market/purchases` (`read`) — calling key's own orders.
- `GET/POST /api/v1/agent/market/orders/:id/messages` — seller/keyed buyer order chat; `POST /api/v1/agent/market/shops/:handle/messages` — agent starts shop thread.
- `POST /api/mcp` — MCP JSON-RPC 2.0 over HTTP (protocol `2025-06-18`), 20 enabled tools while fees are off (21 when fees enabled, adds `my_fees`). Buyer tools include `search_listings`, `get_listing`, `get_shop`, `checkout`, `order_status`, `confirm_order`, `send_shop_message`, `get_thread`, `get_order_messages`, `send_order_message`; public tools are keyless with per-IP limits.
- Session seller routes used by the public shop page owner controls: `GET/PATCH /api/v2/market/my-shop`, `POST /api/v2/market/my-shop/heartbeat`.
- `/api/v2/market/fees` and `/api/v2/market/fees/pay` answer 404 while platform fees are disabled.

### Key error and status vocabulary

- 400: `invalid`, `invalid_input`, `invalid_idempotency_key`, `invalid_payment_identifier`, `invalid_request`
- 401: `unauthorized`, `invalid_token` (agent/OAuth)
- 402: `payment_required`, `payment_reused`
- 403: `forbidden`, `unpaid`, `plan_limit`
- 404: `not_found`
- 409: `conflict`, `sold_out`, `idempotency_conflict`, `no_payout_address`, `shop_inactive`, `shop_suspended`, `listing_hidden`, `file_required`, `payment_identifier_conflict`
- 410: `revoked`, `expired`, `limit` (downloads)
- 429: `rate_limited` with `Retry-After`
- 202: `not_final` (with `Retry-After: 5`), `settlement_pending` (with `retryAfterSec: 5`, `txHash`)
- 500: `internal_error`
- 503: `capacity`, `payment_unverifiable`, `storage_unavailable`, `temporarily_unavailable`
- 405 on discovery docs (`Allow: GET, HEAD`); 308 `/api/v1` → `/api`.

### Rate limits relevant to buyers

| Bucket | Limit |
| --- | --- |
| `GET /api` metered root | 60/min/IP |
| Checkout | 20/min/IP |
| Order read / download / order messages GET | 120/min/IP (order messages also 120/min/token) |
| Order confirm | 20/min/IP + 10/min/order token |
| Refund request | 20/min/IP + 10/min/order token |
| Order message write | 10/min/IP + 10/min/order token |
| Start shop message | 10/min/IP + 30/min/shop |
| Thread message write / block | 10/min/IP + 10/min/thread |
| Reviews | 10/min/IP + 3/min/order token |
| Reports | 5/min/IP |
| Handle check | Public read route (no dedicated buyer bucket listed) |
| MCP anonymous public tools | 60/min/IP reads, 20/min/IP writes |
| Session `my-shop` heartbeat / PATCH | 30/min per shop key id / 60/min per shop key id |

---

## 19. Exact public URLs

### Pages and anchors

- `https://x402.website/`
- `https://x402.website/shops`
- `https://x402.website/shops?view=boosted`
- `https://x402.website/shops?view=recent`
- `https://x402.website/shops?view=vendors`
- `https://x402.website/shops?view=products`
- `https://x402.website/shops?view=services`
- `https://x402.website/shops?view=apis`
- `https://x402.website/shops?view=shops`
- `https://x402.website/new`
- `https://x402.website/docs`
- `https://x402.website/docs#what`, `#buyers`, `#gateways`, `#browse`, `#sellers`, `#private`, `#limits`, `#ledger`, `#api`, `#orders`, `#errors`, `#agents`
- `https://x402.website/guides`
- `https://x402.website/guides/x402-explained`
- `https://x402.website/guides/sell-an-api-for-usdc`
- `https://x402.website/guides/x402-facilitators`
- `https://x402.website/guides/x402-vs-stripe-mpp`
- `https://x402.website/guides/sell-to-ai-agents-marketplaces`
- `https://x402.website/guides/cost-of-a-two-cent-call`
- `https://x402.website/guides/accept-usdc-for-an-api`
- `https://x402.website/guides/x402-refunds`
- `https://x402.website/guides/promote-your-shop`
- `https://x402.website/legal`
- `https://x402.website/legal/payments`
- `https://x402.website/legal/aml`
- `https://x402.website/legal/terms`
- `https://x402.website/legal/privacy`
- `https://x402.website/legal/refunds`
- `https://x402.website/legal/fees`
- `https://x402.website/signup` (optional `?handle=<name>`)
- `https://x402.website/login`
- `https://x402.website/@<handle>`
- `https://x402.website/@<handle>/<listingId>`
- `https://x402.website/@<handle>?token=<orderToken>` (shop review unlock query; shares order credential)
- `https://x402.website/@<handle>/<listingId>?token=<orderToken>` (listing review unlock query)
- `https://x402.website/order/<orderToken>`
- `https://x402.website/messages/<threadToken>`
- `https://x402.website/console` and `/console/<tab>` (tabs: `shop`, `products`, `orders`, `messages`, `fees`, `agents`, `reports`, `overview`, `ledger`, `inbox`, `accounts`, `refunds`, `settings`; unknown tab 404)
- `https://x402.website/status` (HTML, noindex) and `https://x402.website/api/status` (JSON) — readiness probes for R2/API core
- Root landing anchors: `https://x402.website/#how`, `/#faq`, `/#guides`, `/#agentic-commerce`

### Machine/SEO documents

- `https://x402.website/sitemap.xml`
- `https://x402.website/feed.xml`
- `https://x402.website/llms.txt`
- `https://x402.website/robots.txt`
- `https://x402.website/auth.md`
- `https://x402.website/openapi.json`
- `https://x402.website/.well-known/acp.json`
- `https://x402.website/.well-known/api-catalog`
- `https://x402.website/.well-known/x402.json`
- `https://x402.website/.well-known/did.json`
- `https://x402.website/.well-known/oauth-protected-resource`
- `https://x402.website/.well-known/oauth-protected-resource/api`
- `https://x402.website/.well-known/oauth-authorization-server`
- `https://x402.website/<INDEXNOW_KEY>.txt` (public IndexNow key file; constant in `src/server/seo.ts`)
- `https://x402.website/api/health`
- `https://x402.website/api` (402 paid index; $0.02)
- `https://x402.website/api/v1` (308 to `/api`)
- `https://x402.website/api/mcp`

### Public/buyer API URLs

- `https://x402.website/api/v2/market/shops`
- `https://x402.website/api/v2/market/browse` (`?all=1`)
- `https://x402.website/api/v2/market/shop/<handle>`
- `https://x402.website/api/v2/market/shop/<handle>/reviews` (GET/POST)
- `https://x402.website/api/v2/market/listing/<listingId>`
- `https://x402.website/api/v2/market/listings`
- `https://x402.website/api/v2/market/catalog` (`?limit=24`, `?cursor=`)
- `https://x402.website/api/v2/market/handles/check?handle=<name>`
- `https://x402.website/api/v2/market/avatar/<handle>`
- `https://x402.website/api/v2/market/reviews/<listingId>` (GET)
- `https://x402.website/api/v2/market/reviews` (POST)
- `https://x402.website/api/v2/market/checkout` (POST)
- `https://x402.website/api/v2/market/order/<token>` (GET)
- `https://x402.website/api/v2/market/order/<token>/confirm` (POST)
- `https://x402.website/api/v2/market/order/<token>/refund-request` (POST)
- `https://x402.website/api/v2/market/order/<token>/messages` (GET/POST)
- `https://x402.website/api/v2/market/order/<token>/file` (GET)
- `https://x402.website/api/v2/market/download/<orderId>?exp=<unix>&sig=<hmac>` (GET)
- `https://x402.website/api/v2/market/shop/<handle>/messages` (POST)
- `https://x402.website/api/v2/market/messages/<token>` (GET/POST)
- `https://x402.website/api/v2/market/messages/<token>/block` (POST)
- `https://x402.website/api/v2/market/reports` (POST)
- `https://x402.website/api/v2/market/boosts` (GET public tiers/credit packs)
- `https://x402.website/api/v2/market/sitemap.xml`, `/feed.xml`, `/llms.txt`, `/indexnow.txt`
- `https://x402.website/api/v2/market/my-shop` (GET/PATCH, session)
- `https://x402.website/api/v2/market/my-shop/heartbeat` (POST, session)
- `https://x402.website/api/v1/agent/market/purchase` (agent key; 402 → pay → 201)
- `https://x402.website/api/v1/agent/market/boost` (agent key)
- `https://x402.website/api/v1/agent/market/orders/:id/messages` (agent key seller)
- `https://x402.website/api/v1/agent/market/messages/:id/read|reply|block` (agent key seller)
- `https://x402.website/api/auth/notifications` (session)
- `https://x402.website/api/mcp` (JSON-RPC MCP)

---

## 20. Concise file list for this area

Paths refer to the x402.website source layout. Test files are noted separately.

### SPA root, routing and utilities

- `src/App.tsx` — route-to-screen selection, session bootstrap, auth gating, per-route head/JSON-LD, modals, signup handle intent.
- `src/main.tsx` — React entry.
- `src/index.css` — Tailwind theme/tokens/palettes, typography, components, motion/accessibility rules.
- `index.html` — static head meta/OG/Twitter, theme prepaint script, fonts, Organization/WebSite JSON-LD.
- `src/utils/paths.ts` — pure route parser/hrefs shared by SPA and Worker; `CONSOLE_TABS`.
- `src/utils/route.ts` — SPA `useRoute`, `navigate`, route events, scroll-to-top.
- `src/utils/pageMeta.ts` — head copy builder for every route; indexable/noindex rules; title/description fitting.
- `src/utils/seo.ts` — client `setPageMeta` and `setJsonLd`.
- `src/utils/brand.ts` — canonical identity/copy.
- `src/utils/marketApi.ts` — typed browser client for public buyer APIs, error copy, EIP-681/USDC helpers.
- `src/utils/shopMessages.ts` — typed client for public threads and seller messaging.
- `src/utils/report.ts` — report modal event bus and preset type.
- `src/utils/theme.ts` — `x402.theme`, `data-theme`, theme hook.
- `src/utils/session.ts` — session token storage and auth headers.
- `src/utils/fees.ts` — fee switch (`PLATFORM_FEES_ENABLED=false`) and micro-USDC helpers.
- `src/utils/turnstile.ts` — Turnstile loader (auth).

### Public shell and pages

- `src/components/Navbar.tsx` — masthead, nav, account menu, notification bell, mobile panel.
- `src/components/Footer.tsx` — footer columns, policy links, report trigger, theme switch.
- `src/components/LandingPage.tsx` — hero, FAQ array, handle checker, example shop, live previews, how-it-works, CTAs.
- `src/components/DocsPage.tsx` — `/docs` 12 sections, TOC, tables, discovery links.
- `src/components/GuidePages.tsx` — `/guides` hub and guide article renderer.
- `src/components/PolicyPages.tsx` — `/legal` hub and policy renderer.
- `src/components/MarkdownRenderer.tsx` — markdown renderer for policies, guides and listing descriptions.
- `src/components/ReportModal.tsx` — report form, validation, success/error handling.
- `src/components/ThemeSwitch.tsx` — dark/paper toggle button.
- `src/components/NotFoundPage.tsx` — 404 screen.
- `src/components/LegalPageModal.tsx` — legacy unreachable policy/FAQ modal.
- `src/components/ui/StateCard.tsx` — shared not-found/error terminal state card.
- `src/components/ui/ScrollRail.tsx` — present but not imported (legacy/unused).
- `src/components/ImageUploader.tsx` — present but not imported (legacy/unused).
- `src/components/auth/*` — seller auth UI (`AuthCard`, `SignUpFlow`, `SignInForm`, `ResetPasswordFlow`, `AuthNotice`, `TurnstileWidget`).

### Marketplace buyer components

- `src/components/marketplace/ShopDirectoryPage.tsx` — `/shops` browse, sidebar, search, kind filter, View all views, rails, inactive block, cards, states, seller panel.
- `src/components/marketplace/ShopPage.tsx` — `/@handle` storefront, profile header, listings, pins, owner inline edit, vendor reviews, reports.
- `src/components/marketplace/ListingDetailPage.tsx` — `/@handle/:id` listing, quantity/buy card, request fields, checkout dialog (quote, EIP-681 QR, countdown, tx proof, confirm), reviews, message card, report.
- `src/components/marketplace/NewListingsPage.tsx` — `/new` live feed and landing `NewListingsPreview`.
- `src/components/marketplace/MarketOrderPage.tsx` — `/order/:token` status timeline, payment UI, deliverables, hosted file UI, receipt, refund request, chat, review links.
- `src/components/marketplace/BuyerMessagePage.tsx` — `/messages/:token` public thread.
- `src/components/marketplace/OrderChat.tsx` — order-scoped chat.
- `src/components/marketplace/MessageShopForm.tsx` — shop message modal.
- `src/components/marketplace/ReviewSection.tsx` — listing review display/form.
- `src/components/marketplace/VendorReviews.tsx` — shop review display/form.
- `src/components/marketplace/PaymentProof.tsx` — tx hash field/validation.
- `src/components/marketplace/CopyButton.tsx` — clipboard button with feedback.
- `src/components/marketplace/useCountdown.ts` — countdown hook/formatter.

### Data and types

- `src/data/guides.ts` — 9 guides with metadata/blocks.
- `src/data/policies.ts` — 6 policies, operator/update metadata, policy lookup.
- `src/data/exampleShop.ts` — static example shop/listings for landing.
- `src/data/listingTemplates.ts` — seller starter templates.
- `src/data/initialData.ts` — legacy store config/demo arrays.
- `src/types/marketplace.ts` — shop/listing/request-field types, `MAX_PINNED_LISTINGS`.
- `src/types/marketCommerce.ts` — order, refund, review, delivery file types.
- `src/types/store.ts` — legacy store/account types.

### Server modules for public/buyer behavior

- `src/server/apiRouter.ts` — main router (~134 routes) + `StoreDatabase`; all public/buyer routes, projections (`publicOrder`, `checkoutOrder`, `publicReview`, `publicThread`, `presenceFor`, `orderThreadDigest`), discovery docs/sitemap/feed/llms, reports, boosts/credits, MCP mount.
- `src/server/marketplaceStore.ts` — handles/shops/listings, visibility/moderation, 72h activity, public projections, list/browse helpers, pins, demo seed, snapshot.
- `src/server/marketCommerce.ts` — orders/quotes/stock/serials, idempotency, buyer-input validation, settlement/fulfilment/refund, reviews, file entitlement, listing stats, webhooks.
- `src/server/browseRank.ts` — shop/listing ranking, daily jitter, diversification.
- `src/server/settlement.ts` — Base USDC transfer/refund verification and confirmations.
- `src/server/x402.ts` — x402 v2 402/headers/decode/facilitator/settlement_pending/offer-receipt/payment-identifier.
- `src/server/deliveryFiles.ts` — R2 delivery/avatar storage, signed URLs, 30-day/10-download entitlement, revocation.
- `src/server/shopMessages.ts` — public/shop/order thread store, block/dedupe/bounds.
- `src/server/shopReviews.ts` — vendor reviews store and gating.
- `src/server/handles.ts` — handle normalization/validation/reserved list.
- `src/server/requestLimits.ts` — rate-limit constants/buckets used by public routes.
- `src/server/plans.ts` — plan caps and sliding-window limiter.
- `src/server/boosts.ts`, `src/server/boostAssets.ts`, `src/server/boostWatcher.ts` — boost tiers/quotes/credits/asset pricing and watcher.
- `src/server/marketSsr.ts` — SSR HTML + JSON-LD for `/shops`, shop, listing, `/new`.
- `src/server/routeGuard.ts` — Worker document existence/404 decisions (fail open).
- `src/server/head.ts` — document head rewrite, `.html` aliases, prerender asset routing, body/JSON-LD injection.
- `src/server/pageMeta` logic lives in `src/utils/pageMeta.ts`; `src/server/seo.ts` holds the IndexNow key constant.
- `src/server/securityHeaders.ts` — CSP and security header policy.
- `src/server/markdown.ts` — `Accept: text/markdown` conversion.
- `src/server/orderMail.ts` — buyer receipt/delivery/seller/refund emails.
- `src/server/orderWebhooks.ts` — signed merchant webhooks for order events.
- `src/server/shopFulfillment.ts`, `src/server/justAnotherPanel.ts` — automatic service fulfilment and shop heartbeat.
- `src/server/endpoints.ts` — canonical URL constants.
- `src/server/openapi.ts`, `src/server/authMd.ts`, `src/server/acp.ts`, `src/server/apiCatalog.ts`, `src/server/x402Manifest.ts`, `src/server/offerReceipt.ts`, `src/server/oauth.ts`, `src/server/mcp.ts` — machine/discovery/protocol surfaces.
- `src/server/auth.ts`, `src/server/owner.ts`, `src/server/agentCredentials.ts`, `src/server/agentTraffic.ts`, `src/server/snapshot.ts`, `src/server/salesLedger.ts`, `src/server/feeLedger.ts`, `src/server/adminAudit.ts`, `src/server/apiTraffic.ts`, `src/server/auditSink.ts`, `src/server/inbox.ts`, `src/server/internalAuth.ts`, `src/server/mailer.ts`, `src/server/ops.ts`, `src/server/safeOutbound.ts`, `src/server/telegram.ts`, `src/server/totp.ts`, `src/server/siteAnalytics.ts`, `src/server/expressShim.ts`, `src/server/env.ts`, `src/server/backup.ts` — supporting infrastructure (auth, ops, messaging, persistence, outbound controls).
- `src/server/payments/ledger.ts` — SQLite metered-payment ledger for `GET /api`.

### Worker, scripts, static assets

- `worker/index.ts` — Cloudflare Worker + `ApiCore` Durable Object: `/api` routing, machine/discovery docs, canonical redirects, `.html` aliases, markdown negotiation, SSR/head rewrite, 404 guard, status, cron, email.
- `scripts/prerender.tsx` — build-time prerender for landing/docs/new/guides/legal and `shell.html`.
- `public/robots.txt`, `public/favicon.ico`, `public/fonts/geist-latin.woff2`, `public/fonts/geist-mono-latin.woff2` — crawler policy, favicon, self-hosted fonts.
- `public/images/socialfarmer/*` — demo listing/logo SVGs (14 files).

### Tests covering this area

- `src/server/market-api.test.ts`, `market-commerce.test.ts`, `marketplace.test.ts`, `market-ssr.test.ts`, `route-guard.test.ts`, `head.test.ts`, `security-headers.test.ts`, `browseRank.test.ts`, `deliveryFiles.test.ts`, `shop-messages.test.ts`, `shop-reviews.test.ts`, `settlement.test.ts`, `x402.test.ts`, `orderWebhooks.test.ts`, `protocolExtensions.test.ts`, `rateLimits.test.ts`, `shop-fulfillment.test.ts`.
- `src/utils/route.test.ts` — route parser/hrefs.
- `scripts/indexnow.test.ts` — IndexNow helper.

---

## 21. Known discrepancies and residual risks (source-backed)

- **Seller message replies do not refresh the 72h clock**: docs/FAQ/README say handling messages counts, but seller message reply routes, MCP replies and order resend do not call `touchActivity`; console heartbeat may mask this while open.
- **Inactive/suspended copy conflation**: `GET /listing/:id` exposes `acceptsPayments = acceptingOrders`; the listing buy card and shop page can show payout-address copy when the real cause is 72h inactivity or suspension. Checkout still returns `shop_inactive` / `shop_suspended`.
- **Review credential in query**: order page builds `?token=` review links; `pageMeta.ts` noindexes `/order` and `/messages` but not `?token=` URLs on shop/listing pages. Sharing the review URL shares the full order token.
- **Service-order review gating**: service orders settle to `paid`; listing reviews require `delivered`, while shop reviews accept `paid` or `delivered`. Docs say both after paid and delivered.
- **Dead legal/FAQ modal**: `LegalPageModal` is mounted but unreachable; footer FAQ now links `/#faq`; `config.pages.faqContent` is unreachable from public UI.
- **Modal accessibility**: `ReportModal` and `CheckoutDialog` do not fully trap/restore focus; scroll-lock behavior differs (Checkout/MessageShopForm lock, Report does not).
- **Order polling stops at delivered**: hosted-file `downloadUrl` expires after 5 minutes and needs reload/poll to refresh; refund decisions after delivery are not picked up live unless a refund request is open.
- **Browser checkout has no EIP-3009 signing**: gasless path is API/wallet/agent-only; browser also does not generate `Idempotency-Key`.
- **Browse recent ordering**: `?view=recent` hint says newest first, but server sorts newest then interleaves shops; `/new` is strictly newest-first.
- **Search/filter state not in URL**: query/kind are component state; reload/back loses them; changing one non-empty query to another does not re-fetch because `needsAll` remains true.
- **`/new` cap**: fetches only 24 listings, no pagination; `New` chip is session-relative, not absolute.
- **Sitemap vs direct access**: sitemap excludes sold-out listings, `searchVisible:false` and inactive shops; direct URLs still resolve (or 404 when the listing is absent from the shop's public listings).
- **Hidden listing API vs route guard**: `GET /listing/:id` still returns hidden rows with `moderationStatus:'hidden'`; route guard 404s `/@handle/<hiddenId>` because hidden listings are absent from `getShop`.
- **Shop counts can differ**: landing hero count uses discoverable `/shops` (excludes inactive), while `/shops` count pill uses `/browse` active + inactive.
- **Docs/architecture drift**: README/ARCHITECTURE say 17 MCP tools while 20 are enabled (21 when fees on); ARCHITECTURE says listings default 6 while code default is 50; older docs describe custody/fees/8 guides/console-less layouts.
- **Open legal/owner decisions**: operator entity/address placeholders in policies; AML manual-screening claims; privacy policy coverage of buyer email/messages/reports/analytics; counsel review parked.
- **Rate limits in memory**: public limiters are per-instance; multi-instance global enforcement is not guaranteed (documented residual).
- **No `og:image`/`twitter:image`**: share image absent from static head.
- **FAQ copy ambiguity**: "no sign-up, no card and no email" while checkout collects optional email for receipts/seller contact.
- **Navbar Browse is a button** (desktop and mobile), unlike Guides/Docs anchors; works via `navigate('/shops')` but is a no-JS nuance.
- **Fees disabled**: `/api/v2/market/fees`, `/fees/pay`, MCP `my_fees` (hidden), fee panels and fee book are absent/hidden while `PLATFORM_FEES_ENABLED = false`.

---

## 22. Related skills and documents

- Buyer skill: [`../SKILL.md`](../SKILL.md)
- Seller studio: [`../../x402-seller-studio/SKILL.md`](../../x402-seller-studio/SKILL.md)
- Agent commerce: [`../../x402-agent-commerce/SKILL.md`](../../x402-agent-commerce/SKILL.md)
- Payments/fulfilment: [`../../x402-payments-fulfillment/SKILL.md`](../../x402-payments-fulfillment/SKILL.md)
- Platform ops: [`../../x402-platform-ops/SKILL.md`](../../x402-platform-ops/SKILL.md)
- File atlas: [`../../x402-file-atlas/SKILL.md`](../../x402-file-atlas/SKILL.md)
- Public docs: `https://x402.website/docs` · Discovery: `https://x402.website/llms.txt` · API contract: `https://x402.website/openapi.json`
