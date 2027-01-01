---
name: x402-buyer-marketplace
description: "x402.website is an HTTP 402 marketplace where people and AI agents buy digital products with USDC on Base. Use this skill to browse shops, inspect storefronts and listings, run keyless checkout (quote, pay, confirm), verify payment proof and countdown/expiry, retrieve order downloads and order access, post reviews, use buyer messaging and order chat, file reports, and apply the 72-hour inactive-shop, noindex/search-visibility and buyer error-recovery rules. Covers the public pages /, /shops, /new, /@handle, /@handle/:id, /docs, /guides, /legal plus buyer API endpoints at https://x402.website. Use for AI agent shopping, HTTP 402 marketplace checkout, USDC on Base payments, digital product downloads, reviews and buyer-side troubleshooting on x402.website."
---

# x402.website Buyer Marketplace & Checkout — Buy Digital Products with USDC on Base over HTTP 402 (https://x402.website)

Field manual for the public storefront and buyer side of **x402.website** (`https://x402.website`). It covers the public pages, discovery/browse, shop and listing pages, keyless checkout, payment confirmation (direct Base USDC and optional gasless EIP-3009), order access, downloads, reviews, buyer messaging, reports, visibility rules, themes/SEO basics, and error recovery.

Detailed feature tables, every public/buyer feature, exact URLs, and implementing files live in [`references/feature-breakdown.md`](references/feature-breakdown.md).

## When to use this skill

- You need to browse, search or evaluate shops and listings on x402.website.
- You are buying a listing as a human or agent without a buyer account or API key.
- You need to create a checkout quote, pay USDC on Base, confirm the payment, and open the order page.
- You need to explain or debug order states: awaiting payment, paid, delivered, cancelled, refunded, `not_final`, `settlement_pending`, expired quotes.
- You need hosted-file downloads, order link access, refund requests, reviews, order chat, shop messages or reports.
- You need to understand why a shop is inactive, why a listing is missing, why a page is `noindex`, or how ranking/Sponsored placements work.

## Quick facts

| Fact | Value |
| --- | --- |
| Origin | `https://x402.website` |
| Buyer account required | No. Public browse, checkout, orders, messaging and reviews use opaque tokens, not buyer accounts. |
| Settlement | Direct buyer → seller in USDC on Base (`eip155:8453`, chain 8453). The platform never holds the money. |
| Base USDC contract | `0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913` |
| Quote window | 30 minutes (`challengeExpiresAt`); seller can renew a quote at most 2 times. |
| Order statuses | `awaiting_payment`, `paid`, `delivered`, `cancelled`, `refunded` |
| Listing kinds | `service`, `product`, `api_key`, `api` |
| Delivery kinds | `text`, `file`, `service`, `api_key` |
| Platform fee on sales | None currently charged (`PLATFORM_FEES_ENABLED = false`). |
| Buyer credentials | `/order/<token>` and `/messages/<token>` — the token is the only credential. |
| Public API shape | JSON under `/api/v2/market/*`; envelope errors are `{ error, code }`. |
| Discovery docs | `https://x402.website/llms.txt`, `/openapi.json`, `/auth.md`, `/sitemap.xml`, `/feed.xml`, `/robots.txt`, `/.well-known/*`. |

## 1. Public routes and pages

Routing is shared by the browser and the Cloudflare Worker (`src/utils/paths.ts`, `src/utils/route.ts`). Trailing slashes are ignored; `%40handle` (Cloudflare's encoded `@`) is decoded so `/@handle` and `/%40handle` match.

| Route | Surface | Auth / indexing |
| --- | --- | --- |
| `/` | Signed out: landing page (hero, handle checker, example shop, live previews, how it works, FAQ). Signed in: browse directory, same as `/shops`. | Public; `index, follow`; prerendered with `FAQPage` JSON-LD. |
| `/shops` | Marketplace directory and browse rails. `?view=` opens one full-width section. | Public; `index, follow`; Worker SSR `CollectionPage` + `ItemList` + `BreadcrumbList`; canonical `/shops`. |
| `/shops?view=boosted\|recent\|vendors\|products\|services\|apis\|shops` | Deep-linked View all sections. | Public; `index, follow`. |
| `/new` | Live feed of the newest listings. Polls every 8 seconds while visible. | Public; `index, follow`; Worker SSR from catalog; static fallback `new.html`. |
| `/@<handle>` | One shop storefront: profile, presence, listings, pins, vendor reviews, message/report actions, owner-only inline controls. | Public; `index, follow`, but `noindex, nofollow` when `searchVisible === false`; 404 + noindex for unknown handle. |
| `/@<handle>/<listingId>` | Listing detail page with buy card and checkout dialog. | Public; `index, follow`, but `noindex` when shop or listing `searchVisible === false`; 404 when absent from that shop's public listings. |
| `/order/<token>` | Buyer order page: payment instructions, countdown, delivery, receipt, downloads, refund request, chat, review links. | Token only; `noindex, nofollow`; shell served, Worker checks token existence (fails open on API outage). |
| `/messages/<token>` | Buyer/shop conversation thread. | Token only; `noindex, nofollow`; shell served, Worker checks token existence (fails open). |
| `/docs` | Single-page reference with 12 anchored sections (`#what`, `#buyers`, `#gateways`, `#browse`, `#sellers`, `#private`, `#limits`, `#ledger`, `#api`, `#orders`, `#errors`, `#agents`). | Public; `index, follow`; prerendered `WebPage` + `BreadcrumbList`. |
| `/guides` and `/guides/<slug>` | Guides hub and 9 articles. Unknown slug is 404 + noindex. | Public; `index, follow`; prerendered `CollectionPage`/`Article` JSON-LD. |
| `/legal` and `/legal/<slug>` | Policies hub and 6 policy documents. Unknown slug is 404 + noindex. | Public; `index, follow`; prerendered `WebPage`/`CollectionPage` JSON-LD. |
| `/signup` (`?handle=`) and `/login` | Seller auth routes. Buyers never need them. `/signup` is indexable; `/login` is `noindex, nofollow`. | Public. |
| `/console` and `/console/<tab>` | Signed-in seller/owner console. Unknown tab is 404. | Signed in; `noindex, nofollow`. |
| Any unmatched path | Real Worker 404 + `noindex, nofollow`; client shows a 404 screen. | Public. |

Redirects and aliases: static build artifacts (`/index.html`, `/docs.html`, `/new.html`, `/guides.html`, `/legal.html`, guide/policy `.html`) 301 to clean routes; `/legal/custody` 301 → `/legal/payments`; mixed-case `/llms.txt`, `/sitemap.xml`, `/feed.xml`, `/robots.txt` 301 to lowercase; `/api/v1` 308 → `/api`. Unknown `/.well-known/*` paths return JSON 404, never the SPA shell.

## 2. Browse, search and discovery

`/shops` (and signed-in `/`) loads `GET /api/v2/market/browse` (shallow unless a query, kind filter or `?view=` is active, in which case `?all=1`). The landing page loads `GET /api/v2/market/shops` once for the shop count and live-shops rail.

### Browse layout

- **Hero**: eyebrow "Marketplace", H1 "Browse shops on x402.website", shop-count pill (active + inactive), primary CTA, links to `/docs#browse` for ranking rules.
- **Sidebar** (sticky left rail on desktop, horizontal scroller on mobile; `aria-pressed` active state):
  - **For sale**: All listings, Services, Products, APIs & keys (covers `api` and `api_key`).
  - **Discover**: Boosted, All shops.
  - Counts come from `/browse` totals.
- **Search** (`#shop-directory-search`): client-side over fetched browse data. `/` focuses it; Escape clears and blurs; clear-X button. Placeholder: "Search listings, shops, @handle or tag…". Listing haystack = title, summary, handle, display name, tags, kind label; shop haystack = handle, display name, bio, kinds, kind labels. Listing descriptions are not searched client-side. Search/kind state is component state, not in the URL.
- **Kind filter**: `all | service | product | api`; `api` matches both `api` and `api_key`.
- **View all (`?view=`)** sections with "Back to browse":

| `?view=` | Title | Hint / behavior |
| --- | --- | --- |
| `boosted` | Boosted shops | "Paid placements, marked Sponsored" |
| `recent` | All listings | "Every active listing, newest first" (server sorts newest then interleaves shops) |
| `vendors` | Top vendors | "Ranked by recency, ratings, sales and presence" |
| `products` | All products | Every active product listing |
| `services` | All services | Every active service listing |
| `apis` | All APIs & keys | Every active API usage listing and serial API key |
| `shops` | All shops | "Every public shop, active first; inactive shops are marked" |

- **Rails**: Boosted (paid placements, `Sponsored` pill, "· until <date>" when present), Top vendors (organic, boosted shops excluded), Products, Services, APIs & keys (hint: "API usage listings and serial API keys"), Recently posted, All shops.
- **Diversification**: shallow previews cap each listing rail at 8 rows with at most 2 per shop, round-robin interleaved; shop-style rails cap at 6 boosted / 6 top vendors (boosted ≤ 4 in boosted rail). With `?all=1` / View all, every item appears, still interleaved by shop without a cap.
- **Inactive shops block**: separate "Inactive shops · N" section below active cards: "Paused after 72h without seller activity; not accepting new orders". Cards show an `Inactive Nd` pill, last-active time, no preview prices and "Not accepting orders".
- **Shop card**: avatar/monogram, `@handle`, display name (when different), Online/Seen presence dot or inactivity pill, stars, bio (2 lines), Sponsored pill when boosted, kinds, up to 2 preview listings, listing count and `from $min` or "Not accepting orders".
- **Listing card**: 20:9 media frame (listing image or hatched kind fallback), Sponsored overlay, kind pill, title, summary or "No summary provided.", shop handle/avatar + presence, listing/shop stars, struck compare-at price + current price.
- **States**: loading skeletons; error "The marketplace is not reachable right now." + Retry; empty "No shops yet."; zero-match "No matches" / "Clear filters"; summary line ("N matches for “query”", "N listings available across M shops").
- **For sellers panel** at the bottom: primary CTA, report link, handle-claim curl sample pointing at `POST /api/v1/agent/market/handles`.

### Ranking and promotion (buyer-visible rules)

- **Boosted shops first**, ordered by longest remaining boost. Then organic shop score = `rating*20 + min(reviewCount,50)*2 + min(soldCount,100)*0.25 + (online?5:0) + freshness(max 15, 30-day linear decay) + deterministic daily jitter(handle+UTC date)`, tie-broken by handle. No `Math.random`.
- **Listing score** = `rating*20 + min(reviewCount,50)*2 + min(soldCount,100)*0.25 + freshness(max 10, 30-day decay) + daily jitter(listing id) + (boosted ? 1000 : 0)`. Because boosts are per shop, every active listing of a boosted shop carries `boosted: true` on browse payloads.
- **Boost tiers** (public `GET /api/v2/market/boosts`): 24h $1, 7d $4, 30d $12; prepaid credit packs exist for sellers. Buyer-visible effect is only the clearly marked `Sponsored` placement; boosts never change organic score.
- **Discovery gates**: only buyable, `searchVisible !== false`, discoverable shops (`listed !== false`, not suspended, payout configured, ≥1 buyable listing, active within 72h) enter ranked feeds and the sitemap. Sold-out listings, hidden listings and listings of inactive/private/search-hidden shops are excluded.

### `/new` live feed

- Header: "Live public feed / New listings"; status pill ("Connecting to the live feed…", "Live · updates every 8s", "Reconnecting…", "Feed unavailable"), "Last checked <time>".
- Polls `GET /api/v2/market/catalog?limit=24` every 8 seconds while visible; refreshes on visibility/focus; pauses when hidden. No pagination and no "load more".
- Cards link listing and shop, show a session-only `New` chip for ids not seen in the previous successful poll, kind, title, summary, up to 3 tags, rating, relative time, price.
- Honesty note: "We are not explicitly promoting any of these listings above — these are simply the newest submissions as they arrive."
- States: loading grid; error with "Try again"; "No new listings yet."; reconnect note showing the last check.

### Landing page (`/`, signed out)

Hero ("Sell your work to robots."), live handle checker, example shop (`@x402`, static illustration — not a live merchant), live new-listings preview (`catalog?limit=5`), "Shops open right now" rail (`/api/v2/market/shops`), example listings shelf, how-it-works + agent `curl` + free plan, 9-question FAQ (also drives `FAQPage` JSON-LD), guides teaser and closing handle checker. Headline facts include free-to-start (`1 handle, 10 listings`) and per-request USDC over x402. Full FAQ and copy details are in the reference file.

## 3. Shop and listing pages

### Shop storefront (`/@<handle>`)

- Loads `GET /api/v2/market/shop/:handle`: profile, active listings (pins first), reviews summary, `activity`, `acceptsPayments`, `searchVisible`.
- Header: breadcrumb "← All shops / @handle"; avatar (hosted `/api/v2/market/avatar/<handle>` or https URL) or monogram; Online chip when present; "Public shop" eyebrow; display name; bold mono `@handle`; copy-link; **Message shop**; bio; location and website/X/GitHub/Instagram links (`https`, open in new tab).
- Stats: listing count, sold total, shop rating (star + `x.x (N reviews)` when > 0); "Report this shop" link.
- **Notices**: if `acceptsPayments === false` and not inactive, the page says the shop has not set a USDC payout address and cannot accept payments. If `activity.status === 'inactive'`, a banner shows the inactivity duration and last-active time; listings stay readable and reopen when the seller returns.
- **Listings grid**: pinned section "Pinned (N)", then "All listings (N)". Each tile: optional image, `Pinned` pill, kind pill, `Sold out` pill when sold out, title, summary, price, stock line (`In stock`, `N left`, hidden when sold out), `N sold` if > 0, copy-link icon. Empty: "Nothing listed yet." + "Browse other shops".
- **Owner-only inline controls** (never visible to buyers): pin/unpin and reorder up to 6 pinned listings (`PATCH /api/v2/market/my-shop`); inline edit display name, bio (≤ 280), location (≤ 80), links (≤ 300). Owner detection uses `GET /api/v2/market/my-shop?handle=`.
- **Shop reviews** section: summary + review list + token-gated form when `?token=<order token>` is present.

### Listing detail (`/@<handle>/<listingId>`)

- Loads `GET /api/v2/market/listing/:id` (records a view) and `GET /api/v2/market/reviews/:listingId` in parallel. Listings not public/active return 404; hidden listings return a row with `moderationStatus: 'hidden'` and show an unavailable state.
- Header/breadcrumb back to shop with avatar, display name and Online chip; kind pill (`Service`, `Product`, `API key`, `API usage`); review summary line (`4.5 / 5 · N reviews` or "No reviews yet"); H1 title; summary.
- Commercial facts: `$x.xx USD`, struck `compareAtUsd` when present, stock pill (`In stock · N left`, `Sold out`, or unlimited `In stock`), `N sold`, tags.
- **Hidden listing banner**: "This listing is unavailable" — taken down by the marketplace operator; Buy label becomes "Unavailable"; checkout maps to 409 `listing_hidden`.
- **Buy card**: quantity stepper 1–10 clamped to finite stock; total = rounded `price * qty`; Buy button states `Buy`, `Sold out`, `Not accepting payments yet`, `Unavailable`; "Before you buy" notes: wallet with USDC on Base, deliverable summary, link to `/legal/refunds`. On mobile the buy card sits under the H1; desktop uses a sticky aside.
- **Delivery labels**: text → "Text delivered after payment"; hosted file → "Hosted download delivered after payment"; file without hosted file → "Download link delivered after payment"; service → "Fulfilled by hand after payment"; api_key → "Key delivered after payment". Also shows seller `deliveryNote` and kind-specific notes for API usage and per-unit serial keys.
- **Description**: markdown rendered in a paper card; fallback "The seller did not write a description for this listing." Optional image (max height 80).
- **Message shop card**: "Have a question about this listing? Message the shop before buying." Opens the message modal with the listing id attached.
- **"For agents" block**: copyable `curl` for `POST {origin}/api/v1/agent/market/purchase` with `x-agent-key`, `x402-payment` header and `{listingId, quantity, buyerInputs?}`; note that without payment the response is 402 with an accept challenge and an order token.
- **Reviews** section and **Report this listing** link.
- **`requestFields` intake**: up to 8 seller-defined fields (`text`, `textarea`, `email`, `url`, `select`) rendered inside checkout with required markers, help text and placeholders; values are frozen on the order as `buyerInputs`. Client and server validate: required, ≤ 2000 chars, email shape, `http(s)` URL ≤ 500, valid select option.

## 4. Keyless checkout: quote → pay → confirm

No buyer account or API key is required. The browser checkout creates a quote, displays payment instructions, and confirms after the buyer sends USDC on Base.

| Step | Action | Endpoint |
| --- | --- | --- |
| 1 | Create quote (frozen price, 30-min expiry, stock reserved while live) | `POST /api/v2/market/checkout` |
| 2 | Send USDC on Base to `payAddress` (or sign EIP-3009 with an external wallet/agent when `accepts` advertises `eip3009`) | Base transaction / wallet |
| 3 | Submit proof: `{txRef}` or `PAYMENT-SIGNATURE` / `X-PAYMENT` | `POST /api/v2/market/order/<token>/confirm` |
| 4 | Read order state, deliverable, file link, thread digest | `GET /api/v2/market/order/<token>` |
| 5 | Re-check payment if `not_final` (same tx) or `settlement_pending`; otherwise retry after fixing the cause | `POST /api/v2/market/order/<token>/confirm` |

### Checkout request

`POST /api/v2/market/checkout` (20/min/IP)

```json
{
  "listingId": "lst_...",
  "quantity": 1,
  "email": "<optional buyer email>",
  "buyerKind": "human",
  "buyerInputs": { "field_key": "value" },
  "webhookUrl": "https://merchant.example/hook",
  "webhookSecret": "at-least-16-characters"
}
```

- `quantity` integer 1–10, default 1. `buyerKind` is `human` (default) or `agent`; agent checkouts store no email.
- Optional `Idempotency-Key` header (16–128 printable ASCII). Same scope + key + terms replays the existing order; different terms → 409 `idempotency_conflict`; malformed key → 400.
- `webhookUrl` + `webhookSecret` must be supplied together; `https` public host only; events are `order.paid`, `order.delivered`, `order.refunded`, `order.refund_requested`.
- `buyerInputs` are validated against the listing's frozen `requestFields`; invalid → 400.

Success `201` returns `{ status: 'success', order }` with `id`, `token`, `buyerKind`, `amountUsd`, `currency: 'USDC'`, `network: 'base'`, `payAddress`, `status`, `challengeNonce`, `challengeExpiresAt`, `item`, and frozen `requestFields`/`buyerInputs` when present. When a facilitator is configured, the response also includes `x402Version`, `resource` (the order's confirm URL) and `accepts` (see gasless below).

Checkout errors: 404 listing not found/inactive; 409 `listing_hidden`, `sold_out`, `file_required`, `no_payout_address`, `shop_inactive`, `shop_suspended`, `idempotency_conflict`; 400 invalid/email/quantity/buyerInputs; 503 `capacity`.

### Payment instructions (browser UI)

- Amount with copy button, `Network: Base · chain 8453 · USDC`, 30-minute countdown, QR code.
- QR payload is EIP-681 when network is Base and currency USDC: `ethereum:0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913@8453/transfer?address=<payAddress>&uint256=<microAmount>`. Otherwise the QR encodes the address only. Wallet QR support varies; manual address + copy is always shown.
- Order link + copy + warning: save the order link (`/order/<token>`) — it is the only way back into the order.
- Optional email is used only as the order record for receipts/seller contact; the buyer still needs the order link.

### Direct Base USDC transfer

- Buyer sends USDC on Base to the quote's `payAddress` (the seller's payout address, frozen at quote time) and pastes the Base transaction hash.
- Server verifies against Base RPC (`BASE_RPC_URL`, default `https://mainnet.base.org`): receipt status success, a Base USDC `Transfer` log to `payAddress` for at least the quoted amount, and confirmations (`SETTLEMENT_CONFIRMATIONS`, default 3). Buyer pays Base gas.
- One transaction can pay one order; replaying the same tx on the same paid order is idempotent (200); a different tx on a paid order is 409 `conflict`; a tx that paid another order is rejected.
- Confirm responses: `200` released/replayed order; `202` `not_final` (short confirmations, `Retry-After: 5`, transaction is not consumed so retry remains valid); `402 payment_required` (underpaid, missing/wrong transfer, failed on-chain, or empty confirm on an awaiting order — the last returns a fresh `PAYMENT-REQUIRED` challenge); `409` expired challenge or conflicting tx; `503 payment_unverifiable`; `404` unknown token.

### Gasless EIP-3009 (API/wallet/agent path)

- When `X402_FACILITATOR_URL` is configured, checkout's `201` response advertises `accepts`: `eip3009` first, then `onchain-transfer` (both `scheme: "exact"`, `network: "eip155:8453"`, Base USDC, micro-USDC `amount`, `payTo`). Without a facilitator only `onchain-transfer` is listed.
- Confirm accepts a base64 x402 v2 payment payload in `PAYMENT-SIGNATURE` (legacy `X-PAYMENT` accepted). The server checks quote matching (scheme/network/asset/amount/payTo, resource URL, authorization `to`/`value`), then calls the facilitator `/verify` and `/settle`, and still verifies the resulting Base receipt before releasing goods.
- `settlement_pending` → `202` with `{ status: 'pending', code: 'settlement_pending', retryAfterSec: 5, txHash, order }`; the tx hash is recorded and a later confirm retries by that hash without asking for a second signature/charge.
- The browser `CheckoutDialog` does not sign EIP-3009; it only supports manual transfer + tx hash. Wallets/agents use the API directly.
- `/api` (metered platform index, $0.02) is separate: it uses `PAYMENT-REQUIRED` / `PAYMENT-SIGNATURE` / `PAYMENT-RESPONSE` directly and is not needed to buy from a shop.

### Countdown and expiry

- `challengeExpiresAt` is 30 minutes from quote creation. The UI ticks `MM:SS` via `useCountdown`; malformed dates render `—`.
- Live unpaid quotes reserve stock/quantity; expired quotes do not.
- At expiry the checkout dialog shows an expired notice with "Open order page" / "Start over"; the order page offers "Buy again for a fresh quote", which creates a new order and token. The old order link and its chat remain readable.
- A seller may renew a quote at most twice (`quoteRenewals` ≤ 2, fresh 30-minute window); sold-out stock refuses renewal. When a quote is renewed, the order page shows a quote-renewal notice.

### Payment proof field

- Label "Transaction hash", placeholder `0x…`; helper: the hash of the USDC transfer on Base that paid this order; nothing is released until the server finds it on chain.
- Browser validation requires a non-empty hash of at least 16 characters; a real Base transaction hash is `0x` + 64 hex characters. The server verifies the actual transfer.

### Minimal keyless curl flow

```bash
# 1. Create quote
curl -sS -X POST https://x402.website/api/v2/market/checkout \
  -H 'content-type: application/json' \
  -d '{"listingId":"lst_replace_me","quantity":1}'

# 2. Buyer sends USDC on Base to order.payAddress, then confirm with the tx hash
curl -sS -X POST https://x402.website/api/v2/market/order/<orderToken>/confirm \
  -H 'content-type: application/json' \
  -d '{"txRef":"0x<64-hex-base-tx-hash>"}'

# 3. Poll order state (deliverable and hosted-file link appear when released)
curl -sS https://x402.website/api/v2/market/order/<orderToken>
```

Keyed agents may instead use `POST /api/v1/agent/market/purchase` (402 challenge → payment header → 201 with `PAYMENT-RESPONSE`) or MCP `checkout`/`confirm_order`. See the agent skill for that surface.

## 5. Order page, downloads and access

`/order/<token>` is the buyer's home for one order. It loads `GET /api/v2/market/order/:token` and is protected only by the token.

- **Header/timeline**: back link to shop, breadcrumb prefix of the token, `quantity × unitPrice · total currency on network`, status pill (`Awaiting payment`, `Paid`, `Delivered`, `Cancelled`, `Refunded`), and 3-step timeline. A paid service order says "Payment received — waiting for the seller to hand this over". Polling note: updates every 12 seconds while awaiting/paid.
- **Polling**: every 12 seconds while `awaiting_payment`, `paid`, or a refund request is `requested`; pauses when hidden and refreshes on becoming visible; stops at `delivered` unless a refund request is open. `mergeOrder` prevents a slow poll from rolling status backwards or losing tx/settlement/deliverable/file/refund fields.
- **Keep-this-link** warning: `/order/<token>` is the only way back into the order; there are no buyer accounts. Copy-link and copy-token controls.
- **Awaiting-payment section**: amount, expiry countdown, quote-renewal notice, QR, pay-to address, instructions, tx-hash field, "Confirm payment", "Re-check payment" for `not_final`, expired notice with "Buy again for a fresh quote".
- **Deliverables**:
  - `text` / `api_key`: copy button + preformatted content.
  - Legacy `file`: first URL in content/note as "Open download", or "The seller did not attach a link."
  - `service` while paid: "Pending hand-off" chip + payment-received note + delivery note; after fulfilment the content/note is shown.
  - Hosted `fileDelivery`: filename, size, access expiry, downloads remaining, "Download file" button, or explicit revoked/expired/exhausted/not-ready messages.
- **Receipt**: copyable receipt with order id, shop `@handle`, item × quantity, gross, network, tx hash linked to `https://basescan.org/tx/<hash>` when valid, paid time; fee/net fields only when fees enabled. Settlement line shows `verified` or `unverified (dev)` with confirmations/network.
- **Buyer-provided information**: label/value pairs from frozen `requestFields`/`buyerInputs`.
- **Refund request**: on paid/delivered orders without an existing open/approved request or refund; reason 5–500 characters; `POST /api/v2/market/order/:token/refund-request`. Request chip shows Requested/Declined/Approved with reason, seller note, dates. Refund display distinguishes "Refund verified on-chain" from "Refund reported by seller" (unverified) and links the BaseScan tx. Refund requests are full-order only; seller decides; no partial refunds or platform mediation.
- **Order chat** and (after delivery/paid per gating) review links.
- **Not found**: "No order with that link" StateCard + back to marketplace. Missing token gets a Worker 404.

### Hosted file downloads

| Rule | Value |
| --- | --- |
| Max hosted file size | 5 MB (`MAX_DELIVERY_FILE_BYTES`) |
| Signed download URL lifetime | 5 minutes (`DOWNLOAD_URL_TTL_SECONDS`) |
| Access window after settlement | 30 days (`FILE_ACCESS_TTL_MS`) |
| Max downloads | 10 (`MAX_FILE_DOWNLOADS`) |
| Download URL | `GET /api/v2/market/download/:orderId?exp=<unix>&sig=<hmac>` |
| Order redirect | `GET /api/v2/market/order/:token/file` → 302 to signed URL |
| Revocation | Refund revokes entitlement (`accessGranted: false`, `revokedAt`) |
| Response | `Content-Disposition: attachment`, `Cache-Control: no-store`, `nosniff`, sandbox CSP; R2 key never exposed |

Download errors: 403 invalid/expired signature; 404 no order/file or not yet released; 410 revoked, access window expired, or download limit reached. `fileDelivery.downloadUrl` is minted fresh on each `GET /order/:token`; because polling stops at `delivered`, an expired 5-minute link may need a page reload to refresh.

## 6. Messaging and order chat

There is no support-desk/ticket system; messages go to the shop.

- **Start a shop message** (shop or listing page, "Message shop"): modal posts `POST /api/v2/market/shop/:handle/messages` with `{ body (1–2000), name? (≤ 80), email? (≤ 200), listingId? }`. Success returns a thread token and "Open conversation" navigates to `/messages/<token>`. Email is optional and only needed for an email reply.
- **`/messages/<token>`**: reads `GET /api/v2/market/messages/:token`; polls every 8 seconds; reply via `POST /api/v2/market/messages/:token` (body 1–2000); block/unblock via `POST /api/v2/market/messages/:token/block` (`{ blocked }`, default true). Header shows "Conversation / Message @handle", starter name (with "(agent)" for agent senders), linked listing, and the warning that the link is the only way back. Sender bubbles are right/accent; seller left. Blocked states distinguish seller vs sender. Public thread projections omit email and agent key ids.
- **Order chat**: section "Messages with @handle" on `/order/<token>` (or "the seller"). `GET`/`POST /api/v2/market/order/:token/messages`; polls every 9 seconds; "View listing" link; Block/Report actions; 2000-character limit. Thread is created on first buyer or seller write and attached to the order id. `GET /order/:token` also returns a compact thread digest (`lastMessageFrom`, `lastMessageAt`, `messageCount`, `unread`; `?since=` adds up to 100 newer messages and `hasMore`).
- **Idempotency**: message writes accept `Idempotency-Key` or body `clientMessageId` (16–128 printable ASCII); replays return the existing message/thread without duplicate notification.
- **Limits**: 10/min/IP for shop-message start + 30/min/shop; 10/min/IP + 10/min/thread for replies/block; 10/min/IP + 10/min/order token for order messages. Store bounds: 1000 threads, 100 messages/thread, max body 2000.
- Notifications are best-effort email: new buyer message emails the shop; seller reply emails the visitor if an email was provided; seller order-chat reply emails the order's optional buyer email.

## 7. Reviews

Two separate review systems, both gated by an order token that proves purchase.

| Review type | Read | Post | Gate |
| --- | --- | --- | --- |
| Listing review | `GET /api/v2/market/reviews/:listingId` | `POST /api/v2/market/reviews` `{ listingId, rating, body?, author?, orderToken }` | Order must match the listing and be `delivered`; one review per order token. |
| Shop review | `GET /api/v2/market/shop/:handle/reviews` | `POST /api/v2/market/shop/:handle/reviews` `{ rating, orderToken, body?, author? }` | Order must belong to that shop and be `paid` or `delivered`; one shop review per order token. |

- `rating` is an integer 1–5; `body` trimmed ≤ 1000; `author` ≤ 60, default "Anonymous". Response review objects never include the order token. Reuse → 409 `conflict`; someone else's/unpaid token → 403 `unpaid`; rate limits 10/min/IP and 3/min/order token.
- How buyers reach the forms: the order page builds review links with `?token=<order token>`; `/@handle?token=...` unlocks the shop review form and `/@handle/:id?token=...` unlocks the listing review form. Without a token the pages show an informational note ("Buy it to review it..." / "Bought from this shop? Rate it from your order page...").
- **Caveat**: `?token=` is the full order credential (read order, chat, refund request), and `pageMeta.ts` noindexes `/order` and `/messages` but not `?token=` query URLs. Sharing a review URL shares the order credential — documented open decision, do not post review links publicly.
- **Caveat**: `/docs` says a paid and delivered order can review both; code accepts shop reviews at `paid` OR `delivered`, while listing reviews require `delivered`. A paid service order cannot post a listing review until the seller marks it delivered.

## 8. Reports

One-way reports go to the platform operator, not to the shop. They are not support tickets.

- Entry points: footer "Report a shop", shop page "Report this shop", listing page "Report this listing", message/order pages, docs CTA. One global modal is driven by a custom event.
- `POST /api/v2/market/reports` body: `{ target: 'vendor' | 'product', reason, details, handle?, listingId?, url?, reporterEmail? }`.
- Reasons: `not_as_described`, `no_delivery`, `scam_or_fraud`, `prohibited`, `other`. `details` 20–2000 characters. At least one of `handle`, `listingId`, `url` is required; `url` must be `http(s)` or a same-site path starting with `/`. Optional reporter email is "Only so the operator can reply. Never shown to the shop."
- Response `201` `{ status: 'success', report: { id, target, handle, createdAt }, notified }`; operator email is best-effort and `notified` reports honestly whether it went out. Rate limit 5/min/IP. 400 validation, 429 rate-limited.
- Operator consequences visible to buyers: a hidden listing disappears from shop listings/browse/catalog and its public route 404s (direct `GET /api/v2/market/listing/:id` may still return the hidden row so the UI can show "unavailable"; checkout returns 409 `listing_hidden`). A suspended shop leaves discovery/directory, direct shop links still resolve, and checkout returns 409 `shop_suspended`. Reports have no seller-visible reply thread.

## 9. 72-hour inactive shops, search visibility and noindex

### 72-hour activity rule

- `INACTIVITY_WINDOW_MS = 72 hours`. A shop is `active` when its last seller activity is ≤ 72h old, otherwise `inactive`.
- `acceptingOrders = active && !suspended && payoutAddress set`.
- Inactive semantics: shop leaves ranked directory/feeds/catalog/sitemap; it still appears in `/browse.inactiveShops` and the All shops inactive block; direct `/@handle` and `/@handle/:id` URLs still resolve; listings stay readable; checkout refuses with 409 `shop_inactive` ("This shop is not accepting orders right now.").
- Seller activity only: touching happens on claim, profile/avatar/payout/listed/searchVisible/pins writes, listing create/update/delete, delivery-file attach/detach, seller heartbeats (`POST /api/v1/agent/market/heartbeat`, `POST /api/v2/market/my-shop/heartbeat`), seller order actions (fulfil, refund, decline refund request, requote, clear unpaid quote), and the hourly heartbeat for an integrated shop. Buyer views, checkouts, payments, reviews, reports and chat never count.
- Operational caveat: seller message replies and order resend do not call `touchActivity` in source, despite docs/FAQ saying handling messages counts; console heartbeat may mask this while the console is open.

### Search visibility (`searchVisible`) vs unlisted (`listed`)

- `searchVisible: false` (seller opt-out): excludes the shop/listings from `/shops`, `/browse`, `/listings`, `/catalog`, `/llms.txt` and `sitemap.xml`; the Worker sets `x-robots-tag: noindex, nofollow` and a robots meta on the shop/listing pages. Direct `/@handle` and `/@handle/:id` links still work and sell.
- `listed: false` (private/unlisted): keeps the shop out of the directory and sitemap but still reachable and buyable by direct link. Docs: "Private means unlisted, not access controlled."
- Meta indexability: shop indexable only when `shop.searchVisible`; listing indexable only when `shop.searchVisible && listing.searchVisible`.
- Always-noindex routes: `/order/*`, `/messages/*`, `/login`, `/console*`, 404 pages, hidden/unknown listings.
- Presence: "Online" is derived from owner API key usage within a 15-minute window, not a seller-authored flag; cards show "Seen <relative>" otherwise, and no presence when no key usage exists.

## 10. Themes, design and SEO basics

### Themes and design system

- **Two themes**: dark default and light "Paper" (`html[data-theme='light']`), toggled from the footer switch. Persistent `localStorage` key: `x402.theme`; a pre-paint inline script in `index.html` prevents flash. No `dark:` utilities; semantic tokens swap under one palette (`paper*`, `ink*`, `line*`, `accent*`, `signal`, `warn`, `danger`, `shadow-lift`).
- **Typography**: self-hosted Geist (UI/display) and Geist Mono (labels/code) from `public/fonts`, preloaded; no external font/icon CDN.
- **Primitives/classes**: `.card`, `.card-flat`, `.panel`, `.panel-sunk`, `.btn` variants, `.field`, `.chip`, `.pill`, `.micro`, `.eyebrow`, `.rule`, `.hatch`, `.qr-frame`; hairline borders, one accent (violet), status colors reserved for meaning.
- **Layout**: public pages use `max-w-6xl` (browse uses `max-w-[1500px]`), console `max-w-7xl`; browse sidebar collapses to a horizontal scroller; sticky sidebars `lg:top-24`; mobile buy card reorders under the H1.
- **Motion/accessibility**: pulse skeletons with `motion-reduce` overrides, visible focus rings, skip link to `#main`, aria labels on dialogs/stars/live status, `aria-busy` loaders, `aria-live` summaries/copy feedback.
- **Icons/images**: inline Lucide React icons; avatars accept `https` or hosted `/api/v2/market/avatar/<handle>?v=...`; listing cards use 20:9 media frames with hatched fallback; favicon `/favicon.ico`.

### SEO and crawler surfaces

- One metadata builder (`pageMetaFor` + `shopPageMeta`/`listingPageMeta`/`notFoundMeta`) drives Worker and browser: title, description, canonical (`https://x402.website/...`), robots, OG/Twitter tags. Shop titles fit 65 chars (`displayName · @handle · x402.website`); listing titles fit 65 (`title · $price · @handle`); descriptions fit 155.
- Worker rewrites the document head for every route even without JS; `rewriteDocument` sets `x-robots-tag: noindex, nofollow` when noindex, removes canonical/og:url on 404, injects JSON-LD and prerendered body, adds `Vary: Accept` and a `Link: </.well-known/api-catalog>; rel="api-catalog"` header.
- Build-time prerender (`scripts/prerender.tsx`): `/` (landing + `FAQPage`), `/docs` (`WebPage` + breadcrumb), `/new` fallback, `/guides` + 9 guides, `/legal` + 6 policies, plus `shell.html`.
- Worker SSR: `/shops`, `/@handle`, `/@handle/:id`, and `/new` get store-driven HTML with JSON-LD (`CollectionPage` + `ItemList` + `BreadcrumbList`; listing adds `Product` + `Offer`; home adds `Organization`/`Website` + `FAQPage`).
- Real 404 guard before serving the shell: unknown handle, listing absent from shop's public listings, unknown order/message token, unknown guide/policy slug and unknown console tab are 404 + noindex; API failures fail open so pages are not deindexed.
- Dynamic discovery: `/sitemap.xml` (static pages, guides, legal, discoverable shops and non-sold-out search-visible listings; excludes `/login`, `/order`, `/messages`, `/console`, inactive/private/search-hidden shops and hidden/sold-out listings); `/feed.xml` (9 guides RSS 2.0); `/llms.txt` (prose discovery, buyer steps, endpoints); `/robots.txt` (allows all, lists AI crawlers, `Content-Signal: ai-train=no, search=yes, ai-input=yes`, sitemap); IndexNow key file; unknown `/.well-known/*` JSON 404.
- Document responses honor `Accept: text/markdown` (converted markdown, `Vary: Accept`, token estimate header).
- Security headers on every response: `nosniff`, `referrer-policy: strict-origin-when-cross-origin`, restrictive permissions policy, `x-frame-options: DENY`, HSTS; strict CSP on HTML; API default `cache-control: no-store` except explicit public discovery caches (catalog 60s, `llms.txt`/sitemap/feed 5min, avatars 24h, well-known 1h). Every response carries `x-request-id`.

## 11. Buyer error recovery

The browser maps server codes via `buyerErrorCopy` (`src/utils/marketApi.ts`).

| Code / state | What it means | Buyer action |
| --- | --- | --- |
| `not_final` (202) | USDC transfer seen but short of Base confirmations; tx not consumed. | Wait; "Re-check payment" with the same tx. |
| `settlement_pending` (202) | Facilitator settled but Base confirmation pending; tx hash recorded. | Retry confirm later; no second signature/charge. |
| Expired quote (409 with fresh `PAYMENT-REQUIRED`) | The 30-minute quote window closed. | "Buy again for a fresh quote" (new order/token); old order link/chat stay readable. |
| `payment_required` (402) | Missing/underpaid USD, wrong recipient/asset, no USDC transfer, failed on-chain, or empty confirm. | Verify exact amount, Base network and pay address from the quote, then submit the correct tx hash or payment header. |
| Expired/unknown tx (`409 conflict` / 402) | Tx already used on another order or order already paid with a different tx. | Use a fresh quote; do not reuse one tx across orders. |
| `sold_out` (409) | Stock or serial units exhausted/reserved by live quotes. | Choose another listing or retry after quote expiry. |
| `listing_hidden` (409) | Listing taken down by the operator. | Cannot buy; pick another listing; report details if relevant. |
| `shop_inactive` (409) | Shop exceeded 72h without seller activity. | Not accepting orders; listings remain readable; contact seller or choose another shop. |
| `shop_suspended` (409) | Shop suspended by operator. | Not buyable. |
| `no_payout_address` (409) | Shop has no USDC payout configured yet. | Cannot buy; message the shop. |
| `file_required` (409) | File listing lacks its hosted file. | Cannot buy until seller attaches it. |
| `idempotency_conflict` (409) | Same `Idempotency-Key` reused with different terms. | Generate a new key for the new order terms. |
| `conflict` on confirm | Different tx presented for an already-paid order, or challenge expired. | Reuse the original tx hash or start a fresh quote. |
| `rate_limited` (429) | Too many requests in a 60-second window. | Respect `Retry-After` and back off. |
| `capacity` (503) | Order/shop storage cap reached. | Retry later. |
| `payment_unverifiable` (503) | Facilitator/RPC unreachable or misconfigured. | Retry later; if paid, keep the tx hash. |
| `not_found` (404) | Unknown order/token/listing. | Check the link; order links cannot be guessed or recovered if lost. |
| Network failure | Fetch failed. | Retry; order polling keeps the last good state. |

Other recovery realities: there are no buyer accounts, so a lost `/order/<token>` link is not recoverable; the order page, emails and checkout warning all say to save it. Disputes are seller-first (order chat / message shop) with operator reports for takedown/suspension; the platform never reverses a USDC transfer.

## 12. Key public URLs and API endpoints

### Pages

- `https://x402.website/`
- `https://x402.website/shops`
- `https://x402.website/shops?view=boosted` (also `recent`, `vendors`, `products`, `services`, `apis`, `shops`)
- `https://x402.website/new`
- `https://x402.website/@<handle>`
- `https://x402.website/@<handle>/<listingId>`
- `https://x402.website/order/<orderToken>`
- `https://x402.website/messages/<threadToken>`
- `https://x402.website/docs` (anchors `#what`, `#buyers`, `#gateways`, `#browse`, `#sellers`, `#private`, `#limits`, `#ledger`, `#api`, `#orders`, `#errors`, `#agents`)
- `https://x402.website/guides` and `/guides/<slug>` (`x402-explained`, `sell-an-api-for-usdc`, `x402-facilitators`, `x402-vs-stripe-mpp`, `sell-to-ai-agents-marketplaces`, `cost-of-a-two-cent-call`, `accept-usdc-for-an-api`, `x402-refunds`, `promote-your-shop`)
- `https://x402.website/legal` and `/legal/<slug>` (`payments`, `aml`, `terms`, `privacy`, `refunds`, `fees`)
- `https://x402.website/#how`, `/legal`, `/signup`, `/login`, `/console`

### Machine and discovery documents

- `https://x402.website/llms.txt`
- `https://x402.website/openapi.json`
- `https://x402.website/auth.md`
- `https://x402.website/sitemap.xml`
- `https://x402.website/feed.xml`
- `https://x402.website/robots.txt`
- `https://x402.website/api/health`
- `https://x402.website/api/status` and `https://x402.website/status`
- `https://x402.website/.well-known/x402.json`
- `https://x402.website/.well-known/acp.json`
- `https://x402.website/.well-known/api-catalog`
- `https://x402.website/.well-known/did.json`
- `https://x402.website/.well-known/oauth-protected-resource` (and `/api` suffix)
- `https://x402.website/.well-known/oauth-authorization-server`
- `https://x402.website/api` (metered market index, $0.02) and `https://x402.website/api/v1` (308 → `/api`)
- `https://x402.website/api/mcp` (JSON-RPC MCP)

### Public buyer API (`https://x402.website`)

| Method | Path | Purpose |
| --- | --- | --- |
| GET | `/api/v2/market/shops` | Ranked discoverable directory (no inactive shops). |
| GET | `/api/v2/market/browse[?all=1]` | Browse rails, totals, boosted, top vendors, inactive shops. |
| GET | `/api/v2/market/shop/:handle` | Shop profile, pins, active listings, activity, payout/presence flags. |
| GET | `/api/v2/market/shop/:handle/reviews` | Shop review summary + list. |
| POST | `/api/v2/market/shop/:handle/reviews` | Post shop review with paid/delivered order token. |
| GET | `/api/v2/market/listing/:id` | Listing detail, reviews summary, shop identity; counts a view. |
| GET | `/api/v2/market/listings` | Flat feed (`limit` 1–50 default 50, `handle`, `kind`, `q`). |
| GET | `/api/v2/market/catalog` | Cursor catalog (`limit` 1–50 default 20, `cursor`, `handle`, `kind`, `q`; ETag/304). |
| GET | `/api/v2/market/handles/check?handle=` | Handle availability, always 200 `{ handle, available, reason? }`. |
| GET | `/api/v2/market/avatar/:handle` | Hosted avatar bytes (404 if none; ETag/304). |
| GET | `/api/v2/market/reviews/:listingId` | Listing reviews + summary. |
| POST | `/api/v2/market/reviews` | Post listing review with delivered order token. |
| POST | `/api/v2/market/checkout` | Create unpaid order quote (201; optional x402 `accepts`). |
| GET | `/api/v2/market/order/:token` | Order state, deliverable, `fileDelivery`, refund/refundRequest, settlement, thread digest; `?since=`. |
| POST | `/api/v2/market/order/:token/confirm` | Verify Base transfer or x402 signed payment; release goods. |
| POST | `/api/v2/market/order/:token/refund-request` | Request full refund (`{ reason }` 5–500). |
| GET/POST | `/api/v2/market/order/:token/messages` | Order chat read/send. |
| GET | `/api/v2/market/order/:token/file` | 302 redirect to signed hosted-file download. |
| GET | `/api/v2/market/download/:orderId?exp=&sig=` | Signed download, claims one download, returns attachment bytes. |
| POST | `/api/v2/market/shop/:handle/messages` | Start public message thread. |
| GET/POST | `/api/v2/market/messages/:token` | Read/reply to a public thread. |
| POST | `/api/v2/market/messages/:token/block` | Block/unblock thread. |
| POST | `/api/v2/market/reports` | File report (201 with report id + `notified`). |
| GET | `/api/v2/market/boosts` | Public boost tiers and credit packs. |
| GET | `/api/v2/market/sitemap.xml`, `/feed.xml`, `/llms.txt`, `/indexnow.txt` | Discovery documents generated by the router. |
| GET/PATCH | `/api/v2/market/my-shop` | Signed-in seller own-shop view/patch (powers owner inline controls on `/@handle`). |
| POST | `/api/v2/market/my-shop/heartbeat` | Signed-in seller activity heartbeat. |

Seller/auth/owner routes (`/api/v1/agent/*`, `/api/agent-keys`, `/api/v2/admin/*`, `/api/auth/*`) exist but are outside the buyer flow; see the related skills below.

## 13. References and related skills

- Detailed feature inventory, routes, endpoints, URLs and implementing files: [`references/feature-breakdown.md`](references/feature-breakdown.md)
- Public docs: `https://x402.website/docs`, `https://x402.website/llms.txt`, `https://x402.website/openapi.json`
- Seller side (open a shop, listings, payout, orders, boosts): [`../x402-seller-studio/SKILL.md`](../x402-seller-studio/SKILL.md)
- Agent/machine protocol (x402 wire format, REST agent API, MCP, OAuth, discovery): [`../x402-agent-commerce/SKILL.md`](../x402-agent-commerce/SKILL.md)
- Payments and fulfilment (direct USDC, EIP-3009, ledgers, R2 delivery, auto-fulfilment): [`../x402-payments-fulfillment/SKILL.md`](../x402-payments-fulfillment/SKILL.md)
- Platform operations (Worker, Durable Object, console/admin, analytics, SEO/SSR, deploy): [`../x402-platform-ops/SKILL.md`](../x402-platform-ops/SKILL.md)
- Complete file-by-file atlas: [`../x402-file-atlas/SKILL.md`](../x402-file-atlas/SKILL.md)

## Buyer caveats (current source)

- Browser checkout supports manual Base USDC transfer + tx hash only; gasless EIP-3009 is API/wallet/agent-facing.
- Review links put the full order token in the query string; treat them as secrets.
- Service orders settle to `paid`; a listing review requires `delivered`, so the seller must fulfil before the buyer can review the listing (shop reviews accept `paid`).
- Seller message replies do not refresh the 72-hour activity clock in source, while profile/listing/order writes and heartbeats do.
- On an inactive/suspended shop, the listing buy card may show payout-address copy rather than a suspension-specific message; the underlying checkout still refuses with `shop_inactive` / `shop_suspended`.
- `?view=recent` says "newest first"; the server sorts newest then interleaves shops. `/new` (catalog) is strictly newest-first.
- Browser search and kind filter are component state (not URL), and listing descriptions are not searched client-side.
- Sample examples, docs, or config in this repository may mention seller/owner addresses or test data; never copy secrets or personal data into buyer docs.
