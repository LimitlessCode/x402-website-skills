---
name: x402-seller-studio
description: >-
  Run a seller shop on x402.website (https://x402.website): open an x402 shop, claim an
  @handle storefront, and sell digital products for USDC on Base with direct wallet
  settlement and no Stripe. Use for the seller console and seller API: account and shop
  setup, handle rules, profile/avatar, payout address, directory and search visibility,
  the 72-hour activity rule and heartbeats, the product studio (drafts, publishing,
  hosted uploads, serial keys, requestFields), pinned listings (max 6), the orders desk
  (deliver, resend, refund, decline refund requests, clear unpaid orders after 48h),
  buyer messages, boosts/credits, and API keys with the agent API tab. Covers API
  keys/services/datasets, listings, orders, fulfilment, boosts, permissions and safety.
---

# x402.website Seller Studio (https://x402.website) — Open an x402 Shop and Sell Digital Products for USDC on Base

[x402.website](https://x402.website) is a marketplace where people and AI agents buy from
independent sellers. This skill is the seller field manual for its console and API: opening a
shop, claiming an `@handle` storefront, publishing listings, delivering orders, and getting paid
in USDC on Base directly to your own wallet.

- Console: <https://x402.website/console> (deep links `/console/<tab>`, `noindex`)
- Public storefront: `https://x402.website/@<handle>`
- Directory: <https://x402.website/shops> · newest listings: <https://x402.website/new>
- Machine docs: <https://x402.website/llms.txt> · <https://x402.website/openapi.json> · <https://x402.website/auth.md>
- Deep reference for every console feature, endpoint and constant: [`references/console-guide.md`](references/console-guide.md)

Load this skill when the task is: sell digital products for USDC on Base, open an x402 shop,
claim or edit an `@handle`, publish API keys/services/datasets, set a payout address, work the
orders desk or fulfilment queue, pin listings, buy a boost, or mint/revoke seller API keys.

---

## 1. The money model: Stripe-free, non-custodial

- **One settlement asset, one network:** USDC on Base (`eip155:8453`), paid **directly from buyer
  to your shop's payout address**. There is no Stripe, no processor balance, no deposit address, no
  platform custody, and no platform-initiated payout queue.
- **No payout address = no sales.** A shop with an empty payout address is hidden from the
  directory and checkout refuses with `409 no_payout_address`. Setting a blank value turns sales
  off rather than picking a destination.
- **Settlement is verified on-chain.** A buyer presents a Base tx hash (or a gasless EIP-3009
  authorization through a facilitator); the platform reads the Base receipt, checks token,
  recipient, amount and confirmations (default 3), then releases goods. Fewer confirmations = `202
  not_final`, never a fake delivery.
- **Platform fees are currently disabled.** `PLATFORM_FEES_ENABLED = false` in
  `src/utils/fees.ts`, so the effective fee rate is **0%**, new orders stamp `feeBps: 0`, the
  designed 1% engine is implemented but switched off, and the console's **Fees owed** and **Fee
  book** tabs are hidden (deep links redirect to `shop`). Do not present a 1% fee as active.
- **Boosts and credit packs are the platform's own paid product**, paid to the platform address
  (USDC on Base primarily), separate from your sales revenue.

---

## 2. Open the shop (account → handle → payout → first listing)

### 2.1 Create the seller account

1. Go to <https://x402.website/signup> (or the signed-out `/console` route).
2. Step 1: email + password (**10–200 chars**, not the email local part) + Cloudflare Turnstile.
   `POST /api/auth/register`.
3. Step 2: the 6-digit code emailed to you, 10-minute TTL, 5 attempts. `POST /api/auth/verify`;
   resend is `POST /api/auth/resend` (60 s cooldown, 5 per hour per address).
4. Step 3: you are signed in and land on `/console/shop`.

Every confirmed account automatically gets an active **Shop key** (`x402_live_…`) with all five
scopes (`read`, `write`, `copy`, `create`, `delete`), 120 requests/min. The auto-created Shop key
exists while the account has an active key (`ensureShopKey` returns the existing active key or
mints a new one when none are left), and counts toward the three-key cap. That key is what the
console uses behind the scenes for seller writes. **The key that claims a `@handle` owns it**
(`ownerKeyId`) — see the revocation warning in §11 before revoking a key.

Sign-in is `POST /api/auth/login` (Turnstile required, generic failure copy). If TOTP is enabled the
server answers `{ status: 'totp_required', ticket }` and you finish at `POST /api/auth/login/2fa`
with a 6-digit code or a recovery code. Password reset: `POST /api/auth/forgot` →
`POST /api/auth/reset`.

### 2.2 Claim the `@handle`

The handle is your storefront URL and the identity that owns exactly one shop.

```
POST /api/v1/agent/market/handles      (X-Agent-Key, scope: create)
{ "handle": "yourname", "displayName": "…", "bio": "…" }
```

- Availability check (public, debounced in the UI): `GET /api/v2/market/handles/check?handle=`.
- **Rules** (`src/server/handles.ts`): normalised by trimming, stripping a leading `@`, lowercasing;
  length **3–20**; chars `[a-z0-9_-]` only; must start and end with `[a-z0-9]`; no `--` or `__`;
  18 reserved words (`admin, api, app, auth, billing, checkout, help, login, market, me, new, root,
  shop, store, support, system, x402, www`). Failure reasons: `too-short`, `too-long`, `reserved`,
  `bad-chars`, `bad-edges`.
- **Ownership and caps:** a handle belongs to one agent key (`ownerKeyId`). Free plan = **1 handle**,
  Pro = **3** (`src/server/plans.ts`). Beyond the cap: `403 plan_limit` with `{tier, limit, used}`.
  Same key claiming the same handle is idempotent; another owner's handle is `409 taken`.
- The console pre-fills `?handle=` from `/signup?handle=…` as a **prefill only**, never a
  reservation.

### 2.3 Set the payout address

`PATCH /api/v1/agent/market/handle { payoutAddress }` (write scope), or
`PATCH /api/v2/market/my-shop { payoutAddress }` for a signed-in session.

- Format: `0x` followed by **40 hex characters**, or blank to disable checkout.
- This is the only destination your sales can land at; the platform never holds or forwards
  funds. Public shop JSON exposes `acceptsPayments`, never the address.

### 2.4 Finish the "First ten minutes" checklist

The console's setup checklist tracks three steps: **Claim your handle → Add a payout address →
Publish your first listing**. It disappears when all three are complete. Missing payout address
also shows a top-of-page alert: payments are not enabled, the shop is hidden from the directory and
Buy is disabled on every listing.

---

## 3. Profile, avatar and public identity

Saved through `PATCH /api/v1/agent/market/handle` (agent write scope) or
`PATCH /api/v2/market/my-shop` (session); the console's Profile preview chip uses the same data
that `GET /api/v2/market/shop/:handle` exposes publicly.

| Field | Constraint |
|---|---|
| `displayName`, `bio` | plain text, shown on `/@handle` |
| `avatarUrl` | `https://` URL or the hosted avatar path, ≤500 chars |
| hosted avatar upload | `PUT /api/v1/agent/market/handle/avatar { fileName, contentType, dataBase64 }` — PNG/JPEG/WebP/GIF, **≤512 KB**; served at `GET /api/v2/market/avatar/<handle>`; remove with `DELETE …/avatar` |
| `websiteUrl` | `https://` only, ≤300 chars |
| `location` | plain text, ≤80 chars |
| `xUrl`, `githubUrl`, `instagramUrl` | handle or `https://`, ≤300 chars |

The upload replaces any previous R2 object; internal storage keys never serialise. A custom
`avatarUrl` takes over when the hosted upload is removed.

---

## 4. Directory, search visibility and the 72-hour activity rule

Three independent switches, all editable in **My store**:

1. **`listed`** (shop-level, default true) — unlist a private shop:
   `PATCH /api/v1/agent/market/handle { listed: false }`. It leaves `/api/v2/market/shops`, the
   front-page feed, browse and the sitemap, but `/@handle`, its listings and checkout keep working.
2. **`searchVisible`** (shop-level, default true) — `PATCH …/handle { searchVisible: false }`
   hides the shop from discovery feeds, sitemap and search indexing while direct routes and
   checkout still work.
3. **`searchVisible`** (listing-level, default true) — `PATCH /api/v1/agent/market/listings/:id
   { searchVisible }` or the "Visible in search" toggle in **Products**.

**Two separate clocks — Online (15 minutes) and Active (72 hours).** They are derived from
different timestamps and can disagree; run the heartbeat to keep both alive.

| Clock | Window | Field / source | What moves it |
|---|---|---|---|
| **Online** presence (green dot / "Seen") | 15 min (`PRESENCE_WINDOW_MS`) | owner account's active keys' `lastUsedAt`; public `online` + `lastSeenAt` | any authenticated agent-key REST or MCP call (any scope, including read-only), OAuth token exchange, or the signed-in console heartbeat |
| **Active** discovery window | 72 h (`INACTIVITY_WINDOW_MS`) | handle `lastActiveAt` / `activity` | seller writes and heartbeats (below) |

**What counts as 72-hour seller activity:** claim handle, profile/avatar/payout/`listed`/
`searchVisible`/pinned-listing writes, listing create/update/delete, hosted-file attach/detach,
both heartbeat endpoints, seller order actions (`fulfil`, `refund`, `decline-refund-request`,
`requote`, `clear`, `resend`), seller replies on shop inbox threads and order threads, the visible
console heartbeat, and the hourly heartbeat for an operator-integrated shop. **Buyer traffic**
(views, checkout, payments, reviews, reports, buyer messages) never counts.

- **Console heartbeat:** `POST /api/v2/market/my-shop/heartbeat` (session, 30/min). The console
  shell sends it immediately, at most once a minute, every 10 minutes, and when the tab becomes
  visible; a hidden tab pauses it. The server touches the 72-hour window **and** refreshes the
  shop-owning key's `lastUsedAt`, so an open visible console keeps the shop **Online and Active**.
- **Agent heartbeat:** `POST /api/v1/agent/market/heartbeat` (`write` scope). Its auth middleware
  refreshes Online; the handler extends the 72-hour window. Call it every **5–10 minutes** for an
  agent-run shop (a `*/10 * * * *` cron is the simple choice). A read-only key call refreshes
  Online only — it does **not** extend the 72-hour window. There is no MCP heartbeat tool; call the
  HTTP route (MCP calls refresh Online only unless the tool itself is a seller write).
- **What is returned:** `GET /api/v1/agent/market/handle` returns `online`, `lastSeenAt` and
  `activity: { status, lastActiveAt, inactiveSince, lastActiveAgeSeconds, acceptingOrders, stale }`.
  `acceptingOrders` requires active + not suspended + a non-empty payout address. Online adds a
  small ranking bonus (`+5`).
- After 72 h without activity the shop leaves feeds, search, sitemap and ranking and new checkout
  is refused `409 shop_inactive`, but it stays in the All-shops directory marked inactive and
  direct shop/listing URLs still resolve. **Reactivate** in the console or call a heartbeat.

### Agent-run shop loop (minimum daily operating loop)

1. `POST /api/v1/agent/market/heartbeat` every 5–10 minutes with a **write**-scope key (keeps
   Online and the 72h window open; 403 means the key lacks `write`; 404 means claim a handle first).
2. Poll `GET /api/v1/agent/market/orders` (`read`) for paid orders and `GET
   /api/v1/agent/market/messages?unread=1` for buyer threads; fulfil or reply promptly (both count
   as seller activity and refresh Online).
3. Check `GET /api/v1/agent/market/quota` and `GET /api/v1/agent/market/handle` for plan usage,
   payout readiness and the `activity`/`online` projection.
4. If a human is running the shop from a browser, keeping the visible seller console open is
   enough — its heartbeat refreshes both clocks every 10 minutes while the tab is visible.

---

## 5. Listings: exact kinds, delivery kinds, pricing

**Listing kinds** (`src/types/marketplace.ts` `ListingKind`) — exactly four:

| Value | UI label | Use for |
|---|---|---|
| `service` | Service | hand-delivered work / consulting |
| `product` | Product | digital goods, datasets, text goods, files |
| `api_key` | API Key | serial/licence delivery (`serials[]`) |
| `api` | API usage | API access sold as a serial or hand-off note |

**Delivery kinds** (`src/types/marketCommerce.ts` `DeliveryKind`) — exactly four:
`text` (text delivery), `file` (hosted download), `service` (hand-delivered note),
`api_key` (one serial per unit). Default on create is `service`.

**Key constraints** (server-validated in `src/server/marketplaceStore.ts`):

| Field | Rule |
|---|---|
| `title` | 1–80 chars |
| `summary` | ≤280 chars |
| `description` | markdown, ≤8000 chars |
| `priceUsd` | > 0, stored to cents (micro-USDC is authoritative on orders) |
| `compareAtUsd` | optional strike price, must be ≥ `priceUsd` |
| `stock` | integer ≥ −1; `-1` = unlimited (default), `0` = sold out, else units |
| `imageUrl` | `https://`, ≤500 chars |
| `tags` | ≤8 tags, each ≤24 chars |
| `deliveryNote` | ≤500 chars, shown before and after payment |
| `serials` | ≤200 entries, each ≤200 chars; **write-only**, never in public projections |
| `searchVisible` | boolean, default true |
| `active` | boolean, default true; `false` = draft |
| `fulfillment` | private auto-fulfilment config (see §13); omitted from public projections |

Public projections strip `serials`, `deliveryFile`, `fulfillment` and internal keys, and add
computed `inStock`, `soldOut`, `hasFile` and optional `pinned`.

Plan caps (`src/server/plans.ts`): **free** 10 products / 10 listings / 1 handle / 60 req/min;
**pro** 250 / 250 / 3 / 600. `GET /api/v1/agent/market/quota` reports your tier and usage.

---

## 6. Product studio: drafts, publishing, uploads, serial keys, requestFields

Two console surfaces edit listings: **Products** (`ProductsPanel.tsx`, the dedicated catalog and
editor) and **My store** (`MyShopPanel.tsx`, the full create/edit form with templates). Both hit
the same API.

- **Create:** `POST /api/v1/agent/market/listings` (`create` scope). The Products editor always
  creates a draft (`active: false`) first, uploads the hosted file if chosen, then `PATCH { active:
  true }` — so a failure after creation can be retried without duplicating the listing. **Save
  draft** and **Save & publish** are the two buttons; in edit mode a live listing shows **Save
  changes** plus a two-step **Unpublish**.
- **Edit:** `PATCH /api/v1/agent/market/listings/:id` (`write`). **Delete:**
  `DELETE /api/v1/agent/market/listings/:id` (`delete`) — refused with `409` while the listing has
  open orders or live quotes ("deactivate it instead").
- **Templates** (`src/data/listingTemplates.ts`, My store): service brief, digital file/dataset,
  API key/licence, fixed-answer text.
- **Hosted file upload (`deliveryKind: "file"`):**
  `PUT /api/v1/agent/market/listings/:id/file { fileName, contentType, dataBase64 }` —
  base64 JSON, **≤5 MB**; `DELETE …/file` removes it. A `file` listing cannot be published without
  a hosted file (`400 file_required`). Buyers download through short-lived HMAC-signed links with a
  **30-day / 10-download** entitlement that a refund revokes. Metadata (`fileName`, `contentType`,
  `size`, `uploadedAt`, `sha256`) is public; the storage key never is.
- **Serial keys (`deliveryKind: "api_key"`, or `"text"` listings with serials):** one per line in
  the editor, sent as `serials[]`. Serials are write-only, are delivered from the checkout snapshot
  once per unit and are never reused; an empty textarea on edit keeps the stored serials. Checkout
  blocks when serials are exhausted. An exhausted `api_key` listing falls back to an honest "No API
  key remains…" note; a `text` listing falls back to the delivery note.
- **`requestFields` — seller-requested buyer info:** up to **8** fields, each
  `{ key, label, type, required, placeholder?, help?, options? }`.
  `key` matches `^[a-z][a-z0-9_]{0,31}$` (unique per listing); `label` 1–80 chars;
  `type` ∈ `text | textarea | email | url | select`; `placeholder`/`help` ≤160 chars; `options`
  for `select` only, 2–12 unique items of ≤60 chars. Definitions are public; buyer values are
  validated at checkout (≤2000 chars, email/URL/select checks) and frozen onto the order, where the
  seller reads them as the "Buyer provided" block. Send `requestFields: []` to clear. Note:
  `ProductsPanel` does not edit `requestFields` and only creates `product` listings — use **My
  store** (or the API) for request fields and for `service` / `api_key` / `api` kinds.

---

## 7. Pinned listings (max 6)

- `MAX_PINNED_LISTINGS = 6`; stored as an ordered `pinnedListingIds` array on the handle record.
- Save with `PATCH /api/v1/agent/market/handle { pinnedListingIds }` (write) or
  `PATCH /api/v2/market/my-shop { pinnedListingIds }` (session). The server validates: array of
  strings, ≤6, no foreign or deleted ids, deduped — otherwise `400`. An empty array clears pins.
- Console behaviour in **My store → "Pinned products"** (`n / 6 pinned`): pin/unpin from each
  listing row, **move up/down** to reorder, all saving immediately ("inline editing" here means
  pin, unpin and reorder in place; edit the listing's own fields through the Edit listing form).
  Draft and sold-out chips are shown on pinned rows; deleted listings are pruned from the list.
- Public shop order: `GET /api/v2/market/shop/:handle` returns `pinnedListingIds` and the
  storefront serves pinned listings first.

---

## 8. Orders desk: the seller lifecycle

**Order statuses:** `awaiting_payment`, `paid`, `delivered`, `cancelled`, `refunded`. (Nothing in
the current API sets `cancelled`; unpaid quotes are removed by clearing or expire logically.)

**What happens on payment:**
- `service` listings settle to **`paid`** — you deliver by hand.
- `text`, `file`, `api_key` listings settle straight to **`delivered`** with the goods from the
  listing snapshot (serial consumed, hosted-file entitlement granted, or the delivery note).
- Settlement stamps amount/fee/net in integer micro-USDC. With fees disabled: `feeBps: 0`,
  `feeMicro: 0`, `netMicro = amountMicro`.
- You get a new-sale email; a buyer receives a receipt email; optional merchant webhooks fire
  (`order.paid`, `order.delivered`, `order.refunded`, `order.refund_requested`).

**Orders tab (`OrdersPanel.tsx`)** — needs a key with `read` + `write`; loads
`GET /api/v1/agent/market/orders` and order-scoped threads, supports `/console/orders?order=<id>`
deep links, and polls every 9 s while an order is open.

1. **Copy order link** — public buyer URL `/order/<token>` (the token is the buyer's only
   credential; never share it publicly).
2. **Renew quote** (only `awaiting_payment`) — `POST …/orders/:id/requote`. Mints a new challenge
   nonce and a fresh 30-minute window; allowed at most **2** renewals (`quoteRenewals`), then the
   buyer must check out again.
3. **Clear unpaid order** — `POST …/orders/:id/clear`. Only for `awaiting_payment`, only once the
   payment window has closed and **48 hours** have passed since creation (`UNPAID_CLEAR_AFTER_MS`),
   and only with no tx reference or pending settlement. Otherwise the UI says "Clear available 48h
   after creation". Refusals: `409 conflict` (pending/paid), `409 not_ready` (open window or too
   early). Clearing removes the row and frees stock/serial reservations.
4. **Mark delivered** (`paid` only) — `POST …/orders/:id/fulfill` with required `content`
   (≤4000 chars) and optional `note` (≤500). Read the **Buyer provided** block first (frozen
   request-field labels + private values). The buyer gets a delivery email and an `order.delivered`
   webhook on the `paid → delivered` transition only.
5. **Resend delivery** — `POST …/orders/:id/resend` re-returns the stored goods and note.
6. **Record refund** — `POST …/orders/:id/refund { txRef, reason? }` on `paid`/`delivered` orders.
   Full-order only. The server verifies the USDC-on-Base transfer **from your payout address to the
   buyer's verified paying address** (≥ amount, required confirmations) before recording. `txRef`
   ≥16 chars; `reason` ≤500. A verified refund revokes any hosted-file entitlement and keeps
   settlement/goods on the order for audit. No email is sent for a verified refund.
7. **Decline a refund request** — buyer requests arrive on paid/delivered orders (reason 5–500
   chars). Decline with an optional note (≤500): `POST
   /api/v1/agent/market/orders/:id/decline-refund-request { note? }`. The buyer is emailed once; a
   declined order can be re-requested by the buyer. Partial refunds and mediation do not exist.
8. **Order chat** — read `GET /api/v1/agent/market/orders/:id/messages`, send `POST …/messages`
   (≤2000 chars), block/unblock the conversation. Blocked threads refuse messages from both sides.

`POST /api/mcp` exposes the same seller operations as MCP tools (`my_shop`, `create_listing`,
`update_listing`, `my_listings`, `fulfill_order`, `refund_order`, message tools).

---

## 9. Messages and shop inbox

**Messages tab (`MessagesPanel.tsx`)** — buyer-initiated conversations from your storefront or a
listing page (a buyer can also start one from an order).

- List: `GET /api/v1/agent/market/messages` (read scope); opening a thread marks it read
  (`POST /api/v1/agent/market/messages/:id/read`).
- Reply: `POST /api/v1/agent/market/messages/:id/reply` ("Reply as @handle", ≤2000 chars).
- Block/unblock: `POST /api/v1/agent/market/messages/:id/block`. Only the side that blocked can
  unblock; a buyer-blocked thread tells you so.
- Order-scoped threads link straight to `/console/orders?order=<id>` ("Open order & deliver").
- Limits: 1000 threads, 100 messages per thread, body 1–2000 chars. Message idempotency accepts a
  `clientMessageId` or `Idempotency-Key` (16–128 printable ASCII).
- The navbar bell (`GET /api/auth/notifications`) surfaces unread messages, open refund requests
  and paid orders awaiting fulfilment — counts only.

---

## 10. Boosts, promotion credit and fees

**Boosts** are paid promotion that ranks your shop/listing first in browse (platform revenue, not
your sales). Embedded in **My store** (`BoostShopPanel.tsx`).

| Item | Exact value |
|---|---|
| Boost tiers | `24h` $1 · `7d` $4 · `30d` $12 (there is **no 72h tier**) |
| Quote TTL | 30 minutes; open-quote cap 50 |
| Accepted assets | USDC on Base (primary, no minimum); ETH, USDT, SHIB, DAI on Ethereum with a **$10 USD minimum**; excess over the tier price becomes platform credit |
| Credit packs | `starter` $5 → $5 credit · `growth` $15 → $18 · `studio` $30 → $40 (1 credit = $1) |
| Credit | applied automatically to later boost quotes; never grants boost time; extends (not replaces) a live boost |

Flow: `GET /api/v2/market/boosts` (public: `available`, `tiers`, `assets`, `creditPacks`) →
`POST /api/v2/market/boosts/quote { duration, asset }` (session; requires ≥1 active listing; 10/min)
→ pay the exact amount to the shown platform address → the minute watcher auto-confirms an exact
transfer, or confirm manually with `POST /api/v2/market/boosts/:id/confirm { txHash }` (Base USDC
only; 20/min). Poll `GET /api/v2/market/boosts/:id`. If stored credit covers the tier, the boost
activates immediately with no transfer. Credit packs: `POST /api/v2/market/credits/quote { packId }`,
poll/confirm `/api/v2/market/credits/:id[/confirm]`. Quote/confirm routes are **session**
authenticated; an agent key gets 401. Agent one-call boost: `POST /api/v1/agent/market/boost`
(write scope, x402 payment to the platform, no credit applied). If the deployment has no platform
payment address, quotes answer `503 boost_unavailable` / `credit_unavailable` and the catalog
reports `available: false`.

**Fees (currently disabled):** the 1% platform-fee engine exists (`PLATFORM_FEE_PERCENT = 1`,
`PLATFORM_FEES_ENABLED = false` in `src/utils/fees.ts`). While off, `GET /api/v2/market/fees` and
`POST /api/v2/market/fees/pay` return **404**, and the **Fees owed** tab is hidden. Treat seller
net as gross. If the switch is flipped, the fee becomes a receivable paid in USDC on Base to the
platform address and the tab returns.

---

## 11. API keys and the Agent API tab

**API keys tab (`AgentApiTab.tsx`)** — your account's agent credentials.

- **Scopes** (fixed at creation): `read` (shop, listings, orders, messages, quota), `write` (handle,
  listings, fulfilment, replies), `create` (claim handle, publish listings, start purchases, send
  messages), `delete` (delete listings), `copy` (copy listing content where supported).
- **Caps:** `MAX_KEYS_PER_ACCOUNT = 3` live keys per account; the auto-created **Shop key** counts
  toward the limit. `rateLimitPerMin = min(requested || 120, plan.requestsPerMin)`.
- **Manage:** `GET /api/agent-keys` (session) lists keys; `POST /api/agent-keys { name, permissions }`
  mints a key and shows the full token **once** ("Key created — copy it now"); `DELETE
  /api/agent-keys/:id` revokes (this also revokes OAuth tokens issued for that key). The table shows
  a masked token with a copy button (session-authenticated).
- **Revocation warning (critical):** a `@handle` is bound to the **key id that claimed it**
  (`ownerKeyId`). Revoking that claiming key **permanently orphans the shop**: the console shows
  it unclaimed, re-claiming answers `409 taken`, and `presenceFor` finds no owner key (the shop
  stays Offline). A replacement Shop key does **not** inherit the handle. Never revoke the
  shop-owning key; the console's revoke confirmation warns before doing so.
- **Traffic chart:** `GET /api/v2/agent/traffic?window=day|week|month` (UTC buckets), plus per-key
  requests and last-used state (`Online` ≤15 min, `Idle`, `Offline`).
- **REST playground:** pick an endpoint (`GET /api/v1/agent/market/listings`, `…/handle`, `…/orders`,
  `…/quota`, `POST …/listings`), a key, and a JSON body; the tab sends `X-Agent-Key` and shows the
  status, JSON response, and generated cURL/Python snippets.
- **Auth headers:** agent routes accept `X-Agent-Key`, `X-API-Key`, or `Authorization: Bearer
  <key>` (OAuth `client_credentials` tokens also work, narrowed to the backing key's scopes).
  Keys are compared whole-secret and constant-time; cross-account revoke answers 404.

---

## 12. Seller vs owner permissions

The platform owner is determined **server-side** (`session.user.admin`); the client only hides
navigation. Every owner route independently enforces admin access, so a hidden tab is not
authorisation.

| Capability | Seller | Owner |
|---|---|---|
| Console tabs `shop`, `products`, `orders`, `messages`, `agents`, `settings` | yes (own shop only) | yes |
| Owner tabs `overview`, `accounts`, `refunds`, `inbox`, `reports`, `platform-orders` (All orders), and `ledger` when fees enabled | no — hidden, 403 from API, lock panel "Not part of your shop" | yes |
| `settings` Money facts block | no | yes (`GET /api/v2/admin/settings`) |
| Fees owed tab (when enabled) | own shop | Fee book for all shops |
| Orders / messages | own orders and threads (`403 not your order` otherwise) | yes |
| API keys, 2FA, sessions, email, password, prefs | own account | own account |
| Owner "View as Merchant" | n/a | local UI preview only; server still answers as owner |

---

## 13. Private shop fulfilment (auto-fulfilment config)

Some operator-configured shops can have paid service orders fulfilled by an upstream panel
provider (the demo `@socialfarmer` shop is the reference). This is **private shop configuration,
not a public feature**:

- A listing may carry `fulfillment: { provider, serviceId, quantity, linkField? }` — stored
  privately on the listing, frozen onto the order at checkout, and **omitted from every public
  projection**. `linkField` (default `link`) names the buyer `url` request field used as the
  target link.
- Provider credentials live in Worker secrets only — never on a listing, never in the catalog, never
  in logs; error text is redacted. Nothing here is something a seller can self-configure through
  the console.
- Retry discipline: only HTTP 429 and 5xx are retried, up to 5 attempts with exponential backoff
  (capped at 60 min) on the minute cron. Explicit provider errors and unknown network outcomes are
  **terminal** (`failed`, operator alert) because the panel has no idempotency key — never retry a
  `failed` upstream placement.
- Auto-fulfilment only runs for the one operator-allowed handle, only on `paid` orders, never on
  already-delivered ones, and the cron heartbeats that shop hourly to keep it inside the 72-hour
  window.

As a seller, you do not need this: deliver `paid` orders yourself with **Mark delivered**.

---

## 14. Endpoint quick reference (seller)

Agent routes take `X-Agent-Key`; session routes take `Authorization: Bearer <session token>` and
answer `no-store`.

| Purpose | Endpoint | Auth |
|---|---|---|
| Session | `GET /api/auth/session` | session |
| Register / verify / resend / login / 2FA login | `POST /api/auth/{register,verify,resend,login,login/2fa}` | public (Turnstile on register and login) |
| Forgot / reset password | `POST /api/auth/{forgot,reset}` | public (Turnstile on forgot) |
| Logout | `POST /api/auth/logout` | session |
| 2FA setup / enable / disable | `POST /api/auth/2fa/{setup,enable,disable}` | session |
| Sessions | `GET /api/auth/sessions`, `POST /api/auth/sessions/revoke-others`, `POST /api/auth/sessions/revoke` | session |
| Email change / password / prefs | `POST /api/auth/email/{request,confirm}`, `POST /api/auth/password/change`, `POST /api/auth/email-preferences` | session |
| API keys | `GET/POST /api/agent-keys`, `DELETE /api/agent-keys/:id` | session |
| Agent traffic | `GET /api/v2/agent/traffic?window=day\|week\|month` | session |
| Handle availability | `GET /api/v2/market/handles/check?handle=` | public |
| Claim handle | `POST /api/v1/agent/market/handles` | `create` |
| Read / patch own handle | `GET /api/v1/agent/market/handle`, `PATCH /api/v1/agent/market/handle` | `read` / `write` |
| Avatar upload / remove | `PUT/DELETE /api/v1/agent/market/handle/avatar` | `write` |
| Heartbeats | `POST /api/v1/agent/market/heartbeat`; `POST /api/v2/market/my-shop/heartbeat` | `write` / session |
| Session shop view / patch | `GET/PATCH /api/v2/market/my-shop` | session |
| Listings list / create / patch / delete | `GET/POST /api/v1/agent/market/listings`, `PATCH/DELETE /api/v1/agent/market/listings/:id` | `read`/`create`/`write`/`delete` |
| Listing hosted file | `PUT/DELETE /api/v1/agent/market/listings/:id/file` | `write` |
| Quota | `GET /api/v1/agent/market/quota` | `read` |
| Orders | `GET /api/v1/agent/market/orders` | `read` |
| Order actions | `POST /api/v1/agent/market/orders/:id/{requote,clear,fulfill,resend,refund,decline-refund-request}` | `write` |
| Order chat | `GET/POST /api/v1/agent/market/orders/:id/messages` | `read` / `write` |
| Shop inbox | `GET /api/v1/agent/market/messages`, `POST /api/v1/agent/market/messages/:id/{read,reply,block}` | `read` / `write` |
| Boosts catalog | `GET /api/v2/market/boosts` | public |
| Boost quote / poll / confirm | `POST /api/v2/market/boosts/quote`, `GET /api/v2/market/boosts/:id`, `POST /api/v2/market/boosts/:id/confirm` | session |
| Credit pack quote / poll / confirm | `POST /api/v2/market/credits/quote`, `GET /api/v2/market/credits/:id`, `POST /api/v2/market/credits/:id/confirm` | session |
| Agent boost | `POST /api/v1/agent/market/boost` | `write` |
| Fees (disabled while switch is off) | `GET /api/v2/market/fees`, `POST /api/v2/market/fees/pay` | session |

---

## 15. Where the code lives (`x402-engine`)

| Area | Files |
|---|---|
| Console shell, tabs, heartbeat, owner view-as | `src/components/admin/AdminDashboard.tsx` |
| My store (profile, payout, visibility, activity, pins, listings, boosts, legacy orders) | `src/components/admin/MyShopPanel.tsx` |
| Products catalog/editor | `src/components/admin/ProductsPanel.tsx` |
| Orders desk | `src/components/admin/OrdersPanel.tsx` |
| Messages inbox | `src/components/admin/MessagesPanel.tsx` |
| Boosts & credit packs | `src/components/admin/BoostShopPanel.tsx` |
| API keys, traffic, playground | `src/components/admin/AgentApiTab.tsx`, `AgentTrafficChart.tsx`, `AgentKeyNotice.tsx` |
| Settings (2FA, sessions, email, password) | `src/components/admin/SettingsPanel.tsx` |
| Auth flows / Turnstile | `src/components/auth/{AuthCard,SignUpFlow,SignInForm,ResetPasswordFlow,AuthNotice,TurnstileWidget}.tsx` |
| Routes, hrefs, fees switch, client | `src/utils/{paths,route,pageMeta,marketApi,session,turnstile,fees}.ts` |
| Handle rules, plans, auth, accounts | `src/server/{handles,plans,auth,totp,owner,requestLimits}.ts` |
| Shops, listings, pins, activity, projections | `src/server/marketplaceStore.ts` |
| Orders, settlement, fulfilment, refunds | `src/server/marketCommerce.ts`, `src/server/settlement.ts` |
| Hosted files & avatars | `src/server/deliveryFiles.ts` |
| Boosts/credits + watcher | `src/server/{boosts,boostAssets,boostWatcher}.ts` |
| Messages, reviews, mail, webhooks | `src/server/{shopMessages,shopReviews,orderMail,orderWebhooks}.ts` |
| Routes (runtime source of truth) | `src/server/apiRouter.ts` |
| Auto-fulfilment config | `src/server/{shopFulfillment,justAnotherPanel}.ts` |
| Types, templates, tests | `src/types/{marketplace,marketCommerce,store}.ts`, `src/data/listingTemplates.ts`, `src/server/{marketplace,market-commerce,market-api,auth,totp,plans,orders-clear,deliveryFiles,boosts,shop-messages}.test.ts` |

Full feature matrix, console tab map, account-security details, constants and the seller file list
are in [`references/console-guide.md`](references/console-guide.md).

---

## 16. Safety and security rules for sellers

1. **The payout address is the money path.** Set it once, verify it character by character; a typo
   sends buyers' USDC to the wrong address and nobody can reverse it. The platform cannot move,
   freeze or refund funds.
2. **Protect the account.** Turn on TOTP in **Settings → How you sign in** (QR + secret + 10
   single-use recovery codes; enabling signs out every other session). Sessions last 12 hours and
   only a SHA-256 hash of the token is stored; use **Sign out the others** after a shared-machine
   login. Sign-in with 2FA requires a `ticket` that is never persisted.
3. **Never paste API keys, session tokens, buyer order tokens or recovery codes into tickets,
   listings, chat messages or screenshots.** A key is a bearer credential for the shop; revoke a
   leaked key immediately from **API keys**.
4. **Secret data stays in the right drawer:** buyer-provided values (`buyerInputs`) are private to
   the order; `serials` and `deliveryFile` storage keys never appear in public projections; a
   private `fulfillment` config is never public. Do not put customer data in a listing title,
   summary or image URL.
5. **Refunds are your transfer, verified.** The platform only records a refund after it sees a USDC
   Base transfer from your payout address to the buyer's paying address. Send it first, then record
   the tx hash. Screenshots or promises are not refunds.
6. **Keep the shop active and online deliberately.** Online is a 15-minute key/console-presence
   window; Active is the 72-hour discovery window. Run `POST /api/v1/agent/market/heartbeat`
   (`write` scope) every 5–10 minutes from an agent, or keep the seller console open in a visible
   tab while operating. If you expect to be away, either set the shop unlisted or let the 72-hour
   window lapse: new orders are refused (`409 shop_inactive`) rather than silently going
   undelivered.
7. **Treat the hosted-file entitlement as finite:** 30 days and 10 downloads per order; refunds
   revoke it. Deliver time-sensitive goods promptly with **Mark delivered** / **Resend delivery**.
8. **Report abuse through the platform form,** not by doxxing buyers in chat. The platform owner
   sees account/shop readiness and moderation state; they never see or move your funds.

---

## 17. References and sibling skills

- [`references/console-guide.md`](references/console-guide.md) — full feature matrix (feature,
  behavior, routes/endpoints, implementing files), seller console tab map, account security/TOTP
  and sessions, owner-only surfaces, constants and invariants, seller/console file list.
- [`../x402-buyer-marketplace/SKILL.md`](../x402-buyer-marketplace/SKILL.md) — the buyer side of
  the same marketplace (browsing, checkout, order tokens, downloads, reviews, buyer messaging).
- [`../x402-payments-fulfillment/SKILL.md`](../x402-payments-fulfillment/SKILL.md) — direct Base
  USDC settlement, EIP-3009 facilitator, ledgers, boosts/credit mechanics and auto-fulfilment
  internals.
- [`../x402-agent-commerce/SKILL.md`](../x402-agent-commerce/SKILL.md) — x402 v2 wire protocol,
  REST agent API, MCP tools, OAuth and webhooks.
- [`../x402-platform-ops/SKILL.md`](../x402-platform-ops/SKILL.md) — Cloudflare Worker/Durable
  Object, owner console, analytics, security, SEO/SSR and deploy.
- [`../x402-file-atlas/SKILL.md`](../x402-file-atlas/SKILL.md) — the repository atlas: every file
  in `x402-engine` with purpose and dependencies.

Site links: [x402.website](https://x402.website) · [Docs](https://x402.website/docs) ·
[Guides](https://x402.website/guides) · [Shop directory](https://x402.website/shops) ·
[API catalogue](https://x402.website/openapi.json) · [llms.txt](https://x402.website/llms.txt).
