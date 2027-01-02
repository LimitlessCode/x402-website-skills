# x402 Payments & Fulfilment — Payment Reference

Exhaustive reference for money, settlement, quotes, orders, refunds, fees,
ledgers, boosts, credits, hosted delivery files, serial keys, automatic
fulfilment, notifications, mail and outbound safety on **x402.website**
(`https://x402.website`).

- **Scope:** `src/server/`, `src/utils/fees.ts`, `src/types/`, `worker/index.ts`
  and configuration files of the x402.engine repository.
- **Inspected snapshot:** `d8790be` plus the seller presence/heartbeat fixes (atlas base `fb98726`)
  (2026-12-31), `SNAPSHOT_VERSION = 19`.
- **Authority:** source code wins over shipped docs; known drift is listed in
  §9.
- **Secrets:** only variable **names** are listed here. No values, API keys,
  personal emails, private wallet addresses or vendor credentials appear in this
  document.

---

## 1. Feature matrix

| # | Feature | Core modules | Routes / entry points | Store / output | Status / notes |
| --- | --- | --- | --- | --- | --- |
| 2.1 | Direct Base USDC settlement | `settlement.ts` | confirm, purchase, refund, boost/credit confirm, fee pay | Orders (`settlement`), `payments` ledger | Active. USDC on Base only; confirmations default 3. |
| 2.1 | Refund transfer verification | `settlement.ts` `verifyUsdcRefundTransfer` | `POST /api/v1/agent/market/orders/:id/refund`, MCP `refund_order` | Order `refund` | Active. Requires verified buyer payer; production refuses empty from/to. |
| 2.2 | EIP-3009 gasless path | `x402.ts`, `apiRouter.ts` | checkout (accepts), confirm, purchase, `/api`, agent boost | Orders `pendingSettlement`, ledger rows | Active when `X402_FACILITATOR_URL` is configured; onchain only otherwise. |
| 2.3 | x402 v2 wire protocol | `x402.ts` | all x402 rails | Headers + 402/200 bodies | Active. `x402Version: 2`, `eip155:8453`, micro-USDC. |
| 2.3 | Offer-receipt extension (ES256 JWS) | `offerReceipt.ts` | all x402 rails | `extensions['offer-receipt']`, DID doc | Optional; disabled without `X402_OFFER_RECEIPT_JWS_KEY`. |
| 2.3 | Payment-identifier extension | `paymentIdentifier.ts` | `GET /api` only | Module-memory cache | Optional; opt-in on `/api`; 1 h TTL, 1000 entries. |
| 2.4 | Order quotes, expiry, requote | `marketCommerce.ts` | checkout, requote, clear | Order rows | Active. TTL 30 min; 2 renewals; clear after 48 h. |
| 2.4 | Idempotency-Key | `marketCommerce.ts`, `apiRouter.ts`, `mcp.ts` | checkout, agent purchase, messages | Order fields, thread fields | Active. 16–128 printable ASCII; fingerprint-bound. |
| 2.4 | Replay protection | `marketCommerce.ts`, `payments/ledger.ts`, `boosts.ts` | confirm, purchase, `/api`, boost | In-memory sets, SQLite UNIQUE, boost hash check | Active. One transfer buys one thing. |
| 2.4 | Buyer inputs (`requestFields`) | `marketCommerce.ts` | checkout, purchase | Frozen on order | Active. Up to 8 fields; values ≤ 2000, URLs ≤ 500. |
| 2.4 | Webhook config validation | `marketCommerce.ts` | checkout, purchase, MCP checkout | Order private fields | Active. URL + secret pair required. |
| 2.5 | Order lifecycle and release | `marketCommerce.ts` | settle path, `publicOrder` | Orders | Active. `service`→`paid`; `text`/`file`/`api_key`→`delivered`. |
| 2.5 | Seller fulfilment / resend | `marketCommerce.ts`, `apiRouter.ts`, `mcp.ts` | `/orders/:id/fulfill`, `/orders/:id/resend`, `fulfill_order` | Orders | Active. `paid`→`delivered`; content ≤ 4000, note ≤ 500. |
| 2.5 | Seller refunds | `marketCommerce.ts`, `apiRouter.ts`, `mcp.ts` | `/orders/:id/refund`, `refund_order` | Order `refund` | Active. Full-order only; no buyer/seller email. |
| 2.5 | Buyer refund requests | `marketCommerce.ts`, `apiRouter.ts` | `/order/:token/refund-request` | Order `refundRequest` | Active. Reason 5–500; emails seller; webhook once. |
| 2.5 | Seller decline refund request | `marketCommerce.ts`, `apiRouter.ts` | `/orders/:id/decline-refund-request` | Order `refundRequest` | Active. Emails buyer once; no webhook. |
| 2.5 | Reviews (purchase-gated) | `marketCommerce.ts`, `shopReviews.ts` | `/reviews`, `/shop/:handle/reviews` | Listing/shop reviews | Active. Listing requires delivered; shop requires paid/delivered; one per order token. |
| 2.6 | Platform fee engine | `utils/fees.ts` | internal only | Order stamped `feeBps`/`feeMicro`/`netMicro` | **Disabled** via `PLATFORM_FEES_ENABLED = false`; effective 0%, 1% constant kept. |
| 2.6 | Fee receivable ledger | `feeLedger.ts` | fee statement/ledger | `feePayments` snapshot section | Append-only evidence; no address/destination/tx; routes 404 while off. |
| 2.6 | Fee payment routes | `apiRouter.ts`, `mcp.ts` | `/market/fees`, `/market/fees/pay`, `/admin/fees` | Fee ledger | Implemented but 404 while off; MCP `my_fees` hidden. |
| 2.6 | Sales ledger / CSV | `salesLedger.ts` | `GET /api/v2/admin/sales` | Read-side projection | Active. `paid`/`delivered` with `settledAt` only; `verified` flag. |
| 2.7 | Metered `GET /api` ledger | `payments/ledger.ts` | `GET /api`, `GET /api/v2/admin/payments` | DO SQLite `payments` | Active. Unique `txHash`; never pruned; metered-only. |
| 2.8 | Boosts | `boosts.ts` | boosts public/console/agent | `boosts` snapshot section | Active. 24h $1, 7d $4, 30d $12; TTL 30 min; open cap 50. |
| 2.8 | Boost assets / pricing | `boostAssets.ts` | quote routes | Quote fields | Active. Base USDC primary; ETH/USDT/SHIB/DAI on Ethereum with $10 min. |
| 2.8 | Prepaid credit packs / credit | `boosts.ts` | credits quote/get/confirm | Quotes + `credits` ledger | Active. starter $5→$5, growth $15→$18, studio $30→$40; caps enforced. |
| 2.9 | Boost watcher cron | `boostWatcher.ts`, `worker/index.ts` | `POST /api/v2/internal/boost-watch` (cron `* * * * *`) | Cursors in boost snapshot | Active when `INTERNAL_ACTION_SECRET` set; skips without `X402_PAY_TO`. |
| 2.10 | Hosted delivery files | `deliveryFiles.ts`, `marketCommerce.ts` | `PUT/DELETE /api/v1/agent/market/listings/:id/file` | R2 `DELIVERY_FILES` | Active. ≤ 5 MB; 30-day / 10-download entitlement. |
| 2.10 | Signed download URLs | `deliveryFiles.ts` | `GET /order/:token/file`, `GET /download/:orderId` | 5-min HMAC URL | Active. HMAC keyed by order token; claims count before R2 read. |
| 2.10 | Serial keys | `marketCommerce.ts`, `marketplaceStore.ts` | checkout/settle | Listing `serials` | Active. Consumed once; never public; snapshot delivers once. |
| 2.11 | Automatic fulfilment (JAP / SocialFarmer) | `shopFulfillment.ts`, `justAnotherPanel.ts` | `afterOrderPaid`, `POST /api/v2/internal/shop-fulfillment` | `order.externalFulfillment` | Active for `provider: 'justanotherpanel'` and allowed handle only; key required. |
| 2.11 | Fulfilment heartbeat | `shopFulfillment.ts` | cron sweep | Shop activity | Active. Touches integrated handle hourly; keeps 72 h window alive. |
| 2.12 | Order emails | `orderMail.ts`, `apiRouter.ts`, `mcp.ts` | best-effort internal calls | Mailer | Active. Receipt, delivered, seller new-sale, seller refund-request, buyer decline. |
| 2.12 | Merchant webhooks | `orderWebhooks.ts`, `apiRouter.ts`, `mcp.ts` | best-effort internal calls | Merchant endpoint | Active. 4 events; HMAC-SHA256; one attempt; redirects refused. |
| 2.13 | Telegram analytics bot | `telegram.ts`, `apiRouter.ts` | `POST /api/telegram/webhook` | Rendered plain text | Active; owner-only; secret + private-chat gates. |
| 2.13 | Operator alerts | `ops.ts` | `notifyOperator` | Telegram or email | Active. Telegram if configured, else email, else none. |
| 2.14 | Mailer transports | `mailer.ts` | all mail callers | `EMAIL` binding / Cloudflare REST / console | Active; dev console; production fails closed. |
| 2.14 | Support inbox / threading | `inbox.ts`, `worker/index.ts` | Worker `email()`, `/api/v2/admin/inbox*` | `inbox` snapshot section | Active. 120 messages; 8000-char body; 200-char subject. |
| 2.14 | Announcements | `apiRouter.ts` | `POST /api/v2/admin/notify` | Outbound mail | Owner-only; skips opted-out accounts; sequential sends. |
| 2.15 | Shop messages / inbox threading | `shopMessages.ts` | public/agent message routes | `messages` snapshot section | Active. 1000 threads; 100 messages/thread; blocking; dedupe. |
| 2.16 | Outbound URL / SSRF safety | `safeOutbound.ts`, `marketCommerce.ts` | RPC, facilitator, JAP, webhooks, Telegram | Typed errors | Active. https public hosts only; no redirects; bounded size/time. |
| 2.17 | Config gates and defaults | `env.ts`, `fees.ts`, `x402.ts` | startup / routes | — | Active. `X402_PAY_TO` sole platform address; production never fakes. |

---

## 2. Routes and endpoints

Paths are relative to `https://x402.website`; router mount is `/api`.

### 2.1 Metered root

| Method | Path | Auth | Behavior |
| --- | --- | --- | --- |
| GET, HEAD | `/api` | x402 payment | Sells market-index JSON for **$0.02** (20,000 micro-USDC) to `X402_PAY_TO`. Rate 60/min/IP. Unpaid → 402 with `PAYMENT-REQUIRED` header + body (browser `Accept: text/html` without JSON gets HTML paywall). Paid → 200 with `PAYMENT-RESPONSE`. `payment-identifier` advertised opt-in. `settlement_pending` → 202 with `Retry-After: 5` and body `{ error, code: 'settlement_pending', txHash? }`. No `X402_PAY_TO` → 503 `payment_unverifiable` (no challenge). |
| GET | `/api/v1` | none | 308 redirect to `https://x402.website/api`. |

### 2.2 Public marketplace money and fulfilment routes

| Method | Path | Auth | Body / params | Behavior / errors |
| --- | --- | --- | --- | --- |
| POST | `/api/v2/market/checkout` | none (rate 20/min/IP) | `{ listingId, quantity? 1–10, email?, buyerKind? 'human'\|'agent', buyerInputs?, webhookUrl?, webhookSecret? }` + optional `Idempotency-Key` | 201 `{ status, order, [x402Version, resource, accepts] }` (x402 fields only when facilitator configured). 400 invalid; 404 listing; 409 `sold_out`, `listing_hidden`, `file_required`, `no_payout_address`, `shop_inactive`, `shop_suspended`, `idempotency_conflict`; 503 `capacity`. |
| POST | `/api/v2/market/order/:token/confirm` | order token; rate 20/min/IP + 10/min/token | `{ txRef? }` and/or `PAYMENT-SIGNATURE` / `X-PAYMENT` | No header and no `txRef` on awaiting order → 402 challenge with `PAYMENT-REQUIRED`. Onchain settles by tx hash; signed flow verifies/settles via facilitator then checks Base receipt. 202 `not_final` (`Retry-After: 5`); 402/409/503 refusals. 200 with `PAYMENT-RESPONSE`. Same-transfer replay idempotent; different hash 409. Expired challenge → 409 with fresh `PAYMENT-REQUIRED`. |
| POST | `/api/v2/market/order/:token/refund-request` | order token; rate 20/min/IP + 10/min/token | `{ reason }` 5–500 chars | Paid/delivered only. 201 new request; 200 existing open request (idempotent, silent); 409 awaiting/cancelled/refunded. New request emails seller + `order.refund_requested` once. |
| GET | `/api/v2/market/order/:token` | order token; rate 120/min/IP | `?since=<ISO or epoch ms>` | Public order including deliverable when released, `fileDelivery` (with short-lived `downloadUrl` while live), `refundRequest`, frozen `requestFields`/`buyerInputs`, thread digest. |
| GET | `/api/v2/market/order/:token/file` | order token; rate 120/min/IP | — | 302 to signed download path when live; 404 no order/file; 410 `revoked`/`expired`/`limit`. |
| GET | `/api/v2/market/download/:orderId` | signed query `exp`, `sig`; rate 120/min/IP | — | Verifies HMAC and claims one download before reading R2. 403 invalid signature, 404 missing, 410 `revoked`/`expired`/`limit`. Returns bytes with exact Content-Type, Content-Length, attachment disposition, `no-store`, `nosniff`, `Content-Security-Policy: default-src 'none'; sandbox`. |
| GET, POST | `/api/v2/market/order/:token/messages` | order token; GET 120/min/IP + per token; POST 10/min/IP + 10/min/token | POST `{ body }` 1–2000, optional `clientMessageId` / `Idempotency-Key` | GET thread or `null`; POST creates/reuses order thread, returns 201 `{ status, thread }`, notifies seller best-effort unless deduped. |
| POST | `/api/v2/market/shop/:handle/messages` | none; 10/min/IP + 30/min/shop | `{ name?, email?, body 1–2000, listingId? }`, idempotency | 201 `{ status, thread }`; listing must belong to shop; emails seller best-effort. |
| GET, POST | `/api/v2/market/messages/:token` | thread token; GET public, POST 10/min/IP + 10/min/thread | POST `{ body }` | Public thread read; append message; blocked thread refuses. |
| POST | `/api/v2/market/messages/:token/block` | thread token; 10/min/IP | `{ blocked?: boolean }` default true | Sender block/unblock; only blocker can unblock; 409 conflicts. |
| POST | `/api/v2/market/reviews` | none; 10/min/IP + 3/min/order token | `{ listingId, rating 1–5, body? ≤1000, author? ≤60, orderToken }` | Requires **delivered** order for that listing; 403 `unpaid`; 409 duplicate; 201 review (token hidden). |
| POST | `/api/v2/market/shop/:handle/reviews` | none; 10/min/IP + 3/min/order token | `{ rating, orderToken, body?, author? }` | Requires paid or delivered order from that shop; one per order token; 2000 global cap, oldest trimmed. |
| POST | `/api/v2/market/reports` | none; 5/min/IP | `{ target, reason, details 20–2000, handle?/listingId?/url?, reporterEmail? }` | 201 report; emails operator best-effort; queue capped at 200. |
| GET | `/api/v2/market/boosts` | none | — | `{ available, tiers, assets, creditPacks }`; `available` is whether `X402_PAY_TO` is set. |
| GET | `/api/v2/market/shop/:handle/reviews` | none | — | Shop review summary + reviews (no order tokens). |

### 2.3 Keyed agent routes (`/api/v1/agent/*`)

Requires an agent credential (`X-Agent-Key`, `X-API-Key`, or Bearer; raw key or
OAuth `client_credentials` token). Missing/expired 401; insufficient scope 403;
rate 429 with `X-RateLimit-*` / `Retry-After`.

| Method | Path | Scope | Body / params | Behavior |
| --- | --- | --- | --- | --- |
| POST | `/api/v1/agent/market/purchase` | create | `{ listingId, quantity? 1–10, buyerInputs?, orderToken?, nonce? }`; headers `PAYMENT-SIGNATURE`/`X-PAYMENT` or legacy `x402-payment`; optional `Idempotency-Key` | No proof → creates/replays unpaid agent order, returns 402 with `PAYMENT-REQUIRED` + `order`, `legacy`, optional `requestFields`. Proof → resolves open order by idempotency key/token/nonce, settles, returns 201 with `PAYMENT-RESPONSE` (or 200 no-proof replay of settled order). 202 `not_final`; 409 conflicts; 402 `payment_required`/reused; 503 capacity/payment_unverifiable. |
| GET | `/api/v1/agent/market/purchases` | read | — | Calling key's own orders (`buyerKeyId`), newest first, `publicOrder`. |
| GET | `/api/v1/agent/market/orders` | read | — | Seller orders for the key's handle, `includeBuyerEmail`, `clearableAt`, `clearable`. |
| POST | `/api/v1/agent/market/orders/:id/resend` | write | — | Own-shop order; 409 if no deliverable yet; returns `{ status, order, deliverable }`. |
| POST | `/api/v1/agent/market/orders/:id/fulfill` | write | `{ content ≤4000, note? ≤500 }` | Own-shop paid → delivered; sends delivery email + `order.delivered` webhook; 201 (also on already delivered). |
| POST | `/api/v1/agent/market/orders/:id/refund` | write | `{ txHash, reason? ≤500 }` | Own-shop paid/delivered; validates tx ref ≥16; verifies Base USDC refund transfer from shop payout address to verified buyer payer for order amount; `not_final` → 409, invalid → 400; already refunded returns row; fires `order.refunded` once; marks open/declined refund request approved; revokes file entitlement. |
| POST | `/api/v1/agent/market/orders/:id/decline-refund-request` | write | `{ note? \| reason? }` ≤500 | Declines open refund request; emails buyer once; no webhook. |
| POST | `/api/v1/agent/market/orders/:id/requote` | write | — | Same order, fresh nonce, fresh 30 min; max 2 renewals; re-checks stock/serials. |
| POST | `/api/v1/agent/market/orders/:id/clear` | write | — | Clears unpaid quote only when ≥48 h old and window closed; deletes abandoned row. |
| GET, POST | `/api/v1/agent/market/orders/:id/messages` | read / write | POST `{ body }`, optional idempotency | Seller (marks read) or keyed buyer; creates thread if needed; 201. |
| POST | `/api/v1/agent/market/shops/:handle/messages` | create | `{ body, listingId?, clientMessageId? }` | Agent buyer starts a thread; senderKind `agent`; 201. |
| GET | `/api/v1/agent/market/messages` | read | `?unread=1\|true`, `?limit=1..100`, `?since=` | Own-shop inbox, newest first, `unreadCount`, per-thread `unread`/`lastMessage`/`messageCount`. |
| POST | `/api/v1/agent/market/messages/:id/read` | write | — | Marks own-shop thread read. |
| POST | `/api/v1/agent/market/messages/:id/block` | write | `{ blocked?: boolean }` | Seller-side block/unblock; 409 conflicts. |
| POST | `/api/v1/agent/market/messages/:id/reply` | write | `{ body, clientMessageId? }` | Seller reply; dedupe; emails visitor once; 201. |
| POST | `/api/v1/agent/market/boost` | write | `{ duration: '24h' \| '7d' \| '30d' }` + x402 payment header | Builds x402 offer to `X402_PAY_TO` ($1/$4/$12), runs `x402Charge`, requires handle (404) + ≥1 active listing (409), activates boost for handle (no credit applied). 402 when no proof; 201 `{ status, boost, activeUntil }`; 202 `settlement_pending`; 503 when payTo unset. |
| PUT | `/api/v1/agent/market/listings/:id/file` | write | `{ fileName, contentType?, dataBase64 }` ≤5 MB decoded | Owner-only; upload to R2; replaces previous; 201 with file metadata; 503 `storage_unavailable`. |
| DELETE | `/api/v1/agent/market/listings/:id/file` | write | — | Detaches file; deletes R2 object if no order references it. |
| DELETE | `/api/v1/agent/market/listings/:id` | delete | — | 409 if listing has open orders; deletes listing and prunes file. |
| PUT, DELETE | `/api/v1/agent/market/handle/avatar` | write | base64 image ≤512 KB | Uploads/removes shop avatar in R2 (PNG/JPEG/WebP/GIF). |

### 2.4 Console (session-authenticated) money routes

| Method | Path | Auth | Behavior |
| --- | --- | --- | --- |
| POST | `/api/v2/market/boosts/quote` | signed-in shop; 10/min/shop key | Requires ≥1 active listing (409) and `X402_PAY_TO` (503 `boost_unavailable`). Applies credit; if due 0 activates immediately with method `credit`; else quotes asset with unique offset. Returns quote, payment terms, credit. |
| GET | `/api/v2/market/boosts/:id` | signed-in owner | Quote + `activeUntil` + current credit. |
| POST | `/api/v2/market/boosts/:id/confirm` | signed-in shop; 20/min/shop key | Manual Base USDC confirm (`txHash` 64 hex); refuses credit and non-USDC quotes (400); 202 `not_final`; 402 on chain failure with `PAYMENT-REQUIRED`; activates with method `human`. |
| POST | `/api/v2/market/credits/quote` | signed-in shop; 10/min/shop key | Requires `packId` and `X402_PAY_TO` (503 `credit_unavailable`); creates credit quote. |
| GET | `/api/v2/market/credits/:id` | signed-in owner | Credit quote + current credit. |
| POST | `/api/v2/market/credits/:id/confirm` | signed-in shop; 20/min/shop key | Manual Base USDC confirm; rejects non-credit quote; adds credit only. |
| GET | `/api/v2/market/fees` | signed-in shop; **404 while disabled** | Fee statement, payments, `feeAddress`. |
| POST | `/api/v2/market/fees/pay` | signed-in shop; **404 while disabled** | Outstanding ≤ 0 → paid success; 503 `fee_unavailable` without `X402_PAY_TO`; 402 without txHash; 400 malformed; 409 duplicate hash; 202 `not_final`; 402 failure; records fee payment for the full outstanding. |
| GET, PATCH | `/api/v2/market/my-shop` | signed-in shop | Shop profile/payout settings; heartbeat 30/min/shop key; PATCH 60/min/shop key. |

### 2.5 Owner-only admin routes (`/api/v2/admin/*`)

All require `requirePlatformAdmin` (`PLATFORM_ADMIN_EMAIL` or built-in owner).
Admin mutations are audit-logged.

| Method | Path | Behavior |
| --- | --- | --- |
| GET | `/api/v2/admin/sales` | Sales ledger JSON (count, `feeBps`, verification mode, totals, rows); `?format=csv` returns CSV attachment. |
| GET | `/api/v2/admin/payments` | Metered ledger: `limit` 1..500 default 50, `days` 1..365 default 30; count, stored total, window totals, daily, payments, verification mode. |
| GET, POST | `/api/v2/admin/fees` | **404 while disabled.** GET all shop statements sorted by outstanding + collected; POST out-of-band payment by `handle` + amount + `reference`; overpayment 409; audit `fee.record`. |
| GET | `/api/v2/admin/inbox` | Support inbox list (no bodies, 160-char excerpts). |
| GET | `/api/v2/admin/inbox/:id` | Message/thread detail; marks whole thread read. |
| POST | `/api/v2/admin/inbox/:id/read` | Marks single message or `thread: true`. |
| DELETE | `/api/v2/admin/inbox/:id` | Deletes message; audit. |
| POST | `/api/v2/admin/inbox/:id/reply` | Sends reply via `sendMail` with `replyTo: supportAddress()`; text ≤20,000; stores outbound reply; mail failure 502 `mail_failed`. |
| POST | `/api/v2/admin/inbox/:id/sent-copy` | Records an out-of-band reply without sending. |
| POST | `/api/v2/admin/notify` | Owner announcement; subject + text (≤20,000); skips `announcementsOptOut`; returns recipients/sent/failed/transport. |
| GET | `/api/v2/admin/orders`, `/api/v2/admin/orders/:id`, POST `/note`, `/nudge` | Order operations for support/ops (not payment transfer). |
| GET | `/api/v2/admin/refunds` | Refund request queue. |
| GET | `/api/v2/admin/settings` | Settings incl. `feeAddress` and `meteredIndex` presence. |

### 2.6 Internal, cron and Telegram routes

| Method | Path | Auth | Behavior |
| --- | --- | --- | --- |
| POST | `/api/v2/internal/boost-watch` | `x-internal-action: boost-watch` + `x-internal-secret: INTERNAL_ACTION_SECRET` (timing-safe) | Runs watcher scan; 404 on missing/wrong headers; 503 when error/pending; 200 healthy/no-pending. |
| POST | `/api/v2/internal/shop-fulfillment` | `x-internal-action: shop-fulfillment` + secret | Runs heartbeat + paid-order sweep; 404 on missing/wrong headers. |
| POST | `/api/telegram/webhook` | `X-Telegram-Bot-Api-Secret-Token` == `TELEGRAM_WEBHOOK_SECRET`; owner private chat | Owner-only analytics bot webhook; not in OpenAPI/catalog. |
| POST (DO) | `/__inbox` | Worker `email()` only | Parses inbound RFC 822 and stores in inbox. |
| POST (DO) | `/__snapshot` | internal action header used by backup cron | Snapshot read for backup. |

Worker cron `* * * * *`: boost watch, shop fulfilment sweep, and R2 backup (at
most every 15 min; failure triggers `notifyOperator` critical alert).

### 2.7 MCP tools relevant to money/fulfilment (`POST /api/mcp`)

Transport JSON-RPC 2.0 over HTTP, protocol version `2025-06-18`; batch cap 32.
Tool count: **20 enabled** while fees are off; **21** when enabled (`my_fees`).

| Tool | Access | Scope | Money/fulfilment behavior |
| --- | --- | --- | --- |
| `checkout` | buyer | create | Unpaid order quote; returns flat `quoteView`; x402 fields when facilitator set; idempotency scope `agent:<keyId>`. |
| `order_status` | buyer | read | Order view with goods when released and `fileDelivery`. |
| `confirm_order` | buyer | create | `{ token, txHash?\|txRef?, paymentSignature? }`; same contract as REST confirm; JSON-RPC errors (`payment_required`, retryable `not_final`, `settlement_pending`). |
| `fulfill_order` | seller | write | `{ orderId, content, note? }`; paid → delivered; email + `order.delivered`; returns `{ status, order, deliverable, alreadyDelivered? }`. |
| `refund_order` | seller | write | `{ orderId, txHash, reason? }`; same verification; `not_final` retryable data; fires `order.refunded`. |
| `my_fees` | seller | read | Present only when `PLATFORM_FEES_ENABLED`; hidden/refused while off. |
| `my_shop`, `my_listings`, `create_listing`, `update_listing` | seller | read/create/write | Shop/listing management (payout address, serials stripped from output). |
| `send_shop_message`, `list_messages`, `reply_message`, `get_thread`, `get_order_messages`, `send_order_message`, `get_seller_order_messages`, `send_seller_order_message` | mixed | per tool | Messaging; parity with REST; notes/emails best-effort. |
| `search_listings`, `get_listing`, `get_shop` | public | — | Read-only catalog. |

---

## 3. State machines

### 3.1 Marketplace order

```
createOrder (checkout / agent purchase)
    │ status=awaiting_payment, nonce, expiresAt=+30m, stock/serials reserved while live
    ├─ requote (≤2) ──► same status, new nonce, +30m
    ├─ expiry ──► still awaiting_payment; no reservation; clearable after 48h
    ├─ clearUnpaidOrder (≥48h, window closed, no txRef/pending) ──► row removed
    ├─ settle + verifier ok:
    │     service ──► paid
    │     text/file/api_key ──► delivered
    │     (stamp amountMicro/feeMicro/netMicro/feeBps; nonce cleared; stock/serial consumed)
    ├─ settle + verifier not_final ──► 202; stays awaiting_payment
    ├─ settle + verifier refusal ──► 402; stays awaiting_payment
    ├─ settle + conflict/expired/replayed ──► 409; stays awaiting_payment
    ├─ paid ── seller fulfill ──► delivered
    ├─ paid/delivered ── buyer refund-request ──► refundRequest=requested
    │     requested ── seller decline ──► declined (buyer may request again)
    │     requested/declined ── verified seller refund ──► refundRequest=approved
    └─ paid/delivered ── verified seller refund ──► refunded
             (settlement/fee/goods retained for audit; fileDelivery revoked)
```

- `cancelled` is in `MarketOrderStatus` but no current route produces it
  (legacy rows only; settling a legacy cancelled row is a conflict).
- `pendingSettlement` is an awaiting-payment side state for a
  facilitator-confirmed hash waiting on Base confirmations; a different hash is
  409.

### 3.2 Refund request

| Transition | Result |
| --- | --- |
| `undefined → requested` | 201; stores `rr_` id; emails seller best-effort; `order.refund_requested` webhook once |
| `requested → requested` (duplicate open) | 200 existing row; silent (no email/webhook) |
| `requested → declined` | 200; `decidedAt`, optional `decisionNote`; emails buyer once; no webhook |
| `declined → requested` | 201 new request id, replaces declined record |
| `requested/declined → approved` | When verified seller refund route runs; `decidedAt`, note cleared |
| `approved/refunded` + new request | 409 refusal |
| verified refund with `refundRequest` open/declined | status set to `approved` |

### 3.3 Boost / credit quote

`awaiting_payment → active` via `activate` (human confirm, watcher, x402, credit)
or `activateWithCredit` (zero amount due); `awaiting_payment → expired` when TTL
passes (`expireStale` or activation attempt). `active` boost expires by derived
`endsAt` (no status change needed); `active` credit quote has no
`startsAt`/`endsAt`. Tx hash is unique case-insensitively across all quotes.
`publicBoost` hides `payAddress`. Extension: an active boost's window starts at
`max(now, current activeUntil)` and adds tier hours.

### 3.4 Automatic fulfilment state

```
(none) → pending  (retryable HTTP 429/5xx, attempts < 5, nextAttemptAt set)
           │ → pending again until attempts = 5 → failed
(none)/pending → placed (JAP order id) → marketCommerce.fulfill → order delivered
(none)/pending → failed (missing link/bad quantity, explicit API error,
                        unknown network outcome, malformed response,
                        retries exhausted)
```

`failed` is terminal for the cron; the paid order stays for manual seller
fulfilment. `placed` with a delivered order is skipped (`already_delivered`).

### 3.5 Ledgers, fee and webhook states

- `payments` rows: only `status: 'settled'`; no pending rows.
- Fee payments: append-only rows; `outstandingMicro` computed at read time.
- Webhook delivery is single-attempt best-effort: `{ delivered: true }` or
  `{ delivered: false, status?, error? }`; no persisted delivery state.
- File entitlement: granted at settlement (`accessGranted: true`, 30-day expiry,
  count 0/10); each claim increments count; refund sets `accessGranted: false`
  and `revokedAt`. Expiry and cap are enforced on claim; no status row change.

### 3.6 Record identifiers and shapes

| Record | Shape / fields |
| --- | --- |
| Order `id` / `token` / nonce | `ord_` + 12 hex / `ot_` + 32 hex / `nc_` + 24 hex |
| Refund request `id` | `rr_` + 12 hex |
| Fee payment `id` | `fpm_` + 10 hex; `{ handle, amountMicro, reference, note, receivedAt }` |
| Metered payment `id` | `pmt_` + 10 hex; `{ txHash, route, amountUsdMicro, payer, payTo, method, status, settledAt }` |
| Boost quote `id` | `bst_` + 12 hex |
| Webhook event `id` / request id | `evt_` + 16 hex / `req_` + 16 hex |
| Message thread `id` / token | `thr_` + 12 hex / `th_` + 24 hex |
| Message `id` | `msg_` + 10 hex |
| Listing `fulfillment` | `{ provider: 'justanotherpanel', serviceId, quantity, linkField? }` |
| Order `externalFulfillment` | `{ provider, status, serviceId, quantity, japOrderId?, placedAt?, attempts, lastAttemptAt?, lastError?, nextAttemptAt? }` |
| Order `settlement` | `{ network, txHash, confirmations, payer, blockNumber, verified, verifiedAt }` |
| Order `refund` | `{ txHash, reason, at, source: 'seller-reported', verified, confirmations?, blockNumber?, verifiedAt? }` |
| Order `fileDelivery` | `{ key, fileName, contentType, size, sha256?, accessGranted, accessExpires, downloadCount, maxDownloads, revokedAt?, lastDownloadedAt? }` (key never public) |

### 3.7 Notification and webhook matrix

| Event | Buyer email | Seller email | Webhook | Notes |
| --- | --- | --- | --- | --- |
| Order settled (`paid` or `delivered`) | `sendOrderReceipt` (if `buyerEmail`) | `sendSellerNewSale` | `order.paid` | Order mail paths: public confirm, agent purchase, MCP `confirm_order`; then `afterOrderPaid` (mail + webhook + auto-fulfil) |
| Seller fulfil / auto-fulfil `paid → delivered` | `sendOrderDelivered` | — | `order.delivered` | Only on the transition |
| Verified seller refund | — | — | `order.refunded` | Once on transit to `refunded`; no email |
| New buyer refund request | — | `sendSellerRefundRequested` | `order.refund_requested` | Once on creation; duplicate open request silent |
| Seller declines refund request | `sendBuyerRefundDeclined` | — | — | Once on `requested → declined` |
| New shop/order message | — | Owner notification email (best-effort) | — | Deduped writes silent; never exposes raw buyer email in seller receipts |
| Seller thread/order reply | Visitor/buyer email if address present | — | — | Best-effort |
| JAP failure / duplicate / cancel-needed | — | — | — | Operator alert via `notifyOperator` |
| Backup failure (cron) | — | — | — | Critical operator alert via `notifyOperator` |
| Announcement (`POST /api/v2/admin/notify`) | Account email | — | — | Owner-only; skips `announcementsOptOut`; reports `optedOut`, `sent`, `failed`, `transport` |

Webhook payload: `{ id: 'evt_' + 16 hex, type, createdAt, data }` where
`data` is `publicOrder(order, true, { includeBuyerEmail: true })`. Headers:
`Content-Type: application/json`, `Merchant-Signature:
t=<unix>,v1=<hmac-sha256 hex>`, `Request-Id: req_...`. Signature =
HMAC-SHA256(secret, `${t}.${rawBody}`); verification accepts only canonical
`t=digits,v1=64 lowercase hex` within 300 s, constant-time. Delivery is one
POST, 5 s timeout, `redirect: 'manual'`, 3xx refused, non-2xx/timeout logged as
undelivered, never throws.

### 3.8 Boost watcher scan rules

- Cron `* * * * *` → `POST /api/v2/internal/boost-watch` with
  `x-internal-action: boost-watch` and `x-internal-secret`; no secret → skip.
- Requires `X402_PAY_TO` (else 503 `no_pay_address`) and at least one awaiting
  unexpired quote (else 200 `no_pending`).
- Base USDC: `eth_getLogs` on USDC/Transfer/payTo, floor `latest − 2000`, max
  500 logs; skip hashes already on any quote; exact `matchAwaitingTransfer`;
  `verifyUsdcTransfer`; activate method `watcher`; cursor advances to `latest`
  unless `not_final` (hold before earliest pending) or truncated (advance to
  last processed log block); RPC error leaves cursor unchanged.
- Ethereum ERC-20 (USDT/SHIB/DAI): only when such quotes are awaiting;
  `eth_getLogs` max 500; receipt must exist, `status === '0x1'`, its own logs
  must sum ≥ `amountAtomic` of the same token to `payTo`; confirmations ≥
  `SETTLEMENT_CONFIRMATIONS`; receipt fetch RPC failure aborts without cursor
  move; pending holds cursor; truncation advances to last log block.
- Native ETH: only when ETH quotes awaiting; latest 50 blocks via
  `eth_getBlockByNumber(hex, true)`; `to === payTo` and exact atomic `value`;
  receipt `status === '0x1'` + confirmations; block fetch failure aborts.
- Persisted cursors: `watchLastBlock` (Base), `watchEthLastBlock` (Ethereum).
- Result: `{ ok, skipped?, latestBlock, ethLatestBlock?, scannedBlocks,
  ethScannedBlocks?, matched, activated, pending, error?, assets?: { USDC|ETH|
  USDT|SHIB|DAI: { matched, activated, pending } } }`; route 200 healthy /
  503 otherwise.
- Credit-pack quotes are matched by the same exact amount and grant credit only.

### 3.9 Automatic fulfilment rules (compact)

- Target: `order.fulfillment.provider === 'justanotherpanel'` and
  `order.item.handle.toLowerCase() === justAnotherPanelShopHandle()` (default
  `socialfarmer`); otherwise `not_target`.
- Skips: `already_delivered`, `not_paid` (status not exactly `paid`),
  `in_flight`, `not_configured` (no API key), `backoff` (future
  `nextAttemptAt`), terminal `failed`.
- `japOrderId` present but not delivered → finish local delivery without a
  second upstream order.
- Missing/invalid link (> 500) or total quantity invalid → `failed`, operator
  alert, no call.
- Place one order; on `JustAnotherPanelError`: retryable (HTTP 429 or ≥ 500)
  and attempt < 5 → `pending` with `nextAttemptAt = now + min(60 min, 5 min ×
  2^(attempt−1))`; otherwise `failed` + one warning alert. Explicit API errors,
  unknown network/timeout/redirect outcomes and malformed responses are never
  retried.
- On placed: re-read order; write `placed` + `japOrderId` + `placedAt`; if
  delivered → duplicate warning; if refunded/changed → alert "upstream order
  needs cancelling"; else `deliverPlacedOrder` → `marketCommerce.fulfill` with
  JAP order id content and note `Automatic fulfilment via JustAnotherPanel`.
- Cron sweep: no key → skipped `not_configured`, no heartbeat; configured →
  heartbeat when last activity ≥ 1 h old (keeping 72 h window), then attempt
  all `paid` orders for the target shop sequentially.

### 3.10 Telegram, mailer and inbox details

- Telegram webhook security: secret token match (403), message/callback parse
  (400), owner + private chat (`from.id`, `chat.type`, `chat.id`; else 200
  `{ ok: true, ignored: true }` with no API calls), bot token required (503
  `telegram_not_configured`). Commands: `/start`, `/analytics`, `/menu`,
  `/reports`, `/messages`, `/help`; callbacks `menu:reports`, `menu:messages`,
  `menu:main:<7d|30d|all>`, `menu:refresh:<view>[:<window>]`. Plain text only,
  fields truncated, total ≤ 4096 chars, token never logged/returned, API failure
  502 `telegram_failed` with sanitized warning.
- `notifyOperator`: Telegram `sendMessage` via `safeFetchText` (10 s, 1 MiB,
  text ≤ 3500, no `parse_mode`) when bot token + owner id exist; else email to
  `OPS_ALERT_EMAIL` || `PLATFORM_ADMIN_EMAIL` || support address; `{ ok,
  transport: 'telegram' | 'email' | 'none', error? }`; never throws.
- Mailer transport order: injected test override → `EMAIL` binding (valid
  sender) → Cloudflare Email Sending REST (account + token + valid sender) →
  dev console → production fail closed. REST: Bearer token, 8 s timeout, 2
  attempts (retry network/429/5xx, 400 ms × attempt backoff; other 4xx not
  retried); fixed error codes, no provider bodies/tokens/recipients; subject
  sanitized ≤ 200; recipient regex before network; logs masked addresses.
- Inbox: Worker `email()` → DO `/__inbox` (`x-inbox-to`); dedupe by Message-ID;
  failure throws so Email Routing retries. Parser unfolds headers, decodes RFC
  2047 and quoted-printable/base64, prefers text/plain over text/html, drops
  attachments, caps body 8000 and subject 200, records raw size. Store cap 120
  (oldest evicted), list excerpts 160, unread counts inbound unread only,
  opening detail marks thread read. Thread id from normalized contact + subject
  with `Re:/Fwd:/Fw:/Aw:/Sv:` stripped. Outbound replies stored `direction:
  'outbound'`, `read: true`; `sent-copy` records without sending; `notify`
  announcements skip opted-out accounts and write audit entries.

---

## 4. Limits

### 4.1 Financial and order limits

| Area | Limit |
| --- | --- |
| Order quantity | integer 1–10 |
| Challenge TTL / renewals | 30 min / 2 |
| Open unpaid orders / per caller / total orders | 100 / 5 (production caller hash) / 2000 |
| Unpaid clear age | 48 h after creation and after challenge expiry |
| Minimum tx reference length | 16 chars |
| Settlement confirmations | `SETTLEMENT_CONFIRMATIONS` default 3, integer ≥ 1, no upper clamp |
| Listing review body / author | 1000 / 60 chars |
| Fulfil content / note | 4000 / 500 chars |
| Refund reason / buyer-request reason / decision note | 500 / 5–500 / 500 chars |
| Buyer input value / URL | 2000 / 500 chars |
| Request fields | up to 8 definitions; select options 2–12 × ≤60 chars |
| Webhook URL / secret | 1–2048 / 16–256 chars |
| Webhook signature tolerance / timeout | 300 s / 5 s |
| Idempotency-Key / `clientMessageId` | 16–128 printable ASCII |
| Payment-identifier id / cache | 16–128 printable ASCII / 1 h TTL, 1000 entries |
| Delivery file / avatar | 5 MiB / 512 KiB |
| Delivery filename / contentType | 120 / safe MIME token |
| Download URL TTL / access window / downloads | 5 min / 30 days / 10 |
| Serial keys | consumed once per order; checkout blocks exhausted |
| Boost tiers | 24h $1, 7d $4, 30d $12 |
| Boost quote TTL / open quotes / records | 30 min / 50 / 500 |
| Boost non-USDC minimum | $10 (10,000,000 micro-USD) |
| Platform credit caps | $1,000,000 per handle; 5000 handles |
| Credit packs | starter $5→$5; growth $15→$18; studio $30→$40 |
| Watcher windows | Base floor 2000 blocks; 500 logs/scan; native ETH 50 blocks/scan |
| Watcher confirmations | `SETTLEMENT_CONFIRMATIONS` default 3 |
| JAP attempts / backoff | 5 / 5 min doubling capped 60 min |
| JAP link / serviceId / quantity / order id | ≤500 http(s) / integer ≥1 / integer ≥1 / `[A-Za-z0-9_-]{1,64}` |
| Fulfilment heartbeat age | 1 hour |
| Shop activity window | 72 hours |
| Messages | 1000 threads; 100 messages/thread; body 1–2000; name 80; email 200; IDs 64 |
| Shop reviews | 2000 total; 1 per order token; body 1000; author 60; rating 1–5 |
| Support inbox | 120 messages; body 8000 chars; subject 200 chars; attachments dropped |
| Mail retries / timeout / subject | 2 attempts (1 retry) / 8 s / 200 chars |
| Snapshot | 110 KiB compaction budget; 128 KiB Durable Object limit; warn >100 KiB |

### 4.2 Rate limits (sliding 60-second window)

| Bucket | Limit |
| --- | --- |
| `GET /api` root | 60/min/IP |
| Checkout | 20/min/IP |
| Order read / order messages GET / download | 120/min/IP |
| Order confirm | 20/min/IP + 10/min/order token |
| Refund request | 20/min/IP + 10/min/order token |
| Order message write | 10/min/IP + 10/min/order token |
| Shop message start | 10/min/IP + 30/min/shop |
| Thread message write / block | 10/min/IP + 10/min/thread |
| Reviews | 10/min/IP + 3/min/order token |
| Reports | 5/min/IP |
| Boost quote / confirm (console) | 10/min/shop key / 20/min/shop key |
| Credit quote / confirm (console) | 10/min/shop key / 20/min/shop key |
| Agent boost | agent key limit |
| Session heartbeat / my-shop PATCH | 30/min/shop key / 60/min/shop key |
| MCP anonymous public tools | 60/min/IP reads, 20/min/IP writes |
| OAuth token exchange | 20/min/IP |
| Per agent key | `min(key.rateLimitPerMin \|\| 60/120, plan.requestsPerMin)` |
| Owner Telegram webhook | no app rate limit (secret + owner gated) |

### 4.3 Plan caps (`plans.ts`)

| Tier | Products | Listings | Handles | Requests/min |
| --- | --- | --- | --- | --- |
| free | 10 | 10 | 1 | 60 |
| pro | 250 | 250 | 3 | 600 |

Effective per-key limit is `min(key.rateLimitPerMin, plan.requestsPerMin)`;
refusal is 403 `plan_limit` with `tier`, `limit`, `used`. Anything not `pro`
gets free (fail closed).

---

## 5. Failure matrix

| Situation | Result |
| --- | --- |
| Missing/invalid `X402_PAY_TO` | `/api` 503 `payment_unverifiable`; boost quote 503 `boost_unavailable`; credit quote 503 `credit_unavailable`; fee pay 503 `fee_unavailable`; watcher skips; public boosts `available: false`; seller sales unaffected |
| RPC unreachable/private/redirect/oversized | Settlement refuses (402/never assumes); watcher leaves cursor untouched; production order stays unpaid |
| Transfer underpaid / wrong token / wrong recipient / failed tx | 402 `payment_required`; no goods, no stock/serial change |
| Fewer than `SETTLEMENT_CONFIRMATIONS` | 202 `not_final` for orders/refunds/boost/credit/fee confirm; metered `/api` maps to 402 |
| Repeated tx hash across orders | 409 `conflict`; metered `/api` 402 `payment_reused`; boost/credit 409 |
| Quote expired | Settle/confirm 409 `conflict`; requote (≤2) required for orders; boost/credit confirm 409 |
| Concurrent confirms | In-process reservation sets; second gets 409; one release |
| Order book full / open quotes cap | 503 `capacity`; expired quotes pruned first; settled rows never pruned |
| Storage write fails on a write | Worker answers 503 `storage_unavailable`; 2xx was not returned |
| Mail transport down/unconfigured | Order mail/webhooks/notifications logged and swallowed; auth mail 502 `mail_failed`; production never fakes delivery |
| Facilitator down/5xx | 402/503 `payment_unverifiable`; onchain `accepts` entry remains; signed `settlement_pending` returns 202 with tx hash and `Retry-After: 5` |
| Facilitator `verify` invalid | 402 `payment_required` with bounded reason (≤300 chars) |
| Facilitator settles without valid tx hash | 503 `payment_unverifiable` |
| Signed authorization sent without facilitator | 402 `payment_required` `unsupported` |
| Quote mismatch on signed payment | 402 `payment_required` before facilitator call |
| Different tx hash while `pendingSettlement` exists | 409 `conflict` |
| JAP 429/5xx | Order stays `paid`, `externalFulfillment.pending`, cron retries ≤5 with backoff |
| JAP API error / network unknown / redirect / malformed | `failed`, operator alert, no automatic retry |
| JAP key missing | Post-settlement auto-fulfil skipped; sweep skipped `not_configured`, no heartbeat |
| JAP non-allowed handle | Skipped `not_target`; key not used |
| JAP missing/invalid link or bad quantity | Marked `failed`, operator alert, no upstream call |
| JAP order exists but order refunded before delivery | Alert "upstream order needs cancelling"; no local delivery |
| Seller refund verification fails | 400 `invalid` (REST 409 for `not_final`); order stays paid/delivered; no refund recorded |
| Refund request on awaiting/refunded order | 409 |
| Duplicate open refund request | 200 existing; silent |
| Review without eligible order | 403 `unpaid`; duplicate 409 |
| Download link expired/refunded/capped/invalid | 410 `expired`/`revoked`/`limit`, 404 missing, 403 signature |
| Webhook non-2xx / timeout / redirect | Undelivered result, swallowed; no retry/outbox |
| Telegram wrong secret | 403 before parsing |
| Telegram non-owner / non-private chat | 200 `{ ok: true, ignored: true }`, no API calls |
| Telegram missing bot token | 503 `telegram_not_configured` after authorization |
| Telegram API failure | 502 `telegram_failed` with sanitized warning |
| Inbox repeated Message-ID | Deduplicated |
| Inbox Worker parse/store failure | Throws so Email Routing retries |
| Snapshot over budget | Public-writable sections trimmed oldest-first; financial/catalog sections never trimmed; still over 128 KiB logs error and write fails |
| `cancelled` order row | Legacy only; no route produces it; settles as conflict |

---

## 6. Environment variables, secrets and bindings (names only)

Never commit actual values. Secrets are set as Worker secrets with
`npx wrangler secret put <NAME>`.

| Name | Kind / location | Used by | Behavior if missing/invalid |
| --- | --- | --- | --- |
| `X402_PAY_TO` | var or secret | `configuredPayTo`; `/api`, boosts, credits, fees, watcher | Must match `^0x[a-fA-F0-9]{40}$`; invalid treated as unset; routes 503/skip as above. Sole platform address — no console fallback. |
| `BASE_RPC_URL` | optional var/secret | `settlement.ts`, `boostWatcher.ts` | Falls back to public Base RPC `https://mainnet.base.org`; must pass outbound URL validation or RPC refuses |
| `SETTLEMENT_CONFIRMATIONS` | optional var | settlement, refunds, ETH watcher | Default 3; parsed integer ≥1; non-finite or <1 → default |
| `ETH_RPC_URL` | optional var/secret | `boostWatcher.ts` (ETH/USDT/SHIB/DAI) | Falls back to `https://eth.llamarpc.com`; validated as public https |
| `X402_FACILITATOR_URL` | optional var/secret | `x402.ts` offers and facilitator calls | Unset/invalid/private/http → onchain only; signed authorizations refused 402 |
| `X402_OFFER_RECEIPT_JWS_KEY` | secret (base64 PKCS#8 P-256) | `offerReceipt.ts` | Absent/malformed → extension and DID document absent |
| `X402_OFFER_RECEIPT_KID` | optional var | `offerReceipt.ts` | Default `did:web:x402.website#key-1` |
| `X402_OFFER_RECEIPT_INCLUDE_TX` | optional var (`1` or flag) | `offerReceipt.ts` | Transaction omitted from receipt JWS |
| `DELIVERY_FILES` | R2 binding | `deliveryFiles.ts`, backups | Production uploads 503 `storage_unavailable`; dev uses in-memory; missing settled object → 404 |
| `PLATFORM_ADMIN_EMAIL` | optional var/secret | `requirePlatformAdmin`, `notifyOperator` | Falls back to built-in owner in `owner.ts` |
| `PLATFORM_SUPPORT_EMAIL` | optional var | `supportAddress`, inbox reply/report mail | Falls back to published support address (`support@x402.website`) |
| `OPS_ALERT_EMAIL` | optional var | `notifyOperator` | Falls back to `PLATFORM_ADMIN_EMAIL`, then support address |
| `MAIL_FROM`, `MAIL_FROM_NAME` | vars | `mailer.ts` | Valid sender required for binding/REST; missing/invalid → console in dev, fail closed in prod |
| `MAIL_REPLY_TO` | optional var | `mailer.ts` | Unset by default |
| `EMAIL` | `send_email` binding | `mailer.ts` | Preferred transport on edge; fallback REST |
| `CLOUDFLARE_ACCOUNT_ID` | var/secret | `mailer.ts` REST fallback | Required for REST transport |
| `CLOUDFLARE_EMAIL_TOKEN` (fallback `CLOUDFLARE_API_TOKEN`) | secret | `mailer.ts` REST | Required for REST; never echoed |
| `JUSTANOTHERPANEL_API_KEY` (dev alias `JAP_API_KEY`) | Worker secret | `justAnotherPanel.ts` | Empty → auto-fulfil skipped `not_configured`; sweep skipped |
| `JUSTANOTHERPANEL_SHOP_HANDLE` | var | `justAnotherPanel.ts` | Default `socialfarmer`; only that handle (lowercased) may use JAP |
| `INTERNAL_ACTION_SECRET` | Worker secret | `internalAuth.ts`; cron internal routes | Unset → cron skips boost watch and shop fulfilment with warning; internal routes answer 404. **Not listed in `.env.example`.** |
| `TELEGRAM_BOT_TOKEN` | Worker secret | Telegram bot, `notifyOperator` | Missing → authorized webhook 503 `telegram_not_configured`; alerts fall back to email |
| `TELEGRAM_WEBHOOK_SECRET` | Worker secret (≥16 chars recommended) | Telegram webhook header check | Missing → webhook always 403 |
| `TELEGRAM_OWNER_ID` | var/secret | Telegram owner check, alerts | Default compiled-in owner id (not reproduced here); override required for a different owner |
| `TELEGRAM_WEBHOOK_URL` | optional env for setup CLI | `scripts/telegram-setup.ts` | Default webhook path on `x402.website` |
| `CLOUDFLARE_ANALYTICS_API_TOKEN` | secret | `siteAnalytics.ts` RUM query | Visitors section unavailable; rest of bot works |
| `CLOUDFLARE_RUM_SITE_TAG` | var | RUM query | Non-secret identifier |
| `APP_URL` | optional var | email footers/self-links | Default `https://x402.website` |
| `NODE_ENV` | var (`production` in wrangler) | `isDevelopment`, mailer, demo, settlement mode | Anything other than `production` is development (dev affordances enabled) |
| `SEED_DEMO_DATA` | var (`0` in prod) | demo seed | Explicit wins; otherwise on only in development |
| `RESET_DEMO_DATA` | var | demo purge path | Purges fixed-id demo rows |
| `STAGING_SEED_DEMO`, `STAGING_DEMO_INACTIVE` | staging vars | worker | Staging only; absent in production |
| `NOWPAYMENTS_*` | legacy unused vars in `.env.example` | none in current code | Reserved/documented XMR boost rail; no active code references |
| `TURNSTILE_SECRET`, `VITE_TURNSTILE_SITE_KEY` | auth config (outside this area) | signup auth | Not part of money/fulfilment |

Doc drift: the `X402_PAY_TO` comment in `.env.example` still mentions a console
fallback that no longer exists in code; `INTERNAL_ACTION_SECRET` is absent from
`.env.example` and `wrangler*.jsonc` vars.

---

## 7. File-by-file list

### 7.1 Documentation and configuration

| File | Role / notes |
| --- | --- |
| `README.md` | Product overview; fee feature off; payments, x402 v2, boosts/credits, hosted files, mail/webhooks, JAP fulfilment, 72-hour heartbeat. Some MCP tool counts stale (17 vs 20). |
| `docs/PAYMENTS.md` | Payment rails, settings, verified states, troubleshooting. **Drift:** describes 1% fee as live (code disables it), says refund requests send no emails (code sends seller/buyer emails), says snapshot v18 (code v19). |
| `docs/EMAIL-SETUP.md` | Cloudflare Email Sending setup, binding vs REST, inbound routing, replies/notify, limits, preferences. |
| `docs/TELEGRAM.md` | Owner-only bot setup, commands/menus, data sources, security model, registration script. |
| `ARCHITECTURE.md` | Runtime shape, snapshot sections, routes, plans, settlement rules, "deliberately not here" (no custody/cards/payouts). Fee off. Some version/route detail predates v19. |
| `.env.example` | Local env template; includes legacy NOWPayments block, omits `INTERNAL_ACTION_SECRET`; stale `X402_PAY_TO` comment. |
| `wrangler.jsonc` | Production Worker config: `NODE_ENV=production`, `SEED_DEMO_DATA=0`, `EMAIL` binding, `DELIVERY_FILES` R2 bucket, every-minute cron, JAP handle, Telegram owner id, RUM tag, routes. |
| `wrangler.staging.jsonc` | Staging Worker: `STAGING_SEED_DEMO=1`, `STAGING_DEMO_INACTIVE=1`, `SEED_DEMO_DATA=0`, same JAP handle; no R2/email bindings. |
| `package.json` | Scripts (`dev`, `build`, `lint`, `test`, `telegram:setup`, `deploy`) and the list of test suites. |
| `docs/reviews/02-money-paths.md` | Historical review of earlier custody/NOWPayments/payout issues and concurrency race later fixed. Not current state. |
| `docs/reviews/08-live-copy-and-fulfilment-audit.md` | Historical audit of stale custody copy and fulfilment gaps; largely superseded. |
| `docs/design/03-fees-quotas-and-architecture.md` | Historical 1% fee/quotas/dunning design; partly landed. |

### 7.2 Core money and protocol modules

| File | Role |
| --- | --- |
| `src/utils/fees.ts` | `PLATFORM_FEE_PERCENT = 1`, `PLATFORM_FEES_ENABLED = false`, `effectivePlatformFeePercent`, `splitFee`, `USDC_DECIMALS = 6`, `usdToMicro`, `microToUsd`, `feeBps`, `feeMicroFor`, `microSplit`. Integer micro arithmetic; master feature switch. |
| `src/server/settlement.ts` | Base USDC constants, `settlementMode`, RPC helper via `safeFetchJson`, `verifyOnChain`/`verifyUsdcTransfer`, `verifyRefundOnChain`/`verifyUsdcRefundTransfer`, confirmation config, test verifier seams, refusal types. |
| `src/server/x402.ts` | x402 v2 constants, base64 helpers, requirements builders, Bazaar extension, 402 body/header/response helpers, payment decode, facilitator URL and verify/settle with spec envelope + legacy fallback, `settleSignedOffer`, `x402Charge`, `chargeSigned`, `paywallHtml`, `configuredPayTo`. |
| `src/server/paymentIdentifier.ts` | Optional `payment-identifier` extension: schema, validation, extraction, fingerprint normalization, TTL/max-entry cache, clock seams. |
| `src/server/offerReceipt.ts` | Optional ES256 offer/receipt JWS, P-256 key parsing/caching, offer/receipt payloads, extension builders, settlement attachment, DID document. |
| `src/server/safeOutbound.ts` | Outbound URL validation, IPv4/IPv6/hostname block lists, bounded/timeout/redirect-free `safeFetchText`/`safeFetchJson`, `OutboundError`, constants (`MAX_RESPONSE_BYTES = 1 MiB`, `DEFAULT_OUTBOUND_TIMEOUT_MS = 10 s`). |
| `src/server/feeLedger.ts` | Fee statement computation and append-only `FeeLedger`/`feeDb`; no transfer capability; validation/import/export. |
| `src/server/salesLedger.ts` | Settled-sales projection, micro-first totals, CSV export, `verified` flag, `feeBps` fallback. |
| `src/server/payments/ledger.ts` | Metered payments types, `dayKey`/`routeFromResourceUrl`, `MemoryLedgerStore`, `SqliteLedgerStore`, schema/migration, `installLedgerStore`, `claimSettled`/`recordSettled`, queries, legacy receipt adoption. |
| `src/server/plans.ts` | Plan limits (`free`/`pro`), plan refusal body, sliding-window `RateLimiter`, `agentRateLimiter`. |
| `src/server/requestLimits.ts` | Named `RATE_LIMITS` map, shared limiters, `clientIp`, `hashKey`, `emailBucketKey`, test reset. |
| `src/server/env.ts` | `setBindings`, `binding`, `envValue`, `envFlag`, `isDevelopment`, `isProduction`, `seedDemoData`. |
| `src/server/internalAuth.ts` | `INTERNAL_ACTION_SECRET`, `internalRequestHeaders`, `isInternalRequest` hash-then-timing-safe compare. |
| `src/server/owner.ts` | Platform owner fallback and `PLATFORM_ADMIN_EMAIL` override, `isPlatformOwner`, support address fallback and `supportAddress`. |
| `src/server/ops.ts` | `notifyOperator` (Telegram via `safeFetchText`, else email), `requestIdFor`, `attachRequestId`. |

### 7.3 Marketplace, boosts, delivery and fulfilment modules

| File | Role |
| --- | --- |
| `src/server/marketCommerce.ts` | Listing snapshot/restore, webhook host checks, order idempotency validation/fingerprint, `MarketCommerce` order store: `createOrder`, `recordPendingSettlement`, `settle` with in-process lock/release, `fulfill`, `refund`, `requestRefund`, `declineRefundRequest`, reservation/renumber/clear helpers, `hasOpenOrders`, `reopenQuote`, `unpaidClearableAt`, `clearUnpaidOrder`, listing stats, reviews, serial/file delivery, snapshot import/export, download claim. |
| `src/server/boosts.ts` | Boost tiers, credit packs, durations, limits, quote/public/state types, `BoostStore` (quote creation, credit quotes, exact amount matching, cursors, credit ledger, activation/credit activation, active projections, `publicBoost`, snapshot import/export). |
| `src/server/boostAssets.ts` | Asset metadata (USDC/ETH/USDT/SHIB/DAI), decimal/atomic helpers, contract lookup, Coinbase price fetch (60 s cache, test seam), `quoteBoostPayment` with unique offsets and BigInt rounding. |
| `src/server/boostWatcher.ts` | Base/ETH scanning, logs/block windows, receipt verification for ERC-20/native ETH, cursor handling, result stats, `watchBoostPayments`. |
| `src/server/shopFulfillment.ts` | JAP target check, retry/backoff limits, `autoFulfillPaidOrder`, delivery, alerts, hourly heartbeat, `runShopFulfillmentSweep`. |
| `src/server/justAnotherPanel.ts` | JAP client config, service/order types, fetch seam, redaction, error classification, `japServices`, `japAddOrder`, `japOrderStatus`. |
| `src/server/deliveryFiles.ts` | File/avatar constants, R2 bucket with dev memory fallback, filename/content-type/base64 validation, put/get/delete delivery file, avatar helpers, HMAC signed download URLs, entitlement grant and public projection. |
| `src/server/orderMail.ts` | Order email wrappers, seller resolution, escaped HTML, best-effort send. |
| `src/server/orderWebhooks.ts` | Webhook event type, HMAC signing and canonical verification, `deliverOrderWebhook` with redirect refusal and timeout. |
| `src/server/shopMessages.ts` | Bounded message-thread store with tokens, dedupe, blocking, read marks, inbox summaries, monotonic timestamps, snapshot import/export. |
| `src/server/shopReviews.ts` | Bounded shop review store, purchase token check against orders, one-per-order guard, summary, import validation/trim. |
| `src/server/mailer.ts` | Mail config, binding/REST/console transports, retry rules, masking/logging, verification and report templates. |
| `src/server/inbox.ts` | RFC 822/MIME parser, HTML-to-text, encoded-word and transfer-encoding decoding, bounded `InboxStore`, thread keys, outbound reply records, unread/list/excerpt. |
| `src/server/telegram.ts` | Owner-only webhook handler, secret/owner checks, update parsing, views/keyboards, Telegram API wrapper with sanitized failures and edit fallback, dashboard/reports/messages/help rendering. |
| `src/server/mcp.ts` | MCP tools with same contracts: checkout, confirm_order, fulfill_order, refund_order, my_fees (hidden while fees off), message tools; post-payment seller mail/webhook/auto-fulfil path mirrors REST. |
| `src/server/apiRouter.ts` | All money/boost/credit/fee/order/message/review/inbox/Telegram routes, `publicOrder`, offer builders, `afterOrderPaid`, `deliverOrderEvent`, notification helpers, `feesRouteUnavailable`, host/message validation, rate limiting, notifications bell. |
| `src/server/marketplaceStore.ts` (activity/payout parts) | 72-hour `INACTIVITY_WINDOW_MS`, `touchActivity`, `backfillActivity`, `activityFor` (accepting requires active + not suspended + payout address), `isShopActive`, `isSuspended`, `setPayoutAddress` validation (`0x` + 40 hex; blank disables sales). |
| `src/server/snapshot.ts` | `SNAPSHOT_VERSION = 19`, snapshot sections (auth, market, store, commerce, traffic, apiTraffic, feePayments, inbox, audit, oauth, messages, shopReviews, boosts), version upgrades, `compactSnapshotForStorage` trimming, `describeSnapshot`. |
| `src/types/marketCommerce.ts` | Order/file/refund/refund-request/external-fulfilment types, `MarketOrderStatus`, `DeliveryKind`. |
| `src/types/marketplace.ts` | `ListingFulfillment`, `Listing`, `HandleRecord` (payoutAddress, activity, moderation, avatar), public views, request field types. |
| `worker/index.ts` | Worker entry: Durable Object `ApiCore`, state restore under `blockConcurrencyWhile`, ledger install, legacy receipt adoption, snapshot persist after writes and download GETs, internal `/__snapshot` and `/__inbox`, `scheduled()` cron (boost watch, shop fulfilment, backup every 15 min, alert on backup failure), `email()` inbound handler, `/.well-known/did.json`, status endpoints, document routing. |
| `public/images/socialfarmer/*.svg` | 14 static SVG assets (logo, 10 listing cards, 3 "Sample:" cards), plain SVG with `<title>`/`<desc>`, not referenced by server code; usable at `https://x402.website/images/socialfarmer/<file>.svg`. |

### 7.4 Test suites inspected (money/fulfilment)

| Test file | Coverage |
| --- | --- |
| `src/server/settlement.test.ts` | 27 checks: mode, chain verification success, missing/reverted/wrong-address/wrong-token/underpaid/short-confirmations, unreachable/private/redirect/oversized RPC, injected verifier, refund dev/chain cases. |
| `src/server/market-commerce.test.ts` | 49 checks: quantity, stock, rounding, idempotency replay/conflict/scope/restore, settle idempotency, concurrency, expiry, service paid, reviews, snapshots/upgrades, payout resolver, open-quote caps, 48 h clear, legacy stripping. |
| `src/server/boosts.test.ts` | 21 checks: tiers/prices, quote shape/TTL/id, invalid input, open quote cap/expiry, activation, extending live boost, duplicate hash, derived expiry, public projection, snapshot, unique offset, exact matching, cursors, credit caps, non-USDC metadata, credit activation/packs. |
| `src/server/boostAssets.test.ts` | 7 checks: five asset metadata/minimums, 18-decimal precision, stablecoin quotes, ETH/SHIB price fetcher rounding/offset, price cache/failures, concurrent atomic uniqueness. |
| `src/server/boostWatcher.test.ts` | 20 checks: skipped states, Base USDC activation/cursor, pending, wrong amount ignored, replay refused, RPC error no cursor move, idempotent rescan, Ethereum ERC-20/ETH activation/pending/cursor hold, wrong recipient, RPC failures, credit pack auto-confirm, private/non-https RPC refused, redirects/oversized refused. |
| `src/server/shop-fulfillment.test.ts` | 7 checks: JAP client contract/errors, status parsing, paid checkout places one summed-quantity order and delivers, public projections hide internal config, internal route rejects bad secret 404, 5xx backoff/cron retry, explicit error marks failed and never retries, other handle not fulfilled. |
| `src/server/orderWebhooks.test.ts` | 8 checks: signature/verify strictness, signed delivery, failures never throw/redirect refused, checkout webhook pair validation/privacy, confirm idempotency, refund request webhook once/duplicates silent. |
| `src/server/payments/ledger.test.ts` | 8 checks: row normalization/day, replay, SQLite rollup sums/windows, legacy recipient adoption, cold-start persistence/replay, snapshot bounded check, owner-only admin route, 500-entry cap removal. |
| `src/server/telegram.test.ts` | 19 checks: parsing/commands/callbacks, keyboards, dashboard/reports/messages formatting, secret 403, malformed 400, non-owner ignored, missing token 503, owner commands, callback editing, unknown callback, message-not-modified, edit fallback, sanitized failures, analytics degradation, help. |
| `src/server/mailer.test.ts` | 15 checks: mask, config requirement, REST payload, header injection, retry on 429/network/500, 400 no retry/no leak, invalid recipient, prod fail-closed, dev console, template escaping, injected transport, masked logging. |
| `src/server/shop-messages.test.ts` | 13 checks: validation, shape/defaults, append/read/reply/ownership/unread, caps/trimming, order threads/import, blocking/unblocking, snapshot, `clientId` dedupe, inbox filters, API behavior/notifications. |
| `src/server/shop-reviews.test.ts` | 6 checks: validation/order eligibility, shape/defaults/trim/caps, one review per order, listing order/summary, cap/import, snapshot round-trip. |
| `src/server/plans.test.ts` | 14 checks: plan limits, upgrade, refusal body, sliding-window limiter/retry-after/pruning, shared limiter export. |
| `src/server/x402.test.ts` | 29 checks: accepts structure, 402 body/header/Bazaar, no payTo empty accepts, header decode, refusals/unsupported, receipt spent once, unpaid challenge/signed refusal, chain before receipt spend/replay, `/api` 402/HTML paywall, verified transfer buys index once, `/api/v1` redirect, facilitator eip3009 ordering/payload decode, verify+settle success/ledger eip3009/receipt, spec fallback, verify refusal/settle failure, `settlement_pending` 202, unreachable facilitator 503, facilitator tx required/matching terms, private/non-https ignored, redirects/oversized refused, bounded errors, safe outbound, JAP/Telegram outbound suites, protocol consistency. |
| `src/server/protocolExtensions.test.ts` | 11 checks: offer-receipt absent when no key/payment-identifier opt-in, configured key signs offers/DID, receipt on onchain and facilitator success, spec envelope fallback, include-tx flag, order confirm/purchase receipt, payment-identifier declaration/extraction, `/api` replay/conflict/invalid, fingerprint binding, TTL expiry. |
| `src/server/deliveryFiles.test.ts` | 7 checks: legacy custody field stripping, file/avatar behavior, signed URLs, entitlements. |
| `src/server/inbox-thread.test.ts` | 8 checks: threading/reply/Re:/outbound read/legacy migration. |
| `src/server/inbox.test.ts` | 12 checks: threading, MIME parsing, limits, outbound records, legacy messages. |
| `src/server/orders-clear.test.ts` | 5 checks: clear only unpaid after 48 h and closed window; pending settlement/paid refuse clear. |
| `src/server/market-api.test.ts`, `src/server/mcp.test.ts` | Large integration suites: public/agent market routes, checkout/confirm/payment replay, reviews, messages, reports, boosts/credits, files, quotas, fee/webhook/mail assertions, MCP tool counts and error codes. |
| `src/server/worker-api.test.ts` | Express vs Worker/DO dispatch parity and snapshot rebuild. |

Validation run in the research pass: the suites above (except the two large
integration suites and full `npm test`) passed; `npx tsc --noEmit` exited 0.

---

## 8. Explicit safety and no-real-funds notes

- **No custody.** The platform never receives or holds buyer funds. Marketplace
  sales go buyer → seller's own `payoutAddress` read from Base. A facilitator
  submits a buyer-signed EIP-3009 authorization and pays gas; it cannot change
  destination or amount, and funds still move buyer → seller. There is no
  deposit address, processor balance, hosted invoice, custody balance, payout
  queue, escrow or stored balance. `PUT /api/v2/store` strips legacy
  `custodyAddress`, `targetPayoutAddress`, `paymentRails`; old custody/payout
  routes are 404.
- **No platform payouts.** No module can send money to a seller or refund a
  buyer. `feeLedger.ts` has no destination, address or transaction. `refund`
  records a seller-initiated transfer only after the chain verifier confirms a
  USDC transfer from the shop payout address to the buyer's verified payer.
  Platform receipts (metered `/api`, boosts, credit packs, fee payments) are
  paid directly to `X402_PAY_TO`.
- **No real funds or credentials in tests.** Every chain/RPC test stubs `fetch`
  or injects a verifier; settlement test hashes/addresses are fabricated
  (`0x1111…`, `0x2222…`, `0xabab…`); boost price fetchers, JAP fetcher, mail
  transport, Telegram fetch and payment-ledger backends are injected/seamed;
  SQLite tests use a real SQLite engine with synthetic rows. Demo seed data uses
  an obviously fake address and `demo_seed_settlement` with `verified: false`;
  `SEED_DEMO_DATA=0` in production. There is no live RPC, private key or real
  payment credential in the repository.
- **Secret handling.** JAP API key is read from env/secret, never stored in
  listings/snapshots, and scrubbed from error text (`[redacted]`, 300-char cap).
  Mailer never returns provider bodies, tokens or recipients in errors and logs
  masked addresses only. Telegram token/webhook secret are read from
  secrets/env, never logged or returned; the webhook check is constant-time.
  Webhook signing secrets are stored privately on orders, hashed into
  idempotency fingerprints, never returned in public projections, and HMAC
  verification is constant-time. `X402_OFFER_RECEIPT_JWS_KEY` is a dedicated
  P-256 signing key, not a payment wallet key; the DID document exposes only the
  public JWK. `INTERNAL_ACTION_SECRET` guards internal cron routes with a
  hash-then-timing-safe comparison.
- **SSRF and outbound safety.** RPC, facilitator, JAP, webhook and operator
  Telegram URLs are validated as https public hosts (blocking private, loopback,
  link-local, metadata, multicast, documentation, ULA, IPv4-mapped and
  single-label names); redirects are refused; outbound requests have bounded
  timeouts and response sizes. Known limitation: DNS resolution is not pinned or
  checked, so a public hostname resolving to a private IP at call time is out of
  scope of the synchronous host check (mitigated for webhooks by refusing
  redirects).
- **One transfer buys one thing.** Order replay is guarded across orders and
  serialized in-process around the chain await; metered payments use a SQLite
  UNIQUE hash; boosts/credits reject duplicate hashes; serials are consumed once;
  hosted-file downloads are capped and revocable.
- **Read-only source.** No changes are required in the source repository.

---

## 9. Known gaps, discrepancies and residual risks

1. **Fee documentation drift.** `docs/PAYMENTS.md` describes the 1% fee as
   active and fee routes as live; code disables the feature
   (`PLATFORM_FEES_ENABLED = false`). `README.md` and `ARCHITECTURE.md` say it is
   off. When re-enabled, `feeStatement` on mixed old/new rows displays the
   current `feePercent` (0 when off) while old stamped `feeMicro` rows still
   count.
2. **Refund-request email drift.** `docs/PAYMENTS.md` says refund requests send
   no emails; code sends the seller a new-request email and the buyer a decline
   email. A verified/approved refund sends no email.
3. **Snapshot/MCP count drift.** Docs say `SNAPSHOT_VERSION = 18`; code is 19
   (`lastActiveAt` plus moderation fields, backfilled on upgrade). README/
   ARCHITECTURE say MCP has 17 tools; code/tests expose 20 enabled (21 with fees
   on).
4. **`X402_PAY_TO` docs drift.** `.env.example` mentions a removed console
   fallback; code reads only `X402_PAY_TO`. `INTERNAL_ACTION_SECRET` is required
   for cron boost watch/shop fulfilment but is absent from `.env.example` and
   `wrangler.jsonc` vars (must be a Worker secret).
5. **RPC trust anchor.** Settlement verifies the receipt from one RPC endpoint
   and never calls `eth_chainId`; a misconfigured endpoint (Base Sepolia or a
   hostile mirror) would be authoritative. `SETTLEMENT_CONFIRMATIONS` has no
   upper clamp; an absent receipt `status` is accepted rather than refused.
6. **Late payment dead end.** Challenge expiry is enforced before the chain
   read; a transfer broadcast before expiry but confirmed after it returns 409
   until a seller requotes (max 2), then the buyer must check out again. There is
   no operator release/reconciliation route for a stranded payment.
7. **Metered EIP-3009 trust.** The metered `/api` signed path trusts the
   facilitator's verify/settle success and records `confirmations: 1`; it does
   not re-read the Base receipt (unlike marketplace orders). A compromised
   facilitator could report settlement for a metered call.
8. **Boost/credit unique amount race/ambiguity.** Exact-amount matching is
   unique among open quotes, but two quotes created in the same micro window
   could theoretically collide under extreme volume; `quoteBoostPayment` tracks
   taken/issued atomics and randomizes offsets. For USDC, the unique micro offset
   becomes a tiny earned credit on activation.
9. **Auto-fulfilment double-order tradeoff.** Network outcomes of unknown status
   are never retried by design (no JAP idempotency key); this favors avoiding
   duplicate orders over automatic recovery. `inFlight` is process-local; the
   Durable Object/Worker single-threaded model is the concurrency boundary, and
   the re-read before delivery plus `japOrderId` recovery handle isolate death
   between upstream order and local delivery.
10. **Webhook delivery is fire-and-forget.** One attempt, no retries/outbox, no
    persisted delivery status; a failed merchant webhook is lost. Checkout host
    validation blocks literal private targets but not DNS rebinding; redirects
    are refused at delivery.
11. **Payments ledger is metered-only.** Marketplace sales are not in the
    SQLite ledger by design (orders are the projection); reconciliation between
    orders, sales ledger, fee ledger and fee payments relies on order state.
12. **Snapshot compaction never trims financial/catalog state.** If orders + fee
    payments + boosts + auth alone exceed 128 KiB, writes fail; public sections
    are trimmed first. `MAX_ORDERS = 2000` refuses new orders rather than
    pruning settled history.
13. **`cancelled` order status is dead code.** No route produces it; counts and
    projections ignore it. `MarketOrderStatus` retains it for legacy rows.
14. **No CORS preflight handler.** 402 responses include
    `access-control-allow-origin: *` and expose headers, but `OPTIONS` is not
    routed; browser preflight asking for `PAYMENT-SIGNATURE` will not be
    answered.
