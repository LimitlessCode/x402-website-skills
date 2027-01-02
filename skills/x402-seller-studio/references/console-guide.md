# x402.website Seller Console Guide — Feature Matrix, Tabs, Security and Constants

Detailed reference for `skills/x402-seller-studio/SKILL.md`. It covers every seller-facing surface
of [x402.website](https://x402.website): the console tab map, a feature matrix (feature, behavior,
routes/endpoints, implementing files), account security/TOTP/sessions, owner-only surfaces,
constants and invariants, and the seller/console file list.

Sources: the internal swarm research notes, verified against the
`x402-engine` working tree at commit `d8790be` (read-only; plus the seller heartbeat/presence fixes). Where a design doc and the code
disagree, the code is reported.

No secrets, tokens, personal emails, private payout addresses or environment-file contents appear
here. No provider or customer data is reproduced.

---

## 1. Seller console tab map

The console shell is `src/components/admin/AdminDashboard.tsx`. Tabs are path segments, not query
params: `/console` defaults to `shop`; `/console/<tab>` accepts only a real tab id; an invented tab
falls through to the 404 route. Console pages are sent `noindex, nofollow` with canonical
`/console/<tab>` (`src/utils/pageMeta.ts`, `src/server/head.ts`). Signed-out `/console*` renders the
sign-in card.

| Group | Tab id | Label | URL | Visibility | Owns | Component |
|---|---|---|---|---|---|---|
| Selling | `shop` | My store | `/console/shop` | every signed-in user | handle claim/edit, profile, avatar, payout, directory/search toggles, online/seen presence chip next to `@handle`, activity + heartbeat, pinned listings, listing catalog (create/edit/templates), boosts, legacy orders list | `MyShopPanel.tsx` |
| Selling | `products` | Products | `/console/products` | every signed-in user | dedicated product catalog + editor (cards, filters, draft/publish/unpublish, hosted file, serials) | `ProductsPanel.tsx` |
| Selling | `orders` | Orders | `/console/orders` | every signed-in user | orders desk: detail, deliver, resend, requote, clear unpaid, refund, decline refund request, order chat | `OrdersPanel.tsx` |
| Selling | `messages` | Messages | `/console/messages` | every signed-in user | shop inbox: buyer-initiated threads, read/reply/block, links to listing and order | `MessagesPanel.tsx` |
| Money | `fees` | Fees owed | `/console/fees` | hidden while `PLATFORM_FEES_ENABLED === false` | seller fee statement + pay-with-txHash (404 while disabled) | `FeesPanel.tsx` |
| Agents | `agents` | API keys | `/console/agents` | every signed-in user | key table, scope help, traffic chart, key provisioning, REST playground | `AgentApiTab.tsx`, `AgentTrafficChart.tsx` |
| Account | `settings` | Settings | `/console/settings` | every signed-in user | 2FA, account email, password, email preferences, sessions; owner also sees Money facts | `SettingsPanel.tsx` |
| The platform | `overview` | Overview | `/console/overview` | owner (`adminOnly`) | funnel + insights, charts, drill modals | `OverviewPanel.tsx`, `OverviewCharts.tsx`, `OverviewModals.tsx` |
| The platform | `ledger` | Fee book | `/console/ledger` | owner, hidden while fees disabled | platform-wide fee receivable book | `FeeLedgerPanel.tsx` |
| The platform | `accounts` | Accounts | `/console/accounts` | owner (`adminOnly`) | account register, shop suspend/restore, key revoke, audit, CSV | `AdminAccountsPanel.tsx` |
| The platform | `refunds` | Refunds | `/console/refunds` | owner (`adminOnly`) | read-only refund-request queue, operator note, seller nudge | `RefundsPanel.tsx` |
| The platform | `inbox` | Inbox | `/console/inbox` | owner (`adminOnly`) | support mailbox, threads, reply, delete | `InboxPanel.tsx` |
| The platform | `reports` | Reports | `/console/reports` | owner (`adminOnly`) | public reports, resolution, listing takedown, shop suspend | `ReportsTab.tsx` |
| The platform | `platform-orders` | All orders | `/console/platform-orders` | owner (`adminOnly`) | platform-wide orders desk with search/detail | `PlatformOrdersPanel.tsx` |

**Shell behaviours**

- `isOwner = currentUser.role === 'admin'` (derived server-side from `session.user.admin`); an owner
  in Merchant view shows no admin items and is moved to `shop` if they were on an admin tab.
- Deep links to a hidden fees tab (`fees` or `ledger`) redirect to `shop`.
- A merchant opening an admin-only URL gets the lock panel: "Not part of your shop / This section
  belongs to the platform, not to a merchant account." + "Back to my store".
- Header identity strip: store mark, identity title (`storeName` or Platform / My store),
  Owner | Merchant chip, account line, and for owners the **View as** segmented control with the
  note that reloading returns to owner view (`merchantView` is local state only).
- Console heartbeat: while the shell is mounted and the tab is **visible**, it POSTs `/api/v2/market/my-shop/heartbeat` immediately, at most once a minute, every 10 minutes, and on becoming visible. A hidden tab pauses it. The server touches the 72-hour activity window and refreshes the shop-owning key's `lastUsedAt`, so an open visible console keeps the shop Online (15-min window) and Active (72-h window).
- Rail: vertical `lg:w-60` sticky groups on desktop; below `lg` a horizontal scroll strip with
  "Swipe for more", arrow buttons, and active-item reveal (reduced-motion respected).
- Navbar (`src/components/Navbar.tsx`): public rail (Browse, New, Guides, Docs), My store entry,
  notification bell (`GET /api/auth/notifications`, polled every minute while visible, counts only),
  account menu with seller links plus owner Platform links.
- Seller panels receive the account's agent keys from `App.tsx` (`GET /api/agent-keys`); each picks a key with the scopes it needs (My store now prefers an active key with both `create`+`write`, then any `write` key, then the first active key; `read`+`write` for orders/messages) and otherwise shows `AgentKeyNotice.tsx` (loading / retry / "No active API key" + "Open API keys").

---

## 2. Feature matrix

Columns: **Feature**, **Behavior**, **Routes / endpoints**, **Implementing files**.

### 2.1 Account, auth and settings

| Feature | Behavior | Routes / endpoints | Implementing files |
|---|---|---|---|
| Sign-up | Three steps (email → verify → done). Email + password (10–200 chars, not the email local part) + Turnstile. 6-digit code, 10-minute TTL, 5 attempts; resend has a 60 s cooldown and shares a 5-per-hour per-address budget with registration. A local-dev "dev code" box appears only under the console mail transport in development. | `POST /api/auth/register {email,password,turnstileToken}`, `POST /api/auth/verify {email,code}`, `POST /api/auth/resend {email}`, `GET /api/auth/config` | `SignUpFlow.tsx`, `TurnstileWidget.tsx`, `AuthNotice.tsx`, `src/utils/turnstile.ts`, `src/server/auth.ts` |
| Handle intent pass-through | `/signup?handle=…` is sanitised (strip `@`, lowercase, `[a-z0-9_-]`, ≤20) and carried to `/console/shop?handle=…` to prefill the claim field; never reserves the handle. | SPA routing only | `SignUpFlow.tsx` (`sanitizeHandleIntent`), `src/App.tsx` |
| Sign-in | Turnstile required; generic failure copy ("Email or password is not correct."); rate-limited 10/min per IP and per email. On success the console opens `/console/shop`. | `POST /api/auth/login {email,password,turnstileToken}` | `SignInForm.tsx`, `AuthCard.tsx`, `src/server/auth.ts` |
| Second factor at sign-in | Server answers `200 {status:'totp_required', ticket, expiresIn}` (5-minute ticket). Form swaps to a 6-digit or recovery-code step; ticket is component state only. 5 wrong codes burn the ticket; 429 → "Too many attempts on this sign-in. Start over and sign in again." | `POST /api/auth/login/2fa {ticket,code}` | `SignInForm.tsx`, `src/server/auth.ts` |
| Password reset | Request → reset → done. Forgot uses Turnstile and answers identically whether the address exists. Reset needs the 6-digit code (10 min, 5 attempts) and a new password; success revokes **every** session. | `POST /api/auth/forgot {email,turnstileToken}`, `POST /api/auth/reset {email,code,password}` | `ResetPasswordFlow.tsx`, `src/server/auth.ts` |
| Sign out | Deletes only the calling session token; client clears `localStorage['x402.session']`. | `POST /api/auth/logout` | `src/App.tsx`, `src/utils/session.ts`, `src/server/auth.ts` |
| Settings shell | Visible to every signed-in user; owner sees Money facts too. Sections: Money facts (owner), How you sign in, Account email, Change password, Email preferences, Sessions. | `GET /api/auth/session`; owner: `GET /api/v2/admin/settings` | `SettingsPanel.tsx` |
| TOTP enrolment | Password re-entry → setup → QR (`qrcode.react`, 176 px), secret, otpauth URI, 10 single-use recovery codes shown once → enable with a code. Enabling signs out every other session. Disable requires password + code/recovery code and deletes recovery codes. | `POST /api/auth/2fa/setup {password}`, `POST /api/auth/2fa/enable {code}`, `POST /api/auth/2fa/disable {password,code}` | `SettingsPanel.tsx`, `src/server/auth.ts`, `src/server/totp.ts` |
| Active sessions | List of sessions (created, this session / other, expiry); one button "Sign out the others". There is no per-row revoke control in the UI even though the endpoint exists. | `GET /api/auth/sessions`, `POST /api/auth/sessions/revoke-others`, `POST /api/auth/sessions/revoke {id}` | `SettingsPanel.tsx`, `src/server/auth.ts` |
| Change account email | Current password + new address → code sent to the new address → confirm. Sessions stay signed in. The platform owner's email cannot be changed (`403 owner_email_locked`). | `POST /api/auth/email/request {newEmail,password}`, `POST /api/auth/email/confirm {code}` | `SettingsPanel.tsx`, `src/server/auth.ts` |
| Change password | Current + new + confirm; client rules ≥10, ≤200, not email local part, confirmation match. Other sessions are signed out; this one kept; any pending reset record is cleared. | `POST /api/auth/password/change {currentPassword,newPassword}` | `SettingsPanel.tsx`, `src/server/auth.ts` |
| Email preference | One checkbox: "Receive product updates and announcements" (`announcementsOptOut`). Only bulk announcements honour it; transactional mail always sends. | `POST /api/auth/email-preferences {announcementsOptOut}` | `SettingsPanel.tsx`, `src/server/auth.ts` |
| Notification bell | Signed-in bell with counts for unread shop messages, open refund requests, paid orders awaiting fulfilment, owner inbox unread; validated row kinds/tabs navigate to the matching console tab; badge caps at `99+`. | `GET /api/auth/notifications` | `Navbar.tsx`, `src/server/apiRouter.ts` |

### 2.2 My store: handle, profile, payout, visibility, activity, pins

| Feature | Behavior | Routes / endpoints | Implementing files |
|---|---|---|---|
| Key requirement | Panels use the account's first active agent key with the needed scope; shared notice when none is usable. | `GET /api/agent-keys` | `AgentKeyNotice.tsx`, `src/App.tsx` |
| Handle claim | Debounced (400 ms) availability check, then claim with optional display name and bio. Errors surface server text (`plan_limit`, `taken`, invalid handle). Same key + same handle is idempotent; another owner's handle is `409 taken`; cap is `403 plan_limit` (free 1, pro 3). | `GET /api/v2/market/handles/check?handle=`, `POST /api/v1/agent/market/handles {handle,displayName,bio}` | `MyShopPanel.tsx`, `src/server/handles.ts`, `src/server/marketplaceStore.ts`, `src/server/plans.ts` |
| Setup checklist | "First ten minutes": Claim your handle → Add a payout address → Publish your first listing; each Done/Current with one action; hidden when all three are done. | — (UI state from handle + listings) | `MyShopPanel.tsx` (`SetupChecklist`) |
| Shop card | Handle, `listed` / `searchVisible` state words, public link, plan and listing usage, link to the public shop. | `GET /api/v1/agent/market/handle`, `GET /api/v1/agent/market/quota` | `MyShopPanel.tsx` |
| Profile editor | Display name, bio, avatar, website (`https://`, ≤300), location (≤80), X, GitHub, Instagram (handle or `https://`, ≤300), with a "Profile preview" chip. Client and server validate. | `PATCH /api/v1/agent/market/handle`; session `PATCH /api/v2/market/my-shop`; public `GET /api/v2/market/shop/:handle` | `MyShopPanel.tsx`, `src/server/marketplaceStore.ts` |
| Avatar upload | PNG/JPEG/WebP/GIF ≤512 KB, read as base64 data URL, stored in R2 (replacing deletes the previous object), served publicly with ETag/nosniff; remove restores any custom URL. Internal key never serialises. | `PUT /api/v1/agent/market/handle/avatar {fileName,contentType,dataBase64}`, `DELETE /api/v1/agent/market/handle/avatar`, `GET /api/v2/market/avatar/:handle` | `MyShopPanel.tsx`, `src/server/deliveryFiles.ts`, `src/server/apiRouter.ts` |
| Payout address | `0x` + 40 hex or blank (blank disables checkout and hides the shop from the directory). Missing address shows a top-of-page alert and a checklist step; checkout refuses `409 no_payout_address`. | `PATCH /api/v1/agent/market/handle {payoutAddress}` | `MyShopPanel.tsx`, `src/server/marketplaceStore.ts` |
| Directory visibility | `listed` (default true): unlisted shops leave the directory endpoints, front-page feed, browse and sitemap, but `/@handle`, listings and checkout still work. | `PATCH /api/v1/agent/market/handle {listed}` | `MyShopPanel.tsx`, `src/server/marketplaceStore.ts` |
| Search visibility | Shop-level `searchVisible` (default true): false hides the shop from discovery feeds, sitemap and search indexing while direct routes and checkout work. Listing-level `searchVisible` is in Products and the listings PATCH. | `PATCH …/handle {searchVisible}`, `PATCH /api/v1/agent/market/listings/:id {searchVisible}` | `MyShopPanel.tsx`, `ProductsPanel.tsx`, `src/server/marketplaceStore.ts` |
| Activity (72 h), presence and reactivate | Handle responses carry `activity: {status, lastActiveAt, inactiveSince, lastActiveAgeSeconds, acceptingOrders, stale}` plus `online`/`lastSeenAt` (15-min presence window). Inactive shops show "Inactive — hidden" and a "Reactivate shop" button. Seller writes and heartbeats touch activity; seller replies, order replies and resend count; buyer traffic never does. Console heartbeat touches activity and refreshes owning-key presence while visible. | `POST /api/v1/agent/market/heartbeat` (write), `POST /api/v2/market/my-shop/heartbeat` (session, 30/min) | `MyShopPanel.tsx`, `AdminDashboard.tsx`, `src/server/marketplaceStore.ts`, `src/server/apiRouter.ts` |
| Pinned listings | Ordered `pinnedListingIds`, max 6. Pin/unpin from listing rows, move up/down to reorder, immediate save; drafts/sold-out chips; deleted ids pruned. Server validates shape, limit, duplicates and ownership (400 otherwise). | `PATCH /api/v1/agent/market/handle {pinnedListingIds}`, `PATCH /api/v2/market/my-shop {pinnedListingIds}`; public order via `GET /api/v2/market/shop/:handle` | `MyShopPanel.tsx`, `src/types/marketplace.ts` (`MAX_PINNED_LISTINGS`), `src/server/marketplaceStore.ts` |
| Session shop view | Signed-in view of the claimed handle, `acceptsPayments`, money summary and boost summary; also accepts a requested handle query for multi-shop keys. | `GET /api/v2/market/my-shop`, `PATCH /api/v2/market/my-shop` (60/min) | `src/server/apiRouter.ts`, `src/utils/marketApi.ts` |

### 2.3 Listings and product studio

| Feature | Behavior | Routes / endpoints | Implementing files |
|---|---|---|---|
| Kinds and delivery | Kinds exactly `service`, `product`, `api_key`, `api` (UI label "API usage"). Delivery kinds exactly `text`, `file`, `service`, `api_key`; default `service`. | `POST /api/v1/agent/market/listings {kind,…}` | `src/types/marketplace.ts`, `src/types/marketCommerce.ts`, `src/server/marketplaceStore.ts` |
| My store catalog | "Catalog / Listings": New listing with four starter templates (service brief, digital file, API key/licence, fixed-answer); create form (kind, title, price, summary, commerce/storefront/hand-off sections); rows with Live/Draft, Sold out, price, kind/delivery labels, stock, stats, pin toggle, copy id, edit, power toggle, delete with confirm. Edit adds hosted file upload/remove. | `GET/POST /api/v1/agent/market/listings`, `PATCH/DELETE /api/v1/agent/market/listings/:id` | `MyShopPanel.tsx`, `src/data/listingTemplates.ts` |
| Products catalog/editor | Dedicated grid with kind filter (All / products / services / API keys), per-card stats (`views · quotes · sold · $net`), view/edit/take-offline-or-publish/delete actions. Editor: title, price, compare-at, summary, markdown description, image URL, tags, delivery kind, stock, "Visible in search", delivery note, serial keys, hosted file. New products are created `active:false` then uploaded then published; live edits show Save changes + two-step Unpublish. | `POST /api/v1/agent/market/listings`, `PATCH /api/v1/agent/market/listings/:id`, `DELETE /api/v1/agent/market/listings/:id` | `ProductsPanel.tsx` |
| Field limits | Server-validated: title 1–80, summary ≤280, description ≤8000, imageUrl https ≤500, price > 0 (cents), compareAtUsd ≥ price, stock ≥ −1, deliveryNote ≤500, tags ≤8×24, serials ≤200×200, requestFields ≤8. | same routes | `src/server/marketplaceStore.ts` |
| Drafts and publishing | My store: Save draft (`active:false`) / Publish listing (`active:true`). Active listings with `deliveryKind:'file'` require an attached hosted file (`400 file_required`). Delete is refused with `409 conflict` when `hasOpenOrders`. | `POST/PATCH/DELETE /api/v1/agent/market/listings[/:id]` | `MyShopPanel.tsx`, `ProductsPanel.tsx`, `src/server/apiRouter.ts` |
| Hosted delivery file | Base64 JSON ≤5 MB stored in R2 under the listing; `DELETE` removes it and prunes the stored object. Buyers get short-lived HMAC-signed URLs with a 30-day / 10-download entitlement; refunds revoke it. Metadata public; storage key never. Local dev without R2 answers `503 storage_unavailable`. | `PUT/DELETE /api/v1/agent/market/listings/:id/file`, `GET /api/v2/market/order/:token/file`, `GET /api/v2/market/download/:orderId` | `MyShopPanel.tsx`, `ProductsPanel.tsx`, `src/server/deliveryFiles.ts` |
| Serial keys | One per line in the editor, sent as `serials[]`. Serials are consumed for `api_key` delivery and for `text` delivery when serials exist (one per unit, from the live listing or the checkout snapshot, never reused); write-only and never in public projections; exhausted serials block checkout. An exhausted `api_key` listing delivers an honest "No API key remains…" note instead of the generic fallback. | `POST/PATCH /api/v1/agent/market/listings[/:id]` | `MyShopPanel.tsx`, `src/server/marketplaceStore.ts`, `src/server/marketCommerce.ts` |
| Request fields (`requestFields`) | Up to 8 fields: label, auto-slug key (`^[a-z][a-z0-9_]{0,31}$`, deduped with `_2`), type (`text\|textarea\|email\|url\|select`), placeholder ≤160, help ≤160, options (select only, 2–12 unique ≤60 chars), required flag. Definitions public; buyer values validated at checkout and frozen on the order. My store edits them; Products does not. | `POST/PATCH /api/v1/agent/market/listings[/:id] {requestFields}` | `MyShopPanel.tsx` (`ListingExtrasFields`), `src/server/marketplaceStore.ts`, `src/server/marketCommerce.ts` |
| Plan quota | `plan` limits + `rateLimitPerMin` + `upgrade` + `usage` (`listings`, `handles` counted per key; `products` currently reported as 0). Listing create beyond `maxListings` is `403 plan_limit` with `{tier,limit,used}`. | `GET /api/v1/agent/market/quota` | `src/server/plans.ts`, `src/server/apiRouter.ts`, `MyShopPanel.tsx` |

### 2.4 Orders desk

| Feature | Behavior | Routes / endpoints | Implementing files |
|---|---|---|---|
| Load and poll | `GET …/orders` newest first plus `GET …/messages` for order-scoped threads; `/console/orders?order=<id>` deep link; polls both every 9 s while an order is open; explicit Refresh; skeleton / error+Retry / "No orders yet". | `GET /api/v1/agent/market/orders`, `GET /api/v1/agent/market/messages` | `OrdersPanel.tsx`, `src/utils/marketApi.ts` |
| Statuses | `delivered`, `paid`, `awaiting_payment`, `cancelled`, `refunded` (nothing sets `cancelled`). | — | `src/types/marketCommerce.ts` |
| Detail header | Title, status, qty × unit, gross, date; View listing; Copy order link (`/order/<token>` with fallback URL report). | SPA link only | `OrdersPanel.tsx` |
| Quote renewal | Only `awaiting_payment`; new nonce and 30-minute window; disabled at 2 renewals (`quoteRenewals`); beyond that the buyer must check out again. | `POST /api/v1/agent/market/orders/:id/requote` (write) | `OrdersPanel.tsx`, `src/server/marketCommerce.ts` |
| Clear unpaid order | Only `awaiting_payment`, only after 48 h and a closed payment window, and only with no tx reference or pending settlement. Two-step inline confirm. Refusals: `409 not_ready` (too early / window open), `409 conflict` (pending or paid). Removes the order row and frees reservations. | `POST /api/v1/agent/market/orders/:id/clear` (write) | `OrdersPanel.tsx`, `src/utils/marketApi.ts` (`clearSellerOrder`), `src/server/marketCommerce.ts`, `src/server/orders-clear.test.ts` |
| Buyer provided | Frozen request-field labels + private buyer input values, whitespace-preserving, shown in order details and the fulfil form. | Included in order payload | `OrdersPanel.tsx` |
| Mark delivered | `paid` → `delivered` with required content ≤4000 and optional note ≤500. Repeated call on a delivered order returns it unchanged. Fires buyer delivery email + `order.delivered` webhook once on the transition. | `POST /api/v1/agent/market/orders/:id/fulfill {content,note?}` (write) | `OrdersPanel.tsx`, `src/server/marketCommerce.ts`, `src/server/apiRouter.ts` |
| Resend delivery | Re-returns the stored deliverable and note; also used after auto-delivery. | `POST /api/v1/agent/market/orders/:id/resend` (write) | `OrdersPanel.tsx`, `src/utils/marketApi.ts` |
| Record refund | Full-order only, on `paid`/`delivered`; tx hash ≥16 chars + optional reason ≤500. Server verifies a USDC Base transfer from the payout address to the buyer's verified paying address (amount + confirmations) before recording; `not_final` → 409, refusal → 400. Revokes file entitlement; keeps settlement/goods for audit. Dev without RPC records `verified:false`; production refuses. No email on verified refunds. | `POST /api/v1/agent/market/orders/:id/refund {txRef,reason?}` (write) | `OrdersPanel.tsx`, `src/server/marketCommerce.ts`, `src/server/settlement.ts`, `src/server/apiRouter.ts` |
| Decline refund request | Shown when the buyer's request status is `requested`. Optional decline note ≤500. Buyer is emailed once; the buyer may request again after a decline. No webhook event. | `POST /api/v1/agent/market/orders/:id/decline-refund-request {note?}` (write) | `OrdersPanel.tsx`, `src/server/marketCommerce.ts`, `src/server/orderMail.ts` |
| Order chat | Thread per order with You/Buyer labels; send ≤2000 chars; block/unblock; opening marks read; unread count chip. | `GET/POST /api/v1/agent/market/orders/:id/messages`, `POST /api/v1/agent/market/messages/:id/read` | `OrdersPanel.tsx`, `src/server/shopMessages.ts` |
| My store legacy orders | Narrower duplicate of the orders desk embedded in My store (fulfil, refund, decline, requote, resend, copy order URL). Both call the same endpoints. | same endpoints | `MyShopPanel.tsx` |

### 2.5 Messages inbox

| Feature | Behavior | Routes / endpoints | Implementing files |
|---|---|---|---|
| Thread list | `unreadCount` + per-thread unread; sender name, Human/Agent chip, last activity, optional `@handle` and listing id, preview. Opening marks read locally and on the server. | `GET /api/v1/agent/market/messages`, `POST /api/v1/agent/market/messages/:id/read` | `MessagesPanel.tsx`, `src/server/shopMessages.ts` |
| Thread view | Messages labelled Shop / buyer with timestamps; View listing; "Open order & deliver" deep link for order-scoped threads; block/unblock (only the blocker can unblock; buyer-blocked threads explain themselves). | `GET /api/v1/agent/market/messages` | `MessagesPanel.tsx`, `src/utils/shopMessages.ts` |
| Reply | "Reply as @handle", ≤2000 chars, counter; blocked threads disable sending. Seller replies mark the thread read. | `POST /api/v1/agent/market/messages/:id/reply {body}` | `MessagesPanel.tsx`, `src/server/shopMessages.ts` |
| Block / unblock | Either side can block; a blocked thread refuses messages from both sides; unblock only by the blocker. | `POST /api/v1/agent/market/messages/:id/block` | `MessagesPanel.tsx`, `src/server/shopMessages.ts` |
| Limits and idempotency | 1000 threads, 100 messages per thread (oldest dropped), body 1–2000, name ≤80, email ≤200, ids ≤64. `clientMessageId` or `Idempotency-Key` (16–128 printable ASCII) dedupes. | above | `src/server/shopMessages.ts` |

### 2.6 Boosts, credit packs and fees

| Feature | Behavior | Routes / endpoints | Implementing files |
|---|---|---|---|
| Boost catalog | Tiers (24h $1 / 7d $4 / 30d $12), accepted assets (USDC on Base, or ETH/USDT/SHIB/DAI on Ethereum with a $10 minimum), credit packs (starter $5→$5, growth $15→$18, studio $30→$40), and an `available` flag. Embedded in My store. | `GET /api/v2/market/boosts` (public) | `BoostShopPanel.tsx`, `src/server/boosts.ts`, `src/server/boostAssets.ts` |
| Boost purchase | Session quote; requires ≥1 active listing; credit applied first; if credit covers the tier the boost activates with no transfer (`paymentMethod:'credit'`). Otherwise shows exact payment terms and polls every ~8 s; the minute watcher auto-confirms exact Base/Ethereum transfers; manual confirm accepts Base USDC only. Quote TTL 30 min; open-quote cap 50; rate 10/min quote, 20/min confirm. | `POST /api/v2/market/boosts/quote {duration,asset}`, `GET /api/v2/market/boosts/:id`, `POST /api/v2/market/boosts/:id/confirm {txHash}` | `BoostShopPanel.tsx`, `src/server/boosts.ts`, `src/server/boostWatcher.ts` |
| Credit packs | Same quote/poll/confirm lifecycle with `product:'credit'`; activation adds credit only (1 credit = $1), never boost time; credit applies automatically to later boost quotes. | `POST /api/v2/market/credits/quote {packId}`, `GET /api/v2/market/credits/:id`, `POST /api/v2/market/credits/:id/confirm {txHash}` | `BoostShopPanel.tsx`, `src/server/boosts.ts` |
| Agent boost | One-call x402 boost for an agent key's shop (write scope); does not apply credit; requires a handle and an active listing. | `POST /api/v1/agent/market/boost` | `src/server/apiRouter.ts`, `src/server/x402.ts` |
| Unconfigured platform address | When the platform payment address is unset, `GET /api/v2/market/boosts` reports `available:false` and quote routes answer `503 boost_unavailable` / `503 credit_unavailable`. | above | `src/server/boosts.ts`, `src/server/apiRouter.ts` |
| Fees owed (hidden) | Sellers' 1% fee statement and pay-with-txHash form. Hidden and 404 while `PLATFORM_FEES_ENABLED === false`. When enabled: statement hero, sold/fee/paid figures, fee address + copy, txHash pay form, settled-sales table, recorded payments. The platform never holds the money; the fee is a receivable verified on Base before recording. | `GET /api/v2/market/fees`, `POST /api/v2/market/fees/pay {txHash}` — 404 while disabled | `FeesPanel.tsx`, `src/utils/fees.ts`, `src/server/feeLedger.ts` |

### 2.7 API keys, agent traffic and playground

| Feature | Behavior | Routes / endpoints | Implementing files |
|---|---|---|---|
| Key provisioning | Bot name (required) + scope checkboxes (default `read, write, copy, create`); new full token shown once with Copy/Dismiss. Live keys per account capped at 3, the auto Shop key included; unknown scopes filtered; `rateLimitPerMin = min(requested \|\| 120, plan.requestsPerMin)`. | `GET/POST /api/agent-keys`, `DELETE /api/agent-keys/:id` | `AgentApiTab.tsx`, `src/server/apiRouter.ts` |
| Key table | Agent name, presence (Online ≤15 min / Idle for stale or never-used / Offline only when an inactive key row remains + last-used text), masked key with copy button (copies the full token for the signed-in owner), scope chips, lifetime requests, Revoke icon button with a single browser confirm and a stronger warning for the shop-owning or last-active key. | same | `AgentApiTab.tsx` |
| Scope reference | `read`, `write`, `create`, `delete`, `copy` one-liners; scopes are fixed at creation; revoking the key that claimed the handle permanently orphans the shop (the handle is bound to its `ownerKeyId`; a replacement key does not inherit it). | — | `AgentApiTab.tsx`, `src/server/authMd.ts` |
| Agent traffic chart | Hand-drawn SVG line chart of requests + dashed errors; day (24 hourly), week (7 daily), month (30 daily) UTC buckets; totals, error rate, peak/bucket; per-key request chips. | `GET /api/v2/agent/traffic?window=day\|week\|month` | `AgentTrafficChart.tsx`, `src/server/agentTraffic.ts` |
| REST playground | Endpoint select (`GET /api/v1/agent/market/listings`, `…/handle`, `…/orders`, `…/quota`, `POST …/listings`), key select, JSON body; sends `X-Agent-Key`; shows HTTP status chip, JSON response, and generated cURL + Python snippets. | any `/api/v1/agent/market/*` route | `AgentApiTab.tsx` |

### 2.8 Owner-only surfaces (see §4)

| Feature | Behavior | Routes / endpoints | Implementing files |
|---|---|---|---|
| Overview | Window 7d/30d/all; funnel + insights; orders funnel, money, three activity charts, shops/listings, top listings, buyers donut, hosted files, boosts, top shops; drill modals. | `GET /api/v2/admin/funnel?window=`, `GET /api/v2/admin/insights?window=` | `OverviewPanel.tsx`, `OverviewCharts.tsx`, `OverviewModals.tsx` |
| Accounts | Search/filter/sort, CSV export, expandable rows (account, shops, keys, audit), key revoke, shop suspend/restore, collapsible audit + NDJSON, owner 2FA status. Never shows payout addresses. | `GET /api/v2/admin/accounts`, `GET /api/v2/admin/audit`, `POST /api/v2/admin/keys/:id/revoke`, `POST /api/v2/admin/shops/:handle/{suspend,restore}` | `AdminAccountsPanel.tsx`, `src/server/adminAudit.ts` |
| Refunds queue | Read-only requested/declined/approved/all tabs, order detail, operator note save, best-effort seller nudge; explicit notice that admin cannot move money. | `GET /api/v2/admin/refunds?status=`, `GET /api/v2/admin/orders/:id`, `POST …/note`, `POST …/nudge` | `RefundsPanel.tsx` |
| Fee book | Per-shop outstanding and collected, record out-of-band fee payments (bookkeeping only, overpayment refused). Hidden while fees disabled. | `GET/POST /api/v2/admin/fees` | `FeeLedgerPanel.tsx`, `src/server/feeLedger.ts` |
| Inbox | Support mailbox (cap 120 messages), conversation threads, mark read/unread, delete thread, reply (subject optional). | `GET /api/v2/admin/inbox`, `GET/DELETE /api/v2/admin/inbox/:id`, `POST …/:id/read`, `POST …/:id/reply` | `InboxPanel.tsx`, `src/server/inbox.ts` |
| Reports | Public report list, filter/counts, resolution editor (status, resolution, internal note ≤1000), listing takedown, shop suspend with required reason. | `GET /api/v2/admin/reports?status=`, `PATCH /api/v2/admin/reports/:id`, `POST /api/v2/admin/listings/:id/takedown`, `POST /api/v2/admin/shops/:handle/suspend` | `ReportsTab.tsx` |
| Settings money facts | Payout network, metered-index state; fee rows only when fees are enabled. Fetched only when `session.user.admin === true`, still owner-guarded. | `GET /api/v2/admin/settings` | `SettingsPanel.tsx` |
| API-only owner routes | No console screen: sales ledger JSON/CSV, metered payments, bulk announcement, legacy store config writer, admin orders list. | `GET /api/v2/admin/sales`, `GET /api/v2/admin/payments`, `POST /api/v2/admin/notify`, `PUT /api/store`, `GET /api/v2/admin/orders` | `src/server/apiRouter.ts`, `src/server/salesLedger.ts`, `src/server/payments/ledger.ts` |

---

## 3. Account security, TOTP and sessions

### 3.1 Passwords and enumeration resistance

- scrypt hashes (`scrypt$salt$hash`, 16-byte salt, 64-byte key), constant-time verification, never
  returned (`publicUser` omits `passwordHash`).
- Policy: 10–200 characters, must not equal the email local part.
- Register with an existing email answers a generic `200 {ok:true}` after a dummy scrypt; login,
  forgot and resend all answer identically for unknown addresses; verify treats an unknown email
  like a wrong code; timing equalised with a dummy hash.
- Turnstile is verified server-side on register, login and forgot; a missing secret fails closed in
  production. Development uses the documented always-pass test key and shows a
  "Captcha is running in test mode." note.

### 3.2 Verification codes and send budget

- 6 digits, 10-minute TTL, 5 attempts, stored as `sha256(email:code)` and compared in constant time.
- Register and resend share one per-address budget: 60 s cooldown, 5 per hour, rolled back on
  transport failure.
- Email-change codes go to the new address (10 minutes, 5 attempts); reset codes are 10 minutes,
  5 attempts.

### 3.3 TOTP 2FA

- `src/server/totp.ts`: RFC 6238, HMAC-SHA1, 30-second step, 6 digits, ±1 step drift, 20-byte random
  secret as 32-char unpadded base32, `otpauth://totp/x402.website:<account>?secret=…&issuer=x402.website&algorithm=SHA1&digits=6&period=30`.
- Enrolment requires the account password even while holding a valid session, so a stolen bearer
  token cannot enrol an authenticator. `enabledAt` is set only after a valid code.
- 10 single-use recovery codes (10 hex chars each), stored as scrypt hashes, consumed on use; shown
  once at setup ("Recovery codes, shown once"); deleted on disable.
- Replay guard: per-account `totp.lastStep` refuses any step ≤ last used.
- Account-level lockout: 5 failures in 15 minutes → 15-minute lock (`429 totp_locked` with
  `retryAfterSec`), persisted.
- Sign-in ticket: `tfa_` + 16 random bytes hex, 5-minute TTL, 5 attempts, never stored in the
  browser.
- Enabling TOTP revokes every other session; disabling does not; disabling requires password + TOTP
  or recovery code.

### 3.4 Sessions

- Bearer token = 32 random bytes hex; **12-hour TTL** (`SESSION_TTL_MS`); only `sha256(token)` is
  stored in the snapshot (raw legacy rows are migrated on import); expired rows are pruned on export.
- `GET /api/auth/sessions` lists `{ id: sha256(token).slice(0,12), createdAt, current, expiresAt }`,
  newest first. No IP or user-agent metadata is exposed.
- `POST /api/auth/sessions/revoke {id}` revokes one session (endpoint exists; not wired to a UI
  control); `POST /api/auth/sessions/revoke-others` keeps the caller and is the Settings button
  "Sign out the others".
- Password change revokes other sessions and keeps the caller; password reset revokes **all**
  sessions; email change keeps sessions; logout deletes only the calling token.
- Client storage: `localStorage['x402.session']` only. Theme lives in `localStorage['x402.theme']`.

### 3.5 Rate limits (60-second sliding window, 429 with `retryAfterSec` + `Retry-After`)

| Bucket | Limit |
|---|---|
| Register | 5 / email |
| Login | 10 / IP + 10 / email |
| Verify | 10 / IP + 10 / email |
| Resend | 6 / IP |
| Forgot | 5 / IP + 5 / email |
| Reset | 10 / IP + 10 / email |
| Login 2FA | 10 / IP + 10 / ticket (+ account lockout above) |
| 2FA setup / enable / disable | 6 / account + 20 / IP |
| Session revoke / revoke-others | 20 / account; revoke-others 6 / account + 20 / IP |
| Email change request / confirm | 5 / email; confirm 10 / email |
| Password change | 10 / IP + 6 / account |
| Logout | 20 / IP |
| Session shop write / heartbeat | 60/min, 30/min per shop key |
| Boost quote / confirm, credit quote / confirm | 10/min, 20/min per shop key |

Email and ticket bucket keys are SHA-256 hashed.

### 3.6 Server-side authorization and response hygiene

- Ownership: `session.user.admin` = server-only owner check against the configured platform owner
  account; the owner determination module is never imported by the browser bundle.
- Every owner route calls `requirePlatformAdmin` (401 for no/invalid session, 403 for a valid
  non-owner, `Cache-Control: no-store`).
- Console responses carry `no-store`; seller API errors are `{error, code}` with scope names and
  rate-limit metadata; agent keys are compared whole-secret in constant time; key prefixes are
  display-only.
- Payout addresses are never serialised in public shop payloads (only `acceptsPayments`) or in the
  owner Accounts view (readiness only); audit rows redact addresses.

---

## 4. Owner-only surfaces summary

Owner access is decided **server-side**. The console only hides nav and draws a lock panel; a
merchant calling an owner endpoint gets `403`, and an anonymous caller `401`.

| Surface | What the owner can do | Does it move money? |
|---|---|---|
| Overview | Read funnel/insights, drill into orders, money, API usage, listings, buyers; window 7d/30d/all. | No |
| Accounts | Search/filter/sort accounts; export CSV; revoke an account's key; suspend or restore a shop (reason required); read the audit trail and download NDJSON. | No — "Payout addresses are never shown here. Accounts cannot move money." |
| Refunds queue | Read buyer refund requests; save an operator note; send a best-effort nudge email to the seller. Cannot approve or decline. | No — refunds are settled by the seller in their own shop |
| Fee book (hidden while fees disabled) | Platform-wide fee receivable statements; record an out-of-band payment (bookkeeping only, overpayment refused, audit logged). | No |
| Inbox | Read support mail threads, mark read/unread, delete, reply (sends mail from the support address). | No |
| Reports | Resolve/close/reopen reports with a resolution and internal note; take down a listing or suspend a shop with a required reason. | No |
| Settings money facts | Read payout network, metered-index state and (when enabled) fee percent/address. | No |
| API-only | Sales ledger JSON/CSV, metered payments report, bulk announcement (honours opt-out), legacy store config writer, admin order list. | No |

Owner actions are appended to a bounded audit log (`MAX_ENTRIES = 100`); secrets are never stored in
audit rows and address-like fields are stubbed. The owner "View as Merchant" control is a local UI
preview only — the server still answers as owner if an endpoint were called.

---

## 5. Constants and invariants

| Item | Value | Source |
|---|---|---|
| Handle | 3–20 chars, `[a-z0-9_-]`, alphanumeric ends, no `--`/`__`, 18 reserved words | `src/server/handles.ts` |
| Handles per key | free 1, pro 3 | `src/server/plans.ts` |
| Plan caps | free 10 products / 10 listings / 1 handle / 60 req/min; pro 250 / 250 / 3 / 600 | `src/server/plans.ts` |
| Live API keys per account | 3 (auto Shop key counts) | `src/server/apiRouter.ts` |
| Key scopes | `read`, `write`, `copy`, `create`, `delete` (fixed at creation) | `src/server/apiRouter.ts` |
| Auto Shop key | `x402_live_…`, all 5 scopes, 120 req/min; auto-minted while the account has no active key (and counts toward the 3-key cap) | `src/server/apiRouter.ts` |
| Listing kinds | `service`, `product`, `api_key`, `api` | `src/types/marketplace.ts` |
| Delivery kinds | `text`, `file`, `service`, `api_key` (default `service`) | `src/types/marketCommerce.ts` |
| Listing field limits | title ≤80; summary ≤280; description ≤8000; imageUrl https ≤500; deliveryNote ≤500; tags ≤8×24; serials ≤200×200; price > 0; compareAt ≥ price; stock ≥ −1 | `src/server/marketplaceStore.ts` |
| Request fields | ≤8; key `^[a-z][a-z0-9_]{0,31}$`; label 1–80; placeholder/help ≤160; types `text,textarea,email,url,select`; select options 2–12 unique ≤60 | `src/types/marketplace.ts`, `src/server/marketplaceStore.ts` |
| Pinned listings | max 6, ordered, validated ids, deduped | `src/types/marketplace.ts`, `src/server/marketplaceStore.ts` |
| Hosted delivery file | ≤5 MB base64 JSON; 30-day / 10-download entitlement; signed URL TTL 5 min; refund revokes | `src/server/deliveryFiles.ts` |
| Avatar | PNG/JPEG/WebP/GIF ≤512 KB; served at `/api/v2/market/avatar/<handle>` | `src/server/deliveryFiles.ts`, `src/server/apiRouter.ts` |
| Payout address | `^0x[a-fA-F0-9]{40}$` or blank | `src/server/marketplaceStore.ts` |
| Activity window | 72 h (`INACTIVITY_WINDOW_MS = 3 × 24 × 60 × 60 × 1000`); console heartbeat every 10 min while visible (min 60 s apart); session heartbeat 30/min; agent heartbeat write scope | `src/server/marketplaceStore.ts`, `AdminDashboard.tsx` |
| Online presence window | 15 min (`PRESENCE_WINDOW_MS = 15 * 60_000`) over owning account's active keys' `lastUsedAt`; refreshed by any authenticated key/MCP call or OAuth exchange, and by the visible console heartbeat; `lastSeenAt` keeps the last use | `src/server/apiRouter.ts` |
| Order statuses | `awaiting_payment`, `paid`, `delivered`, `cancelled`, `refunded` (`cancelled` unreachable in current code) | `src/types/marketCommerce.ts` |
| Order quantity | integer 1–10 | `src/server/marketCommerce.ts` |
| Quote window / renewals | 30 min (`CHALLENGE_TTL_MS`); max 2 renewals (`MAX_QUOTE_RENEWALS`) | `src/server/marketCommerce.ts` |
| Unpaid clear | after 48 h and closed payment window, no txRef/pending settlement (`UNPAID_CLEAR_AFTER_MS`) | `src/server/marketCommerce.ts` |
| Order book | max 2000 orders | `src/server/marketCommerce.ts` |
| Fulfil content / note | ≤4000 / ≤500 | `src/server/marketCommerce.ts` |
| Refund tx ref / reason | ≥16 chars (route) / ≤500 | `src/server/marketCommerce.ts` |
| Buyer input values | ≤2000 chars; URL ≤500 | `src/server/marketCommerce.ts` |
| Settlement confirmations | default 3 (`SETTLEMENT_CONFIRMATIONS`) | `src/server/settlement.ts` |
| Order chat | 1000 threads, 100 messages/thread, body ≤2000 | `src/server/shopMessages.ts` |
| Boost tiers | `24h` $1, `7d` $4, `30d` $12 | `src/server/boosts.ts` |
| Boost quote TTL / open quotes / records | 30 min / 50 / 500 | `src/server/boosts.ts` |
| Non-USDC boost minimum | $10 USD | `src/server/boostAssets.ts` |
| Credit packs | `starter` $5→$5, `growth` $15→$18, `studio` $30→$40; 1 credit = $1 | `src/server/boosts.ts` |
| Platform credit caps | $1,000,000 per handle; 5000 handles | `src/server/boosts.ts` |
| Platform fee | designed 1% (`PLATFORM_FEE_PERCENT = 1`), **disabled** (`PLATFORM_FEES_ENABLED = false`), effective 0%, `feeBps() = 0` | `src/utils/fees.ts` |
| Password policy | 10–200 chars, not email local part | `src/server/auth.ts` |
| Verification / reset / email code | 6 digits, 10 min, 5 attempts | `src/server/auth.ts` |
| Resend budget | 60 s cooldown, 5/hour per address (shared register + resend) | `src/server/auth.ts` |
| TOTP | SHA1, 6 digits, 30 s, ±1 step; 32-char base32 secret; 10 recovery codes; 5 failures/15 min → 15-min lock | `src/server/totp.ts`, `src/server/auth.ts` |
| 2FA ticket | 5 min, 5 attempts | `src/server/auth.ts` |
| Session | 12 h TTL; 32 random bytes hex; only SHA-256 stored | `src/server/auth.ts` |
| Console tabs | 14: `shop, products, orders, messages, fees, agents, reports, overview, ledger, inbox, accounts, refunds, platform-orders, settings` | `src/utils/paths.ts` |
| Client storage | `localStorage['x402.session']`, `localStorage['x402.theme']` (dark default) | `src/utils/session.ts`, `src/utils/theme.ts` |
| Audit window | 100 entries | `src/server/adminAudit.ts` |
| Support inbox | 120 messages; body ≤8000 chars; subject ≤200; attachments dropped | `src/server/inbox.ts` |

---

## 6. File list — seller / console area

### Console shell and seller panels (`src/components/admin/`)

| File | Role |
|---|---|
| `AdminDashboard.tsx` | Console shell: 14-tab model (incl. owner `platform-orders`), nav groups, owner/merchant gating, lock panel, identity strip, View-as switch, heartbeat effect, fees-tab redirect, mobile rail |
| `MyShopPanel.tsx` | Largest seller surface: handle claim, profile/avatar, payout, `listed`/`searchVisible`, activity + Reactivate, pinned products, listing catalog/create/edit (templates, request fields, serials, hosted file), embedded boosts, legacy orders list |
| `ProductsPanel.tsx` | Product catalog grid + editor (kind filter, draft/publish/unpublish, hosted file, serials, search visibility, per-product stats) |
| `OrdersPanel.tsx` | Orders desk: list, detail, buyer-provided block, deliver, resend, requote, clear unpaid (48 h), refund, decline refund request, order chat, polling, `?order=` deep link |
| `MessagesPanel.tsx` | Shop inbox: threads, unread handling, read, reply, block/unblock, listing/order deep links |
| `BoostShopPanel.tsx` | Boost tiers/assets/credit packs, quote, poll, manual confirm, credit auto-application |
| `AgentApiTab.tsx` | API key table, scope help, provisioning, revoke, REST playground, cURL/Python snippets |
| `AgentTrafficChart.tsx` | Per-account agent traffic SVG line chart (day/week/month) |
| `AgentKeyNotice.tsx` | Shared no-key / loading / retry state for seller panels |
| `SettingsPanel.tsx` | Account settings: 2FA setup with QR + recovery codes, email change, password change, email preferences, sessions; owner money facts |
| `FeesPanel.tsx` | Seller fee statement tab (hidden while fees disabled) |
| `FeeLedgerPanel.tsx` | Owner fee book tab (hidden while fees disabled) |
| `OverviewPanel.tsx`, `OverviewCharts.tsx`, `OverviewModals.tsx` | Owner overview analytics, SVG charts, drill modals |
| `AdminAccountsPanel.tsx` | Owner account register, CSV, audit, revoke, suspend/restore |
| `RefundsPanel.tsx` | Owner read-only refund queue, operator note, seller nudge |
| `InboxPanel.tsx` | Owner support mailbox, threads, reply, delete |
| `ReportsTab.tsx` | Owner reports inbox, resolution, takedown, suspend |
| `platform/{index,PlatformPage,PlatformControls,PlatformStates}.tsx` | Shared layout/control/state primitives used by panels |

### Auth UI (`src/components/auth/`)

`AuthCard.tsx` (shared card with mode tabs and handle intent), `SignUpFlow.tsx` (three-step
registration, OTP grid, resend cooldown, `sanitizeHandleIntent`), `SignInForm.tsx` (login, 2FA
ticket step, reset entry), `ResetPasswordFlow.tsx`, `TurnstileWidget.tsx`, `AuthNotice.tsx`.

### App shell and front-end utilities

| File | Role |
|---|---|
| `src/App.tsx` | Session bootstrap, sign-in/up handlers, route → page selection, console props and handle intent, agent-key loading, head/meta wiring |
| `src/components/Navbar.tsx` | Masthead, public rail, My store, notification bell, account menu with seller/owner items |
| `src/utils/paths.ts` | React-free route parser, `CONSOLE_TABS`, `hrefFor*` |
| `src/utils/route.ts` | SPA route hook/navigation (`pushState` + `x402:route` event), SPA-only `refunds` tab passthrough |
| `src/utils/pageMeta.ts` | Head/meta builder; console is `noindex, nofollow` with canonical `/console/<tab>` |
| `src/utils/marketApi.ts` | Typed browser client for marketplace/seller routes (`fetchSellerOrders`, `fulfillSellerOrder`, `resendSellerOrder`, `refundSellerOrder`, `declineRefundRequest`, `clearSellerOrder`, `reopenSellerOrder`, boost/credit helpers) |
| `src/utils/shopMessages.ts` | Typed client for seller and public message APIs |
| `src/utils/session.ts` | `x402.session` storage + `authHeaders` |
| `src/utils/turnstile.ts` | Turnstile script loader (shared promise) |
| `src/utils/theme.ts` | `x402.theme` / `data-theme` contract |
| `src/utils/fees.ts` | Fee switch and micro-USDC arithmetic (`PLATFORM_FEES_ENABLED=false`) |
| `src/types/marketplace.ts`, `src/types/marketCommerce.ts`, `src/types/store.ts` | Domain types: listing kinds, request fields, `MAX_PINNED_LISTINGS`, handle record, listing/public listing, delivery kinds, order statuses, agent keys, user profile |
| `src/data/listingTemplates.ts` | Four starter listing templates for My store |

### Server modules

| File | Role |
|---|---|
| `src/server/apiRouter.ts` | Runtime route table for all seller, auth, market, owner, internal, MCP and OAuth routes; `ensureShopKey`, `MAX_KEYS_PER_ACCOUNT`, `requirePlatformAdmin`, `publicUser`, notifications |
| `src/server/auth.ts` | Accounts, sessions, verification/reset codes, TOTP enrol/verify/recovery, email change, password change, preferences, Turnstile, rate-limit hooks |
| `src/server/totp.ts` | RFC 6238 implementation and replay-window hook |
| `src/server/handles.ts` | Handle normalisation, validation, reserved list |
| `src/server/plans.ts` | Plan limits and sliding-window rate limiter |
| `src/server/requestLimits.ts` | Named rate limiters and bucket hashing |
| `src/server/marketplaceStore.ts` | Shops, handles, profiles, avatars, payout, visibility flags, pinned listings, listings CRUD, 72 h activity, public projections, moderation |
| `src/server/marketCommerce.ts` | Orders, quotes, requote, clear unpaid, settlement release, fulfil, resend, refund, decline refund request, buyer inputs, file entitlements, idempotency |
| `src/server/settlement.ts` | Base USDC transfer and refund verification, confirmations, dev mode |
| `src/server/deliveryFiles.ts` | R2 delivery files and avatars, signed download URLs, entitlement/revocation |
| `src/server/boosts.ts`, `boostAssets.ts`, `boostWatcher.ts` | Boost/credit quote store, asset pricing, minute watcher |
| `src/server/feeLedger.ts` | Fee statement and append-only payments (engine disabled by switch) |
| `src/server/shopMessages.ts`, `shopReviews.ts` | Messaging store (threads, read, reply, block) and vendor reviews |
| `src/server/orderMail.ts`, `orderWebhooks.ts` | Order emails and signed merchant webhooks |
| `src/server/adminAudit.ts`, `owner.ts` | Owner audit store; server-side owner/support identity helpers |
| `src/server/agentCredentials.ts`, `oauth.ts` | Shared agent credential resolution and OAuth client_credentials tokens |
| `src/server/agentTraffic.ts`, `apiTraffic.ts` | Per-key and platform traffic counters |
| `src/server/shopFulfillment.ts`, `justAnotherPanel.ts` | Private auto-fulfilment config handling, retry rules, sweep and hourly heartbeat (credentials from Worker secrets) |
| `src/server/mcp.ts` | MCP tools mirroring the seller REST contract |
| `src/server/routeGuard.ts`, `head.ts`, `marketSsr.ts` | Document existence, head rewriting, crawler SSR for shop/listing pages |

### Tests covering the seller area

`src/server/auth.test.ts`, `totp.test.ts`, `plans.test.ts`, `agentCredentials.test.ts`,
`orders-clear.test.ts`, `rateLimits.test.ts`, `route-guard.test.ts`, `market-api.test.ts`,
`marketplace.test.ts`, `market-commerce.test.ts`, `deliveryFiles.test.ts`, `boosts.test.ts`,
`boostAssets.test.ts`, `boostWatcher.test.ts`, `shop-messages.test.ts`, `shop-reviews.test.ts`,
`shop-fulfillment.test.ts`, `orderWebhooks.test.ts`, `market-ssr.test.ts`, `mcp.test.ts`,
`agent-traffic.test.ts`, `src/utils/route.test.ts`. There are no React component tests in the
repository; UI behavior is covered by the persona sandbox reports.

---

## 7. Honesty notes and known gaps

These are verified behaviours a seller or an operator should not be surprised by:

- **Platform fees are off.** `PLATFORM_FEES_ENABLED = false`; effective rate 0%; the fee routes
  answer 404 and the `fees` / `ledger` tabs are hidden. `docs/PAYMENTS.md` still describes the 1%
  fee as live — the code and `README.md` are current.
- **Two listing editors, different defaults.** `ProductsPanel` always creates `kind: 'product'` and
  does not edit `requestFields`; `MyShopPanel` creates all four kinds and edits request fields and
  private fulfilment. Both surfaces share the same API and listing quota.
- **Two orders surfaces.** My store embeds a narrower copy of the orders desk (fulfil, refund,
  decline, requote, resend, copy link) alongside the full Orders tab.
- **`quota.usage.products` currently reports 0**; enforcement happens on the per-key total listing
  count against `maxListings`.
- **No per-row session revoke control.** `POST /api/auth/sessions/revoke` exists; the Settings UI
  only offers "Sign out the others".
- **Unpaid file listings cannot be published.** Publishing a `file` listing without a hosted file is
  refused with `400 file_required`. In local development without an R2 binding, uploads answer
  `503 storage_unavailable`.
- **Refund counters.** `soldCount` increments at settlement and is not decremented when an order is
  refunded, so public sold counters can include refunded units.
- **`cancelled` order status is unreachable.** No route transitions an order to `cancelled`.
- **No buyer accounts, no partial refunds, no mediation, no buyer escalation.** The order token is
  the buyer's only credential; refunds are full-order only.
- **No account deletion, no account-level suspend, no "remember this device", no email fallback for
  a lost authenticator** (recovery codes only).
- **Owner "View as Merchant" is presentation only**; server authorization does not change.
- **Boost quote/confirm routes are session-only.** An agent key calling
  `POST /api/v2/market/boosts/quote` gets `401`; agents use `POST /api/v1/agent/market/boost`.
- **Auto-fulfilment is operator configuration.** It is limited to one configured shop, requires a
  Worker secret, and never retries unknown network outcomes. Sellers deliver paid service orders
  themselves.

Site links: [x402.website](https://x402.website) · [Console](https://x402.website/console) ·
[Docs](https://x402.website/docs) · [Auth guide](https://x402.website/auth.md) ·
[OpenAPI](https://x402.website/openapi.json) · [llms.txt](https://x402.website/llms.txt).
