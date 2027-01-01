---
name: x402-payments-fulfillment
description: Operate money and fulfilment for x402.website (https://x402.website): x402 payments, USDC on Base settlement, EIP-3009 gasless payments via a facilitator, payment verification on Base receipts, non-custodial marketplace checkout with quotes/idempotency, order release, manual refunds, platform fees and fee ledger (currently disabled), sales and metered API ledgers, boosts and prepaid credits, R2 delivery files, serial keys, automatic order fulfilment via JustAnotherPanel/SocialFarmer, signed webhooks, order emails, Telegram alerts, and support inbox threading.
---

# x402 Payments & Fulfilment — USDC on Base Settlement for x402.website (https://x402.website)

This is the money and fulfilment manual for [x402.website](https://x402.website)
(`https://x402.website`). It covers how a buyer pays in **USDC on Base**, how a
seller's order is released, refunded, boosted, delivered and automatically
fulfilled, what the ledgers record, and how notifications leave the platform.

- **Exhaustive feature matrix, route list, limits, failure matrix, env var names
  and file map:** [references/payment-reference.md](references/payment-reference.md)
- **Source of truth:** the code under `src/server/`, `src/utils/fees.ts`,
  `src/types/` and `worker/index.ts` in the x402.engine repository (snapshot
  `SNAPSHOT_VERSION = 19`). Docs drift is called out in the reference.

---

## 0. The three rules that never change

1. **No custody.** The platform never holds, pools, escrows or forwards buyer
   funds. A marketplace sale goes **buyer → seller's own `payoutAddress`**,
   read directly from Base. Metered `/api`, boosts, credit packs and fee
   payments go directly to the platform address `X402_PAY_TO`. There is no
   deposit address, processor balance, payout queue or platform-initiated
   payout route.
2. **No platform payouts.** No module can send money to a seller or refund a
   buyer. A refund is recorded only after the chain verifier confirms a USDC
   transfer from the shop payout address back to the buyer's verified payer.
   The fee ledger has no address, destination or transaction — it is
   record-keeping only.
3. **Refuse, never assume.** If the RPC cannot answer, the order stays unpaid.
   If the payment is short, wrong token, wrong recipient or unconfirmed, the
   goods do not move. Production never settles unverified.

---

## 1. Direct Base USDC settlement

**Module:** `src/server/settlement.ts` (`verifyUsdcTransfer`,
`verifyUsdcRefundTransfer`, `settlementMode`, `BASE_USDC_ADDRESS`).

**Asset & network**

| Item | Value |
| --- | --- |
| Network | `base` on orders; CAIP-2 `eip155:8453` on x402 wire |
| Token | USDC on Base `0x833589fcd6edb6e08f4c7c32d4f71b54bda02913` |
| Transfer topic | `0xddf252ad1be2c89b69c2b068fc378daa952ba7f163c4a11628f55a4df523b3ef` |
| RPC | `BASE_RPC_URL`, else `https://mainnet.base.org` |
| Confirmations | `SETTLEMENT_CONFIRMATIONS`, default **3** (integer ≥ 1, no upper clamp) |

**Receipt rules (all must pass; any failure refuses):**

1. `eth_getTransactionReceipt` exists for the `txHash`.
2. `status` is `0x1` (an absent `status` is not rejected; any other value is a
   failed transaction and refuses).
3. At least one log has `address === BASE_USDC_ADDRESS`,
   `topics[0] === Transfer topic`, and `topics[2]` equal to the padded
   lowercase `payTo`.
4. The BigInt sum of matching `log.data` amounts is `> 0` and `>= amountMicro`.
   Underpayment refuses; overpayment is accepted and the order price is what is
   recorded.
5. Confirmations `max(0, eth_blockNumber − receipt.blockNumber + 1)` are
   `>= SETTLEMENT_CONFIRMATIONS`.
6. `payer` is the `from` address of the last matching Transfer log.

**Refusal vocabulary**

- `{ ok: false, code: 'payment_required', error }` — missing receipt, failed tx,
  no USDC transfer to the payout address, underpaid. Order/refund/boost/credit
  callers map this to **402**; metered `/api` also maps to 402.
- `{ ok: false, code: 'not_final', error }` — transfer exists, confirmations
  short. Callers map this to **202** (`not_final`, `Retry-After: 5`) for orders,
  refunds, fee/boost/credit confirms; the metered `/api` maps it to **402**.
- `verifyUsdcRefundTransfer` refuses with `invalid` / `not_final`.

**Modes**

- `settlementMode()` returns `onchain` when a test verifier is injected, when
  `BASE_RPC_URL` is set, or when `NODE_ENV=production`; otherwise
  `unverified-development`.
- Development without an RPC settles `ok: true, verified: false, confirmations:
  0, blockNumber: null, payer: ''`. Every stored settlement records `verified`.
  Production never settles unverified.
- **Refund verification** requires a USDC Transfer from the order `payAddress`
  to the buyer's verified paying address (`order.settlement.payer` only when
  `settlement.verified === true`), summed exact from→to amount `>= amountMicro`,
  and the same confirmation rule. Development without an RPC records
  `verified: false`; production refuses an empty from/to.
- **Test seams:** `setSettlementVerifier` / `setRefundVerifier`. A deployment
  never sets them.
- RPC calls go through `safeFetchJson` (`src/server/safeOutbound.ts`): https
  public host only, no credentials, no redirects, 8 s timeout, 1 MB cap, URL
  ≤ 2048 chars.

---

## 2. EIP-3009 gasless path (facilitator)

**Modules:** `src/server/x402.ts`, `src/server/apiRouter.ts`,
`src/server/offerReceipt.ts`.

- **Config:** `X402_FACILITATOR_URL` is optional and must pass
  `validateOutboundUrl` (https origin on a public host, no credentials,
  ≤ 2048 chars). Unset, blank, http or private → treated as "no facilitator".
  A trailing slash is stripped.
- **Advertised order:** with a facilitator, the first `accepts` entry is
  standard `exact` + `eip3009` (`extra: { name: "USD Coin", version: "2",
  assetTransferMethod: "eip3009" }`) and the second is `onchain-transfer`
  (`extra` also carries the non-standard `proof` hint). Without a facilitator,
  only `onchain-transfer` is advertised and signed authorisations are refused
  with a 402 explaining no facilitator is configured.
- **Public checkout:** `POST /api/v2/market/checkout` adds `x402Version`,
  `resource` (the order confirm URL) and `accepts` to the 201 body only when a
  facilitator is configured.
- **Confirm / purchase:** `POST /api/v2/market/order/:token/confirm` and
  `POST /api/v1/agent/market/purchase` accept `PAYMENT-SIGNATURE` (or legacy
  `X-PAYMENT`) as well as `{ txRef }` / legacy `x402-payment`.
- **Pre-checks before any facilitator call:** the decoded signed payload is
  matched against quoted terms — `accepted` (when present) must match scheme
  `exact`, network `eip155:8453`, asset USDC (case-insensitive), amount string,
  and `payTo`; `envelope.resource` URL (when present) must equal the offer
  resource URL; `authorization.to` and `authorization.value` must match the
  offer. Any mismatch → 402 `payment_required` without calling the facilitator.
- **Facilitator calls:** `<facilitator>/verify` then `<facilitator>/settle`,
  JSON POST via `safeFetchJson` (10 s timeout, 1 MiB cap, redirects refused).
  - Standard v2 envelope first: `{ x402Version: 2, paymentPayload,
    paymentRequirements }`.
  - Only if the facilitator answers HTTP **400** whose body mentions
    `paymentrequirements`, `missing_payload_or_requirements`, or
    `invalid_request_body`, that endpoint retries once with the older
    `{ x402Version, paymentPayload, resource, accepted }` envelope. `/verify`
    and `/settle` fall back independently.
- **Outcomes:**
  - `/verify` 5xx/network → **503 `payment_unverifiable`**; `isValid !== true`
    or HTTP error → **402 `payment_required`** with a bounded reason (≤300 chars).
  - `/settle` `success !== true` with `errorReason === "settlement_pending"` and
    a valid 32-byte transaction hash → **202 `settlement_pending`**
    (`Retry-After: 5`). Callers store `pendingSettlement` and later retry by
    that hash without asking the buyer to sign again.
  - `/settle` success without a valid 32-byte tx hash → **503**.
  - Only the facilitator's settle response names the transaction hash; a
    client-supplied hash is not trusted on the signed path.
- **Order release still checks Base:** after facilitator success, the order is
  settled through the normal Base receipt verifier using the facilitator's
  transaction hash. Short confirmations store `pendingSettlement.txHash` and
  return `not_final` (202); a retry settles by that hash. A different hash while
  one is pending is **409 `conflict`**.
- **Metered `/api` difference:** `chargeSigned` relies on facilitator
  verify/settle success, the quote match, and the ledger's unique `txHash` replay
  guard. It does **not** re-read the Base receipt; the receipt records
  `method: 'eip3009'`, `confirmations: 1`.
- **Agent boost** uses `x402Charge` + boost activation; **fee payments and
  manual boost/credit confirms do not accept a facilitator signature** — they
  call `verifyUsdcTransfer` directly with a Base `txHash`.

---

## 3. x402 v2 wire protocol, offers and receipts

**Modules:** `src/server/x402.ts`, `src/server/paymentIdentifier.ts`,
`src/server/offerReceipt.ts`.

- Constants: `X402_VERSION = 2`, `X402_NETWORK = "eip155:8453"`, asset USDC,
  decimals **6**, EIP-712 domain `{ name: "USD Coin", version: "2" }`. Amounts
  are decimal strings in micro-USDC (e.g. `20000` = $0.02).
- Headers: `PAYMENT-REQUIRED` (base64 JSON of the 402 body),
  `PAYMENT-SIGNATURE` (v2) and legacy `X-PAYMENT` (v1),
  `PAYMENT-RESPONSE` (base64 JSON settlement receipt).
- 402 responses set `cache-control: no-store`, `access-control-allow-origin: *`
  and expose `PAYMENT-REQUIRED`, `PAYMENT-RESPONSE`. `extensions.bazaar`
  describes input/output for indexers.
- `maxTimeoutSeconds` defaults to 900 (minimum 30); order offers use 1800.
  `payTo` empty → `accepts: []` (never invent a destination).
- `decodePayment` is forgiving about envelope nesting but strict about payload:
  version other than 2 is refused; it recognises EIP-3009 authorization shapes
  (requires a facilitator, otherwise an `unsupported` refusal); otherwise it
  requires `payload.txHash` (or `transaction`) matching
  `/^0x[a-fA-F0-9]{64}$/`. Optional `from`/`payer` must be 40-hex.
- **`x402Charge` order of operations:** empty `payTo` → 503
  `payment_unverifiable`; no payment header → 402 challenge; undecodable → 402;
  signed → `chargeSigned`; onchain → `findByTx` pre-check → `verifyUsdcTransfer`
  → `claimSettled`. A pre-existing or concurrent hash → 402 `payment_reused`.
- **`payment-identifier` extension (only on `GET /api`):** optional
  client-chosen idempotency id, 16–128 printable ASCII (`\x20-\x7e`); module
  memory cache per Durable Object, TTL **1 hour**, max **1000 entries**, oldest
  evicted. Fingerprint binds scheme, network, asset, amount, payTo, resource
  URL, resource path and method. Same id + same terms replays cached
  status/headers/body without touching chain or charging again; same id +
  different terms → **409 `payment_identifier_conflict`**; malformed id → **400
  `invalid_payment_identifier`**. Only successful 200 responses are cached.
- **`offer-receipt` extension:** optional ES256 JWS signed by
  `X402_OFFER_RECEIPT_JWS_KEY` (base64 PKCS#8 P-256; a dedicated signing key,
  **not** a payment wallet key). Malformed/missing key disables the extension
  and `/.well-known/did.json`. Offers appear per `accepts` entry; receipts
  appear in `PAYMENT-RESPONSE` with `{ version, network, resourceUrl, payer,
  issuedAt, transaction? }`. `transaction` is omitted unless
  `X402_OFFER_RECEIPT_INCLUDE_TX=1`. Kid defaults to
  `did:web:x402.website#key-1` (`X402_OFFER_RECEIPT_KID`).
- **Metered `GET /api`:** price **$0.02** (`API_INDEX_PRICE_USD = 0.02`,
  20,000 micro-USDC), resource `https://x402.website/api`, `payTo = X402_PAY_TO`,
  rate 60/min/IP, `GET` and `HEAD`. Sells the market-index JSON document.
  Browser `Accept: text/html` without JSON gets a self-contained HTML paywall.
  200 responses carry `PAYMENT-RESPONSE` and write the ledger row before
  returning. `GET /api/v1` is a 308 redirect to `https://x402.website/api`.

---

## 4. Quotes, expiry, requote, idempotency and replay

**Modules:** `src/server/marketCommerce.ts`, `src/server/apiRouter.ts`.

**Order quote (`POST /api/v2/market/checkout`)**

- Creates an unpaid order: `id` (`ord_` + 12 hex), `token` (`ot_` + 32 hex),
  item snapshot (listingId, handle, title, unitPriceUsd, quantity,
  lineTotalUsd), `buyerEmail` (blank for agent), `buyerKind`, `amountUsd`,
  `currency: "USDC"`, `network: "base"`, frozen `payAddress`, status
  `awaiting_payment`, single-use `challengeNonce` (`nc_` + 24 hex),
  `challengeExpiresAt` = now + **30 minutes**, delivery metadata snapshot,
  optional `requestFields` / `buyerInputs`, optional private fulfilment config,
  optional webhook pair, optional idempotency fields, optional caller hash,
  optional `buyerKeyId`.
- **Quantity** must be a whole number **1–10**.
- **Preconditions:** listing exists, active, not hidden, not a file listing
  without a hosted file; shop exists, not suspended and active within the
  **72-hour activity window** (`shop_inactive`); stock and serial availability
  are checked against live unpaid quotes; shop has a payout address
  (`no_payout_address`); `payAddress` is frozen on the order.
- **Quote TTL is 30 minutes** (`CHALLENGE_TTL_MS`). A live unpaid quote reserves
  its quantity and counts as an open serial quote; expired quotes do not
  reserve and do not hold stock.
- **Requote** (`POST /api/v1/agent/market/orders/:id/requote`): same order, new
  nonce, fresh 30 minutes, re-checks stock/serials. At most **2 renewals**
  (`MAX_QUOTE_RENEWALS = 2`), then the buyer must check out again.
- **Challenge expiry is checked before the chain read.** A transfer broadcast
  before expiry but confirmed after it returns 409 until the seller requotes
  (max 2), then the buyer must check out again. There is no operator release
  route.
- **Unpaid clear:** seller may clear an unpaid quote after **48 hours**
  (`UNPAID_CLEAR_AFTER_MS`) once the payment window has closed and only when
  there is no `txRef` and no `pendingSettlement`. `POST
  /api/v1/agent/market/orders/:id/clear` removes the order row and its snapshot,
  freeing order-book capacity.

**Idempotency-Key (checkout and agent purchase)**

- 16–128 printable ASCII; malformed → 400 `invalid`.
- Scope: checkout `public:<client IP>`; agent purchase `agent:<agentKeyId>`.
- Fingerprint: SHA-256 of canonical JSON of listingId, quantity, buyerKind,
  buyerEmail (blank for agent), webhookUrl, SHA-256 of webhookSecret, and sorted
  `buyerInputs`.
- Same key + scope + terms replays the existing order without creating one or
  reserving stock, **even after quote expiry or sell-out**. Different terms →
  **409 `idempotency_conflict`**. Only a complete key + scope + fingerprint
  triple survives snapshot import.
- A retried legacy `x402-payment` proof for an already-settled order is matched
  by the calling key's own tx hash and frozen listing/quantity/amount terms and
  replayed; a hash that paid another order or different terms stays 409.
- Messages use the same 16–128 printable ASCII rule for `clientMessageId` or
  `Idempotency-Key`.

**Replay protection**

- **Orders:** `reusedBy(txRef, exceptOrderId)` refuses a hash already used by
  another `paid`/`delivered` order; `settle()` reserves both the hash and order
  id in memory before the RPC await and re-checks after (concurrency race fixed).
  A second settle of the same order returns it unchanged; a different hash is
  **409 conflict**. The settled `challengeNonce` is cleared.
- **Metered ledger:** `payments.txHash` UNIQUE plus `INSERT OR IGNORE` and
  read-back; a replayed hash is **402 `payment_reused`**.
- **Boosts/credits:** `BoostStore.hasTxHash` case-insensitive across all quotes;
  activation refuses a duplicate; agent boost also goes through the metered
  ledger claim.

---

## 5. Order states and release

**Modules:** `src/server/marketCommerce.ts`, `src/server/mcp.ts`,
`src/types/marketCommerce.ts`.

**Statuses:** `awaiting_payment`, `paid`, `delivered`, `cancelled`, `refunded`.
No current route produces `cancelled` (legacy rows only); unpaid quotes are
cleared or expire logically. A legacy `cancelled` row settles as a conflict.

**On settlement (`release()`):**

- Service delivery kind (`service`) → status **`paid`** with the listing
  delivery note as `deliverable`; the seller fulfils to `delivered`.
- `text`, `file`, `api_key` → status **`delivered`** immediately with the
  deliverable (text/note, serial, or hosted-file entitlement; `file` with a
  `deliveryFile` sets `deliverable` to `Hosted file: <fileName>` and grants
  `fileDelivery`).
- Stamps once: `amountMicro`, `feeBps`, `feeMicro`, `netMicro` via
  `microSplit(amountMicro, platformFeeBps())`; `settledAt`; `settlement = {
  network, txHash, confirmations, payer, blockNumber, verified, verifiedAt }`.
- Clears `challengeNonce`, deletes `pendingSettlement`, sets `paidAt`,
  `deliveredAt` when delivered.
- Decrements stock (unless unlimited `-1`) and increments `soldCount` on the
  live listing or checkout snapshot.
- **Serial consumption:** live listing serials win; if the listing was deleted,
  snapshot serials are filtered against serials already delivered to other
  settled orders, then shifted. `api_key` with no serial left returns an honest
  "No API key remains…" message (checkout blocks exhausted serials). `text`
  with no serial falls back to the delivery note or a hand-delivery instruction.
- Unpaid quotes expire logically; `pendingSettlement` is an awaiting-payment side
  state for a facilitator-confirmed hash waiting on Base confirmations.

**Seller fulfilment:** `POST /api/v1/agent/market/orders/:id/fulfill` (write
scope) or MCP `fulfill_order`. Only `paid → delivered`; a repeated call on
`delivered` returns the row unchanged (REST answers 201 in both cases). Content
required ≤ 4000 chars, optional note ≤ 500. Emits buyer delivery email and
`order.delivered` webhook only on `paid → delivered`. `POST
/api/v1/agent/market/orders/:id/resend` re-returns the goods.

---

## 6. Refunds and refund requests

**Seller refund:** `POST /api/v1/agent/market/orders/:id/refund` (write scope)
or MCP `refund_order`, body `{ txHash, reason? }`.

- Full-order only. Tx reference ≥ 16 chars (route also runs the chain verifier);
  reason optional ≤ 500.
- Only `paid` / `delivered` orders; an already `refunded` order returns the row
  without another chain read.
- Verifies a USDC transfer from the order's `payAddress` to the buyer's verified
  payer (`settlement.payer` only when `settlement.verified === true`), amount
  `>= order.amountMicro`, required confirmations.
- Refusal: `not_final` → **409** on REST (MCP marks it retryable); other
  verification failures → **400 `invalid`**. The order stays paid/delivered.
- On success: `status: 'refunded'`, `refund: { txHash, reason, at, source:
  'seller-reported', verified, confirmations?, blockNumber?, verifiedAt? }`; an
  open/declined `refundRequest` becomes `approved`; hosted-file entitlement is
  revoked (`accessGranted = false`, `revokedAt`). Settlement, fee and delivered
  goods stay for audit. The refunded order drops out of the sales and fee
  statements. Fires `order.refunded` once on transition.
- **No buyer or seller email is sent on a verified refund.**
- Development without an RPC records `verified: false`; production refuses an
  unverified refund.

**Buyer refund request:** `POST /api/v2/market/order/:token/refund-request`
with `{ reason }` (5–500 chars).

- Allowed on `paid` / `delivered` only; refunded or awaiting-payment refuse
  (409). Open request is idempotent (200); a new request is 201; after
  `declined` the buyer may request again, replacing the declined record.
- New request stores `refundRequest: { id: 'rr_' + 12 hex, status: 'requested',
  reason, requestedAt }`; emails the shop owner (best-effort) and fires
  `order.refund_requested` once. Duplicate open requests are silent.
- Rate limits: 20/min/IP and 10/min/order token.

**Seller decline:**
`POST /api/v1/agent/market/orders/:id/decline-refund-request` (write scope),
optional `{ note }` or `{ reason }` ≤ 500. Only on an open request; already
declined is idempotent; approved/refunded refuse. Sets `status: 'declined'`,
`decidedAt`, optional `decisionNote`; emails the buyer once on transition
`requested → declined`. No webhook event.

**Not implemented:** partial refunds, mediation, buyer escalation.

---

## 7. Platform fee engine and fee ledger

**Modules:** `src/utils/fees.ts`, `src/server/feeLedger.ts`,
`src/server/salesLedger.ts`, `src/server/apiRouter.ts`, `src/server/mcp.ts`.

> **Current state: the platform fee feature is OFF.**
> `PLATFORM_FEES_ENABLED = false` in `src/utils/fees.ts`. That single switch
> is the master control; `PLATFORM_FEE_PERCENT = 1` is kept so the feature can
> be re-enabled without rebuilding it.

**While disabled (`false`):**

- `effectivePlatformFeePercent()` is 0, `feeBps()` is 0, new settlements stamp
  `feeBps: 0`, `feeMicro: 0`, `netMicro = amountMicro`.
- `GET /api/v2/market/fees`, `POST /api/v2/market/fees/pay`,
  `GET /api/v2/admin/fees`, `POST /api/v2/admin/fees` all answer **404
  `not_found`** via `feesRouteUnavailable`.
- MCP hides the `my_fees` tool (20 enabled tools instead of 21).
- Console hides Fees owed / Fee book tabs, fee/net figures and fee settings.
- Older orders with stamped nonzero `feeMicro`/`feeBps` retain those values and
  still sum in `feeStatement`; the displayed `feePercent` is the current
  `feeBps()/100` (0). Re-enabling applies 1% to new sales only.

**When enabled (`true`):** 1% (100 bps); integer micro arithmetic only:
`splitFee` rounds to cents; `feeMicroFor(amountMicro, bps) =
Math.round(amount × bps / 10_000)`; `microSplit` guarantees `feeMicro +
netMicro === amountMicro`. `USDC_DECIMALS = 6`; `usdToMicro` rounds to cents
then × 1,000,000; `microToUsd` truncates micro then rounds to 2 decimals.

**Fee routes (when enabled):**

- `GET /api/v2/market/fees` — signed-in shop: statement, recorded payments,
  `feeAddress = configuredPayTo()` (empty if `X402_PAY_TO` unset).
- `POST /api/v2/market/fees/pay` — outstanding ≤ 0 → paid success; no
  `X402_PAY_TO` → 503 `fee_unavailable`; no `txHash` → 402 with x402 terms for
  the outstanding amount; malformed txHash → 400; a txHash already recorded for
  the handle → 409; verifies Base USDC to `X402_PAY_TO` of at least outstanding
  (`not_final` → 202, failure → 402); records a fee payment for the full
  outstanding with `reference = txHash`.
- `GET /api/v2/admin/fees` — owner: every shop statement sorted by outstanding
  descending, collected total and recorded payments.
- `POST /api/v2/admin/fees` — owner: records an out-of-band payment by
  `handle` + (`amountMicro` or `amountUsd`) + required `reference`, optional
  note / receivedAt; unknown shop 404; overpayment 409; audit-logged.

**Fee ledger (`feeLedger.ts`)** is append-only evidence:
`FeePayment = { id: 'fpm_' + 10 hex, handle, amountMicro, reference, note,
receivedAt }`. `feeStatement` filters `paid`/`delivered` orders with
`settledAt` for the handle, uses the order's stamped `feeMicro` when present
(else computes from gross with the order's `feeBps` or current `feeBps()`), and
computes `outstandingMicro = max(0, feeMicro − paidMicro)` at read time — never
stored. `FeeLedger.add` validates handle, positive integer `amountMicro`
`<= outstandingMicro` (overpayment → `conflict`), non-empty `reference` ≤ 120,
note trimmed ≤ 280. **No address, no destination, no transaction.**

**Sales ledger (`salesLedger.ts`)** is a read-side projection over `paid` /
`delivered` orders with `settledAt`; refunded/cancelled/awaiting excluded. Rows
carry gross/fee/net in micro and USD, `feeBps` (stamped or current), txHash,
network, `verified: order.settlement?.verified === true`, settledAt. Totals sum
micro first and convert last. `GET /api/v2/admin/sales` (owner) returns JSON or
`?format=csv` (header: `settled_at, order_id, listing_id, listing_title, handle,
quantity, buyer_kind, gross_usd, fee_usd, net_usd, amount_micro, fee_micro,
net_micro, fee_bps, tx_hash, network, verified`).

---

## 8. Metered `GET /api` payments ledger

**Module:** `src/server/payments/ledger.ts`.

- One row per settled metered call: `{ id: 'pmt_' + 10 hex, txHash (lowercase),
  route, amountUsdMicro, payer, payTo, method: 'onchain-transfer' | 'eip3009',
  status: 'settled', settledAt (UTC ISO) }`.
- Stored in the `ApiCore` Durable Object's own SQLite (`ctx.storage.sql`), table
  `payments` with `txHash TEXT NOT NULL UNIQUE` and an index on `settledAt`.
  Obsolete `payment_days` rollup table dropped on boot; daily totals computed
  from rows (`GROUP BY substr(settledAt, 1, 10), route`). Rows are never pruned.
  `INSERT OR IGNORE` + read-back resolves concurrent claims.
- `MemoryLedgerStore` is the Node dev/test implementation of the same contract.
  If `storage.sql` is absent in tests, the host logs and uses memory.
- `adoptLegacyReceipts` migrates pre-v11 snapshot `x402.spent` hashes as amount
  0 / payer `''`, preserving the replay guard.
- **Admin route:** `GET /api/v2/admin/payments` (owner), `limit` 1..500 default
  50, `days` 1..365 default 30; returns `count`, `stored`, window `totals`,
  `daily`, `payments`, `verification: settlementMode()`.
- **Marketplace sales are deliberately not in this table** — they are the orders
  projection (`salesLedger`). Ledger writes are SQL, not snapshot state.

---

## 9. Boosts, pricing, assets, credits and the boost watcher

**Modules:** `src/server/boosts.ts`, `src/server/boostAssets.ts`,
`src/server/boostWatcher.ts`, `src/server/apiRouter.ts`.

**Tiers (verified; there is no 72-hour tier — 72 h is the shop activity window):**

| Tier | Hours | Price |
| --- | --- | --- |
| `24h` | 24 | $1 |
| `7d` | 168 | $4 |
| `30d` | 720 | $12 |

**Accepted assets (`BOOST_ASSETS`):**

| Asset | Network | Decimals | Contract | Min |
| --- | --- | --- | --- | --- |
| USDC | Base | 6 | `0x833589fcd6edb6e08f4c7c32d4f71b54bda02913` | $0 |
| ETH | Ethereum | 18 | native | $10 |
| USDT | Ethereum | 6 | `0xdAC17F958D2ee523a2206206994597C13D831ec7` | $10 |
| SHIB | Ethereum | 18 | `0x95aD61b0a150d79219dCF64E1E6Cc01f0B64C4cE` | $10 |
| DAI | Ethereum | 18 | `0x6B175474E89094C44Da98b954EedeAC495271d0F` | $10 |

- ETH and SHIB prices come from Coinbase spot
  (`https://api.coinbase.com/v2/prices/<SYMBOL>-USD/spot`), cached 60 s, 6 s
  timeout, injectable fetcher; BigInt decimal math only (no floats). Stablecoins
  are treated 1:1 with USD (small drift possible).
- **Quote TTL 30 minutes** (`BOOST_QUOTE_TTL_MS`); open quote cap **50**
  (`MAX_OPEN_BOOST_QUOTES` → 503 `capacity`); stale unpaid quotes are marked
  `expired` first; records bounded at **500** (`MAX_BOOST_RECORDS`), trimming
  non-live rows oldest-first and preserving live active boosts.
- Unique exact amounts: a random micro offset disambiguates transfers (1..9999
  for 6-decimal assets; up to 999,999,999 for 18-decimal assets). For USDC the
  offset lands in `paymentUsdMicro`, so a tiny sub-cent overage becomes earned
  credit on activation.
- `publicBoost` strips `payAddress`; the route exposes payment details in a
  separate `payment` object.
- **Boosts are platform revenue, not vendor sales** — no fee split.

**Purchase flows:**

1. **Console quote** `POST /api/v2/market/boosts/quote` (session auth; 10/min
   per shop key). Requires ≥ 1 active listing (409) and `X402_PAY_TO` (else 503
   `boost_unavailable`). Applies credit: `creditApplied = min(credit, tier)`,
   `due = tier − credit`. If `due === 0`, activates immediately with method
   `credit` and no transfer. Otherwise quotes the asset for `due` (USDC) or
   `max(due, $10)` (non-USDC); `creditEarnedMicro = max(0, paymentUsdMicro −
   due)`.
2. **Console poll** `GET /api/v2/market/boosts/:id` (session; owner only).
3. **Manual Base USDC confirm** `POST /api/v2/market/boosts/:id/confirm`
   (session; 20/min per shop key): refuses credit quotes (400) and non-USDC
   quotes (400); requires 64-hex `txHash`; checks awaiting/unexpired + duplicate
   hash; runs `verifyUsdcTransfer` to the quote `payAddress` for `amountMicro`
   (`not_final` → 202; failure → 402 with `PAYMENT-REQUIRED` terms); activates
   with method `human`.
4. **Agent one-call boost** `POST /api/v1/agent/market/boost` (agent write
   scope): builds an x402 offer for the tier price to `X402_PAY_TO`, runs
   `x402Charge` (facilitator or onchain; ledger claim), requires a handle (404)
   and ≥ 1 active listing (409), creates a Base USDC quote and activates with
   method `x402`. Does not apply platform credit.
5. **Watcher auto-confirm** (below).

**Activation (`BoostStore.activate`):** requires valid 64-hex txHash; awaiting
and unexpired (else marks expired); no duplicate hash; if `creditAppliedMicro >
0` the handle must still hold that credit (`conflict` otherwise). Boost window
starts at `max(now, current activeUntil)` and adds tier hours (extends, never
replaces, a live boost). Applies `consumeCredit(creditAppliedMicro)` and
`addCredit(creditEarnedMicro)`. Credit products add `creditAmountMicro` and
never create boost time. Expiry is derived (`endsAt > now`), no timers.

**Platform credit:** per-handle micro-USD ledger; caps
`MAX_CREDIT_MICRO = 1_000_000_000_000` ($1,000,000) per handle and
`MAX_CREDIT_HANDLES = 5000`; `addCredit` silently caps/ignores at cap;
`consumeCredit` floors at 0 and deletes zero entries.

**Prepaid credit packs (`CREDIT_PACKS`; 1 credit = $1):**

| Pack | Price (USDC Base) | Credit | Bonus |
| --- | --- | --- | --- |
| `starter` | $5 | $5 | $0 |
| `growth` | $15 | $18 | $3 |
| `studio` | $30 | $40 | $10 |

- `POST /api/v2/market/credits/quote` (session; 10/min per shop key): needs
  `packId` + `X402_PAY_TO` (503 `credit_unavailable`); creates a quote in the
  same store with `product: 'credit'`, `creditPackId`, `creditAmountMicro`,
  placeholder `duration: '24h'`, unique exact USDC amount on Base.
- `GET /api/v2/market/credits/:id` (session; owner only).
- `POST /api/v2/market/credits/:id/confirm` (session; 20/min per shop key):
  Base USDC txHash confirm; rejects non-credit quotes; verifies to quote
  `payAddress`; adds credit only. Boost confirm refuses credit quotes.
- Public `GET /api/v2/market/boosts` returns `available` (whether
  `X402_PAY_TO` is set), `tiers`, `assets`, `creditPacks`.

**Boost watcher cron (`src/server/boostWatcher.ts`, `worker/index.ts`):**

- Cloudflare cron `* * * * *` calls `scheduled()`, which POSTs
  `POST /api/v2/internal/boost-watch` with `x-internal-action: boost-watch` and
  `x-internal-secret: INTERNAL_ACTION_SECRET`. Missing secret skips with a
  warning; routes answer 404 unless both headers verify (timing-safe).
- Preconditions: `configuredPayTo()` non-empty (else `skipped: no_pay_address`,
  503) and at least one awaiting unexpired boost/credit quote (else
  `skipped: no_pending`, 200).
- **Base USDC scan:** `BASE_RPC_URL` (or `https://mainnet.base.org`),
  `eth_getLogs` for the USDC contract, Transfer topic, `topics[2] = payTo`;
  block window floor = `latest − 2000`; first run starts at the floor; max 500
  logs per scan. Skips hashes already recorded on any boost quote; requires
  exact `matchAwaitingTransfer` match, then `verifyUsdcTransfer` before
  activating with method `watcher`. Any `not_final` holds the cursor before the
  earliest pending block; otherwise advance to `latest` (or last processed log
  block if truncated). An RPC failure leaves the cursor unchanged.
- **Ethereum ERC-20 scan (USDT, SHIB, DAI):** `ETH_RPC_URL` (or
  `https://eth.llamarpc.com`), only when awaiting quotes exist. `eth_getLogs`
  max 500 logs, then `eth_getTransactionReceipt`; receipt must exist, `status
  === '0x1'`, and its own logs must sum a transfer of the same token to `payTo`
  of at least the quoted `amountAtomic` (client logs are not trusted);
  confirmations must meet `SETTLEMENT_CONFIRMATIONS`. A receipt fetch RPC
  failure aborts the scan without moving the cursor; missing receipt/short
  confirmations hold the cursor.
- **Native ETH scan:** only when awaiting ETH quotes; scans at most the latest
  **50 blocks** (`MAX_ETH_BLOCKS_PER_SCAN = 50`) via `eth_getBlockByNumber`; matches `to === payTo`
  and exact atomic `value`; fetches the receipt, requires `status === '0x1'`
  and confirmations; activates. Fetch failure aborts without moving the cursor.
- Separate persisted cursors: `watchLastBlock` (Base), `watchEthLastBlock`
  (Ethereum). Result includes `{ ok, skipped?, latestBlock, ethLatestBlock?,
  scannedBlocks, ethScannedBlocks?, matched, activated, pending, error?,
  assets?: { USDC|ETH|USDT|SHIB|DAI: { matched, activated, pending } } }`.
  Route answers 200 for healthy/no-pending and 503 otherwise.
- Credit packs are matched by the same exact amount and grant credit only.

---

## 10. R2 delivery files, signed downloads and serial keys

**Module:** `src/server/deliveryFiles.ts`, `src/server/marketCommerce.ts`,
`src/server/apiRouter.ts`.

- **R2 binding:** `DELIVERY_FILES` (`x402-delivery-files`). Development without
  the binding falls back to an in-memory bucket only when `isDevelopment()`;
  production returns null and uploads answer **503 `storage_unavailable`**.
- **Upload:** `PUT /api/v1/agent/market/listings/:id/file` (agent write scope;
  ownership checked), JSON `{ fileName, contentType, dataBase64 }`.
  - `fileName` sanitized: strips path and control chars and `"<>|:*?`, max
    **120**; `dataBase64` accepts raw base64 or `data:<mime>;base64,...`; decoded
    bytes non-empty and **≤ 5 MB**; `contentType` normalized to a safe MIME token
    or `application/octet-stream`.
  - Stored under `delivery/<listingId>/<32 hex>` with R2 metadata fileName,
    uploadedAt; SHA-256 kept in `DeliveryFileMeta`; the R2 key never appears in
    public responses. Replacing/deleting prunes the previous object; listing
    delete checks `hasOpenOrders` first (409 "deactivate it instead") and prunes
    the file.
  - `DELETE /api/v1/agent/market/listings/:id/file` detaches the file.
  - Avatar upload uses the same module with different limits (PNG/JPEG/WebP/GIF,
    ≤ 512 KB, `avatars/<handle>/...`, magic-byte/content-type sniffing).
- **Entitlement at settlement:** for `deliveryKind === 'file'` with a
  `deliveryFile`, `grantFileDelivery` creates `accessGranted: true`,
  `accessExpires = now + 30 days`, `downloadCount: 0`, `maxDownloads: 10`, key,
  fileName, contentType, size, sha256. `deliverable` content is
  `Hosted file: <fileName>`.
- **Signed URL:** `signFileDownloadUrl` produces
  `/api/v2/market/download/<orderId>?exp=<unix>&sig=<hex>`; TTL **5 minutes**
  (`DOWNLOAD_URL_TTL_SECONDS`); HMAC-SHA256 keyed by the **order token** over
  `${orderId}.${exp}`; constant-time verification; `exp` digit format and hex
  signature length checked.
- **Public views:** `publicFileDelivery` exposes fileName, contentType, size,
  sha256, accessGranted, accessExpires, downloadCount, maxDownloads,
  downloadsRemaining, revokedAt, lastDownloadedAt and, while live, `downloadUrl`
  + `downloadUrlExpiresAt`. Never the R2 key. `GET
  /api/v2/market/order/:token` returns it; `GET /api/v2/market/order/:token/file`
  answers 302 to the signed path when live, or 404/410 with a reason.
- **Download claim:** `GET /api/v2/market/download/:orderId` calls
  `claimFileDownload` synchronously before reading R2: signature invalid → 403;
  missing → 404; refund/revocation → 410 `revoked`; status not paid/delivered →
  404; 30-day expiry → 410 `expired`; cap reached → 410 `limit`; otherwise
  increments `downloadCount` and records `lastDownloadedAt`. The Worker treats a
  successful download GET as a write so the count is persisted. Response headers:
  exact content type, content length, attachment content-disposition, `no-store`,
  `x-content-type-options: nosniff`, `content-security-policy: default-src
  'none'; sandbox`.
- **Refund revocation:** `refund()` sets `fileDelivery.accessGranted = false`
  and `revokedAt`; later views and claims refuse.
- **Serial keys:** `deliveryKind: 'api_key'` listings sell from `serials`.
  Checkout blocks exhausted serials and open quotes reserve serial units. On
  settlement one serial is shifted and never reused; serials never appear in
  public projections; checkout snapshots let a deleted listing still deliver a
  serial once. A listing with paid orders or live quotes cannot be deleted
  (`hasOpenOrders` → 409).

---

## 11. Automatic fulfilment (JustAnotherPanel / SocialFarmer)

**Modules:** `src/server/shopFulfillment.ts`,
`src/server/justAnotherPanel.ts`, `src/server/apiRouter.ts`,
`src/server/mcp.ts`, `worker/index.ts`.

- **Private listing config:** `Listing.fulfillment = { provider:
  'justanotherpanel', serviceId, quantity, linkField? }`. Never included in
  public listing/order projections; frozen onto the order at checkout.
  `linkField` defaults to `link` and must name a buyer input field (a `url`
  field validated by `validateBuyerInputs` and again by the JAP client).
- **Allowed shop:** only orders whose `order.item.handle` equals
  `justAnotherPanelShopHandle()` — `JUSTANOTHERPANEL_SHOP_HANDLE` (trimmed,
  lowercased) or default **`socialfarmer`**. Other shops are skipped
  (`not_target`).
- **Credential:** `JUSTANOTHERPANEL_API_KEY` (dev alias `JAP_API_KEY`), read
  from env/Worker secret; never stored in the catalog snapshot; never logged;
  any panel error text is scrubbed of the key (`[redacted]`) and capped at 300
  chars. Endpoint `https://justanotherpanel.com/api/v2`.
- **JAP client:** form-encoded POST `{ key, action, ... }`, `application/
  x-www-form-urlencoded`, 15 s timeout, via `safeFetchJson` (https public host,
  no redirects, 1 MiB cap). `japServices()` parses the service catalog;
  `japAddOrder({ serviceId, link, quantity })` validates positive integers and
  an http(s) link with no credentials, 1–500 chars, action `add`, and requires
  a response order id matching `/^[A-Za-z0-9_-]{1,64}$/` and not `"0"`.
  `japOrderStatus(orderId)` is an optional status helper.
- **Error mapping:** HTTP 200 with `{ error }` → `JustAnotherPanelError` code
  `api`, **non-retryable**; HTTP non-OK → `http`, **retryable only for 429 or
  ≥ 500**; network/timeout/refused redirect → `network`/`http`,
  **non-retryable** (an unknown outcome must not be retried because the panel
  has no idempotency key); non-JSON/oversized/malformed → non-retryable.
- **Attempt state (`order.externalFulfillment`):** `{ provider:
  'justanotherpanel', status: 'pending' | 'placed' | 'failed', serviceId,
  quantity, japOrderId?, placedAt?, attempts, lastAttemptAt?, lastError?,
  nextAttemptAt? }`.
- **`autoFulfillPaidOrder(order)` rules:**
  - Skip (`not_target`) if not JAP or not the allowed handle.
  - Skip (`already_delivered`) if delivered and upstream status placed.
  - Skip (`not_paid`) unless status is exactly `paid` — a manually delivered
    order must never trigger a second upstream delivery.
  - Skip (`in_flight`) if the order id is in the in-process set; skip
    (`not_configured`) if no API key; skip (`backoff`) if `nextAttemptAt` is in
    the future.
  - If `externalFulfillment.japOrderId` exists but local delivery did not finish
    (isolate died between upstream order and local delivery), finish delivery
    via `deliverPlacedOrder` without ordering again.
  - Terminal `failed` skips forever (seller handles manually).
  - Missing/invalid buyer link (> 500 chars) or invalid total quantity
    (`fulfillment.quantity × order.item.quantity`, integer ≥ 1) → mark `failed`,
    operator alert, no upstream call.
  - Place one upstream order. On `JustAnotherPanelError`:
    - `retryable && attempt < 5` → status `pending`, `nextAttemptAt = now +
      min(60 min, 5 min × 2^(attempt−1))`.
    - otherwise status `failed`, one operator warning alert.
  - On placed: re-read the current order; write `placed` status with
    `japOrderId` and `placedAt`; if already delivered → warn duplicate; if the
    order changed (e.g. refunded) → alert "upstream order needs cancelling";
    otherwise `deliverPlacedOrder` calls `marketCommerce.fulfill` with content
    naming the JAP order id and quantity and note `Automatic fulfilment via
    JustAnotherPanel`.
- **Post-payment effects (`afterOrderPaid`, mirrored in MCP):** seller new-sale
  email; `order.paid` webhook; `autoFulfillPaidOrder`; if delivered, buyer
  delivery email and `order.delivered` webhook. Every step is best-effort: a
  failure leaves the paid order for the seller and never undoes settlement.
- **Cron sweep:** `POST /api/v2/internal/shop-fulfillment` with
  `x-internal-action: shop-fulfillment` and `x-internal-secret`. If no API key
  → skipped `not_configured`, no heartbeat. If configured →
  `heartbeatIntegratedShop` touches the integrated handle's activity when its
  last activity is at least **1 hour** old (`HEARTBEAT_MIN_AGE_MS = 60 min`),
  keeping it inside the **72-hour** activity window; then finds all `paid`
  orders for the target shop and attempts each sequentially.
- **Static sample assets:** `public/images/socialfarmer/*.svg` (14 assets:
  logo, 10 listing cards, 3 "Sample:" cards), plain SVG with `<title>`/`<desc>`,
  not referenced by server code; usable as listing `imageUrl` at
  `https://x402.website/images/socialfarmer/<file>.svg`.

---

## 12. Order emails and merchant webhooks

**Modules:** `src/server/orderMail.ts`, `src/server/orderWebhooks.ts`,
`src/server/apiRouter.ts`, `src/server/mcp.ts`.

**Order emails (all best-effort via `sendBestEffort`; failures log
`[order-mail]` and never undo a settled order or API answer):**

| Email | Trigger | Notes |
| --- | --- | --- |
| `sendOrderReceipt` | settlement (public confirm, agent purchase, MCP `confirm_order`) | Buyer; order id, title × qty, USD, network, txRef, order URL. No payout address. |
| `sendOrderDelivered` | seller fulfil / auto-fulfil | Buyer; deliverable content capped 2000 chars, note, amount, network, order URL. |
| `sendSellerNewSale` | settlement | Seller; never includes the buyer order token; console link uses `?order=<id>`. |
| `sendSellerRefundRequested` | new buyer refund request | Seller; request id, reason, amount, order id, console link; never the buyer token. |
| `sendBuyerRefundDeclined` | seller decline transition | Buyer; optional decision note and order URL. |

- Seller email resolution: handle `ownerKeyId` → agent key → `accountId` →
  account email; missing links skip cleanly.
- HTML wraps plain text with escaping. Buyer messages carry the order-token
  link; seller messages never carry the buyer's order token.
- A verified refund sends **no** email.

**Merchant webhooks (`deliverOrderWebhook`):**

- Events: `order.paid`, `order.delivered`, `order.refunded`,
  `order.refund_requested`.
- Configured at checkout / agent purchase / MCP checkout with `webhookUrl` +
  `webhookSecret` **together**: URL https, 1–2048 chars, no userinfo, public
  host validated (`checkWebhookHost`); secret 16–256 chars. Supplying only one
  → 400. Stored privately on the order; never returned in public projections.
- Delivery: JSON POST `{ id: 'evt_' + 16 hex, type, createdAt, data }`, where
  `data` is `publicOrder(order, true, { includeBuyerEmail: true })` (includes
  deliverable, buyer email, requestFields/buyerInputs, settlement, refund,
  fileDelivery metadata; never webhookSecret or R2 key).
- Headers: `Content-Type: application/json`, `Merchant-Signature:
  t=<unix seconds>,v1=<hmac-sha256 hex>`, `Request-Id: req_<16 hex>`.
  Signature = HMAC-SHA256(secret, `${timestamp}.${rawBody}`) hex.
  `verifyMerchantWebhook` accepts only a canonical header with one `t` and one
  `v1`, 64 lowercase hex, numeric timestamp within default **300 s** tolerance,
  constant-time compare.
- Transport: `fetch` with `redirect: 'manual'`; timeout default **5000 ms**;
  any 3xx/opaqueredirect refused as undelivered; non-2xx, network error,
  timeout undelivered; never throws; no retries, no outbox, no response-body
  read, no persisted delivery state. Events fire only when both URL and secret
  exist; duplicate open refund requests are silent; seller decline writes no
  webhook event.

---

## 13. Telegram, operator alerts, mailer and support inbox

**Modules:** `src/server/telegram.ts`, `src/server/ops.ts`,
`src/server/mailer.ts`, `src/server/inbox.ts`, `src/server/shopMessages.ts`.

**Owner-only Telegram analytics bot (`POST /api/telegram/webhook`):**

- Not in OpenAPI/API catalog. Security gates: (1)
  `X-Telegram-Bot-Api-Secret-Token` must match `TELEGRAM_WEBHOOK_SECRET` in
  constant time, else 403 before parsing; (2) update must parse as `message`
  (text) or `callback_query`, else 400; (3) owner-only: `from.id == owner id`,
  `chat.type === "private"`, `chat.id == owner id` (owner id overridable via
  `TELEGRAM_OWNER_ID`, default compiled in code) — anything else returns 200
  `{ ok: true, ignored: true }` with zero Telegram API calls; (4)
  `TELEGRAM_BOT_TOKEN` required after authorization, else 503
  `telegram_not_configured`.
- Commands: `/start`, `/analytics`, `/menu` (main dashboard, 7d), `/reports`
  (reports submenu), `/messages` (platform inbox submenu), `/help`; anything
  else → help. Inline callbacks: `menu:reports`, `menu:messages`,
  `menu:main:<7d|30d|all>`, `menu:refresh:<view>[:<window>]`; callback queries
  answered first, then `editMessageText` ("message is not modified" treated as
  success; other edit failure falls back to `sendMessage`).
- Data: account totals, RUM visitors/pageviews (7d/30d/all, degrades
  gracefully), settled count/gross from orders, delivered/awaiting counts,
  latest reports, latest platform inbox. Plain text only (`parse_mode` never
  set), whitespace collapsed, per-field truncation, total capped 4096 chars.
  Bot token never logged or returned; API failures return 502 `telegram_failed`
  with a sanitized warning. `callTelegram` posts to
  `${apiBase}/bot${token}/${method}` with 8 s timeout.

**Operator alerts (`ops.notifyOperator`):** best-effort, never throws. If
`TELEGRAM_BOT_TOKEN` and `TELEGRAM_OWNER_ID` are set, POST `sendMessage` via
`safeFetchText` (https public host, redirects refused, 10 s timeout, 1 MiB cap,
text capped 3500 chars, no `parse_mode`); else email to `OPS_ALERT_EMAIL` ||
`PLATFORM_ADMIN_EMAIL` || support address, severity-prefixed subject,
HTML-escaped `<pre>` body. Returns `{ ok, transport: 'telegram' | 'email' |
'none', error? }`. Used by shop fulfilment and backup failures.
`requestIdFor` / `attachRequestId` add `x-request-id` to every response.

**Mailer (`mailer.ts`):** config read per call — `CLOUDFLARE_ACCOUNT_ID`,
`CLOUDFLARE_EMAIL_TOKEN` (fallback `CLOUDFLARE_API_TOKEN`), `MAIL_FROM`,
`MAIL_FROM_NAME`, `MAIL_REPLY_TO`. Transport choice:

1. Test-injected `setMailTransport` override.
2. Workers `send_email` binding `EMAIL` when present and sender valid.
3. Cloudflare Email Sending REST
   `https://api.cloudflare.com/client/v4/accounts/<id>/email/sending/send`
   when account + token + valid sender exist.
4. Development console transport (logs masked line).
5. Production with no config: fails closed (`mailer_not_configured`,
   non-retryable) → callers surface 502 `mail_failed`.

REST payload `{ to, from: { address, name? }, subject, html, text, reply_to? }`,
`Authorization: Bearer <token>`, 8 s timeout, up to 2 attempts (retry once on
network failure, 429, or 5xx with 400 ms × attempt backoff; other 4xx not
retried). Errors use fixed codes (`http_<status>`, `network_error`,
`send_failed`, `mailer_not_configured`, `invalid_recipient`) and never include
provider bodies, tokens or recipients. Binding uses `from: { email, name? }` and
`replyTo`. Subject strips CR/LF and is capped 200 chars; recipient validated
before any network call; HTML escaped; logs masked addresses only. Templates:
`renderVerificationEmail` (code omitted from subject; expiry 10 min default) and
`renderReportEmail`.

**Inbound support inbox (`inbox.ts`, `worker/index.ts`):**

- Worker `email()` hands raw RFC 822 to the Durable Object `/__inbox`
  (`x-inbox-to`), which parses and stores; repeated deliveries dedupe by
  Message-ID; failure throws so Email Routing retries.
- Parser: header unfolding, RFC 2047 encoded words, MIME text/plain preferred
  over text/html, HTML-to-text, quoted-printable/base64 decoding; attachments
  are dropped (only readable text kept; `[no readable text part]` when none);
  body capped **8000** chars with truncation marker; subject capped **200**;
  raw size recorded.
- Store cap **120** messages (oldest evicted); list omits bodies and returns
  160-char excerpts; unread counts inbound unread only; opening a detail marks
  the whole thread read, list does not.
- `threadId` deterministic from normalized contact + subject with
  `Re:/Fwd:/Fw:/Aw:/Sv:` stripped and whitespace collapsed; outbound replies
  stored with `direction: 'outbound'`, `read: true`.
- Owner-only routes: `GET /api/v2/admin/inbox`, `GET /api/v2/admin/inbox/:id`,
  `POST /api/v2/admin/inbox/:id/read` (`thread: true` option), `DELETE
  /api/v2/admin/inbox/:id`, `POST /api/v2/admin/inbox/:id/reply` (text ≤
  20,000; subject default `Re: <original>`; `replyTo: supportAddress(...)`; mail
  failure → 502 `mail_failed`; stores outbound reply on success), `POST
  /api/v2/admin/inbox/:id/sent-copy` (records an out-of-band reply without
  sending), `POST /api/v2/admin/notify` (announcement: subject + text required,
  text ≤ 20,000; skips accounts with `announcementsOptOut === true`; returns
  `recipients`, `sent`, `failed`, `transport: configured|unconfigured`; audit
  logged). All admin inbox/reply/notify routes require platform owner and write
  admin audit entries.
- `supportAddress()` falls back to `support@x402.website`, overridable with
  `PLATFORM_SUPPORT_EMAIL`; `PLATFORM_ADMIN_EMAIL` overrides the owner account.
- Email preferences: `POST /api/auth/email-preferences` updates
  `announcementsOptOut`; transactional mail always sends.

**Shop messages (`shopMessages.ts`, brief):** bounded threads (`MAX_THREADS =
1000`, 100 messages/thread, body 1–2000, name ≤ 80, email ≤ 200, IDs ≤ 64).
One review per order token; reviews gated by order status (listing review:
delivered; shop review: paid or delivered); shop review cap 2000. Routes:
`POST /api/v2/market/shop/:handle/messages`, `GET/POST
/api/v2/market/messages/:token`, `POST .../block`, `GET/POST
/api/v2/market/order/:token/messages`, and seller routes under
`/api/v1/agent/market/messages*`. Blocking is offered by either side; only the
blocker can unblock; blocked threads refuse new messages from both sides.
Notification emails are best-effort and never expose raw buyer emails in
seller-facing receipts. Top-nav bell (`GET /api/auth/notifications`) reports
unread shop messages, open refund requests, paid orders awaiting fulfilment and
owner inbox unread count — counts only.

---

## 14. Outbound URL / SSRF safety

**Modules:** `src/server/safeOutbound.ts`,
`src/server/marketCommerce.ts` (`checkWebhookHost`), `orderWebhooks.ts`,
`boostAssets.ts`, `mailer.ts`, `telegram.ts`.

- Configured URLs must be `https`, ≤ 2048 chars, no embedded credentials,
  non-empty hostname, and a **public host**.
- Blocked: IPv4 literals in 0/8, 10/8, 100.64/10, 127/8, 169.254/16 (cloud
  metadata), 172.16/12, 192.0.0/24, 192.0.2/24, 192.168/16, 198.18/15,
  198.51.100/24, 203.0.113/24, 224/4 multicast, 240/4 reserved; non-global IPv6
  (6to4, Teredo, documentation, benchmarking, ORCHID, 3fff::/20, ULA,
  link-local, multicast, IPv4-mapped; only 2000::/3 global unicast allowed);
  local/internal names (`localhost`, `local`, `internal`, `home.arpa`,
  `metadata.google.internal`, `instance-data` and subdomains) and any
  single-label hostname. Trailing DNS root dots are stripped; malformed IPv6
  brackets and invalid IPv4 rejected. Node's URL parser normalizes
  decimal/octal/hex IPv4, so those obfuscations are caught.
- `safeFetchText` / `safeFetchJson`: `redirect: 'manual'`, any 3xx/opaqueredirect
  → `OutboundError('redirect')`; abort timeout (default 10 s; callers use 8 s
  RPC, 6 s price, 15 s JAP, 5 s webhook, 10 s facilitator); response capped at
  `MAX_RESPONSE_BYTES = 1 MiB`; typed errors `invalid_url`, `redirect`,
  `too_large`, `timeout`, `network`.
- Used for Base/Ethereum RPC, facilitator calls, JAP, operator Telegram alerts,
  Coinbase spot fetch, mailer (fixed host) and Telegram Bot API (fixed/injected
  base). Order webhooks prevalidate the URL at checkout and deliver with raw
  `fetch` (manual redirect refusal, 5 s abort, status-only check, no body-size
  cap since the body is ignored, no send-time re-validation).
- **Known limitation:** DNS resolution is not pinned/checked; a public hostname
  resolving to a private IP at call time is out of scope of the synchronous host
  check. Webhooks mitigate this by refusing redirects.

---

## 15. Key configuration and secrets (names only — never values)

Set secrets as Worker secrets (`npx wrangler secret put <NAME>`); never commit
real values, personal emails, private keys or deployment identifiers.

| Category | Names | What they gate |
| --- | --- | --- |
| Platform destination | `X402_PAY_TO` | Sole platform address for metered `/api`, boosts, credits, fee pay; must match `^0x[a-fA-F0-9]{40}$`; invalid = unset |
| Settlement RPC | `BASE_RPC_URL`, `SETTLEMENT_CONFIRMATIONS`, `ETH_RPC_URL` | Base/Ethereum reads, confirmation depth (default 3) |
| Facilitator / x402 extensions | `X402_FACILITATOR_URL`, `X402_OFFER_RECEIPT_JWS_KEY`, `X402_OFFER_RECEIPT_KID`, `X402_OFFER_RECEIPT_INCLUDE_TX` | EIP-3009 gasless path, signed offers/receipts, DID document |
| Storage | `DELIVERY_FILES` (R2 binding) | Hosted delivery files, avatars, backups |
| Mail | `MAIL_FROM`, `MAIL_FROM_NAME`, `MAIL_REPLY_TO`, `EMAIL` (binding), `CLOUDFLARE_ACCOUNT_ID`, `CLOUDFLARE_EMAIL_TOKEN` (fallback `CLOUDFLARE_API_TOKEN`) | Transactional email transport |
| Owner / support / ops | `PLATFORM_ADMIN_EMAIL`, `PLATFORM_SUPPORT_EMAIL`, `OPS_ALERT_EMAIL`, `APP_URL` | Owner-only admin gate, support mailbox, operator alerts, email footer |
| Telegram | `TELEGRAM_BOT_TOKEN`, `TELEGRAM_WEBHOOK_SECRET`, `TELEGRAM_OWNER_ID`, `TELEGRAM_WEBHOOK_URL` (setup CLI) | Owner-only bot, alert fallback, webhook check |
| Auto-fulfilment | `JUSTANOTHERPANEL_API_KEY` (alias `JAP_API_KEY`), `JUSTANOTHERPANEL_SHOP_HANDLE` (default `socialfarmer`) | JAP client and the single shop handle allowed to use it |
| Internal cron | `INTERNAL_ACTION_SECRET` | Guards `POST /api/v2/internal/boost-watch` and `/shop-fulfillment`; cron skips when unset; routes 404 |
| Analytics (owner bot) | `CLOUDFLARE_ANALYTICS_API_TOKEN`, `CLOUDFLARE_RUM_SITE_TAG` | RUM visitors section in the Telegram dashboard |
| Runtime / demo | `NODE_ENV`, `SEED_DEMO_DATA`, `RESET_DEMO_DATA`, `STAGING_SEED_DEMO`, `STAGING_DEMO_INACTIVE` | Dev vs production behavior, demo seed/purge |
| Legacy / unused | `NOWPAYMENTS_*` | Documented XMR boost rail only; no active code references |

Notes:

- `X402_PAY_TO` unset: `/api` 503 `payment_unverifiable`; boost quote 503
  `boost_unavailable`; credit quote 503 `credit_unavailable`; fee pay 503
  `fee_unavailable`; watcher skips; public boosts `available: false`. Marketplace
  sales still work using each seller's payout address.
- `INTERNAL_ACTION_SECRET` is not listed in `.env.example`; it must be set as a
  Worker secret for the cron jobs to run.
- Missing `TELEGRAM_WEBHOOK_SECRET` → webhook always 403; missing
  `TELEGRAM_BOT_TOKEN` → authorized webhook 503 and alerts fall back to email.
- Missing `JUSTANOTHERPANEL_API_KEY` → auto-fulfil and sweep skip
  `not_configured`; no heartbeat.
- CORS: 402 responses set `access-control-allow-origin: *` and expose headers,
  but there is no `OPTIONS` preflight handler in this tree.

---

## 16. Limits and state machines (quick reference)

**Order state machine**

```
createOrder → awaiting_payment (nonce, 30-min expiry, live quote reserves stock/serials)
   ├─ requote (≤2) → same order, new nonce, +30 min
   ├─ expiry → still awaiting_payment; no reservation; clearable ≥48 h
   ├─ clearUnpaidOrder (≥48 h, window closed, no txRef/pendingSettlement) → row removed
   ├─ settle + verifier ok: service → paid; text/file/api_key → delivered
   │     (stamp amount/fee/net/bps; nonce cleared; stock/serial consumed)
   ├─ not_final → 202; payment_required → 402; conflict/expired/replayed → 409
   ├─ paid ─ seller fulfill ─→ delivered
   ├─ paid/delivered ─ buyer refund-request ─→ refundRequest=requested
   │     requested ─ decline ─→ declined (buyer may request again)
   │     requested/declined ─ verified seller refund ─→ approved
   └─ paid/delivered ─ verified seller refund ─→ refunded
         (settlement/fee/goods retained; file entitlement revoked)
```

**Refund request:** `undefined → requested (201, email seller, webhook once)`;
`requested → declined (200, email buyer once)`; `declined → requested (new id)`;
`open/declined → approved` on verified refund; `approved`/`refunded` refuse new
requests (409). Duplicate open request returns existing (200) silently.

**Boost/credit quote:** `awaiting_payment → active` via `activate` (human
confirm, watcher, x402, credit) or `activateWithCredit` (zero amount due);
`awaiting_payment → expired` when TTL passes or activation is attempted late.
Active boost expires by derived `endsAt`; active credit quote has no
`startsAt`/`endsAt`.

**Auto-fulfilment:** `(none) → pending` (retryable 429/5xx, attempts < 5,
`nextAttemptAt` set) → `pending` until attempt 5 → `failed`; or `(none)/pending
→ placed` + `marketCommerce.fulfill` → order delivered; `(none)/pending →
failed` for missing link/bad quantity, explicit API error, unknown network
outcome, malformed response or retries exhausted. `failed` is terminal for the
cron; the paid order stays for manual seller fulfilment.

**Top limits** (full table in the reference):

- Order quantity 1–10; quote TTL 30 min; requote max 2; unpaid clear ≥ 48 h.
- Open unpaid orders 100; per caller 5; total orders 2000 (503 `capacity`).
- Delivery file ≤ 5 MB; avatar ≤ 512 KB; file entitlement 30 days / 10
  downloads; signed URL TTL 5 min.
- Boost tiers 24h $1 / 7d $4 / 30d $12; quote TTL 30 min; open quotes 50;
  records 500; non-USDC minimum $10; credit cap $1,000,000 per handle / 5000
  handles; credit packs $5→$5, $15→$18, $30→$40.
- Watcher: Base floor 2000 blocks, 500 logs/scan; native ETH 50 blocks/scan;
  `SETTLEMENT_CONFIRMATIONS` default 3.
- JAP: 5 attempts, 5 min doubling capped 60 min; heartbeat age 1 hour; shop
  activity window 72 hours.
- Webhook timeout 5 s; signature tolerance 300 s. Mail: 8 s timeout, 2 attempts.
- Messages: 1000 threads, 100 messages/thread, body 1–2000. Inbox: 120 messages,
  body 8000 chars, subject 200. Reviews: body 1000, author 60, rating 1–5, one
  per order token, 2000 shop reviews.
- Rate limits (per 60 s): checkout 20/IP; confirm 20/IP + 10/token; order read
  120/IP; refund request 20/IP + 10/token; reviews 10/IP + 3/token; messages
  10/IP, 30/shop, 10/thread; boost quote 10/key, confirm 20/key; credit quote
  10/key, confirm 20/key; `/api` root 60/IP; reports 5/IP; heartbeat 30/key;
  my-shop write 60/key.
- Plans: free 10 products / 10 listings / 1 handle / 60 req/min; pro 250 / 250 /
  3 / 600.
- Snapshot: 110 KiB compaction budget, 128 KiB Durable Object storage limit,
  warn over 100 KiB. Public-writable sections trim oldest-first; auth, shops,
  listings, orders, fee payments, boosts, OAuth are never trimmed.

**Failure cheat sheet:**

| Situation | Result |
| --- | --- |
| Missing/invalid `X402_PAY_TO` | `/api` 503; boosts/credits/fee pay 503; watcher skips; seller sales unaffected |
| RPC unreachable/private/redirect/oversized | Settlement refuses; watcher leaves cursor unchanged; order stays unpaid |
| Underpaid / wrong token / wrong recipient / failed tx | 402 `payment_required`; no goods, no stock/serial change |
| Fewer than required confirmations | 202 `not_final` (orders/refunds/boost/credit/fee confirm); metered `/api` 402 |
| Repeated tx hash across orders | 409 `conflict`; metered `/api` 402 `payment_reused`; boost/credit 409 |
| Expired quote | 409 `conflict` (requote ≤ 2 for orders); boost/credit confirm 409 |
| Concurrent confirms | In-process reservation; second gets 409; one release |
| Order book full / open quote cap | 503 `capacity`; settled rows never pruned |
| Snapshot write fails | 503 `storage_unavailable`; no misleading 2xx |
| Mail down/unconfigured | Order mail/webhooks swallowed/logged; auth mail 502 `mail_failed`; production never fakes delivery |
| Facilitator 5xx/down | 402/503 `payment_unverifiable`; onchain `accepts` remains; pending → 202 `Retry-After: 5` |
| JAP 429/5xx | Stays `paid` + `pending`, cron retries ≤ 5 with backoff |
| JAP explicit error / unknown network / malformed | `failed`, operator alert, no automatic retry |
| JAP key missing | Auto-fulfil/sweep skipped; no heartbeat |
| Refund verification fails | 400 `invalid` (409 `not_final`); order stays paid/delivered |
| Download expired/refunded/capped/invalid | 410 `expired`/`revoked`/`limit`, 404 missing, 403 signature |

---

## 17. Safety notes

- **No custody, no platform payouts.** The platform holds no buyer funds,
  operates no deposit address or payout queue, and has no module that can send
  seller or refund money. Marketplace funds move buyer → seller payout address;
  refunds are seller → buyer transfers verified on Base; platform revenue goes
  directly to `X402_PAY_TO`.
- **No real funds in tests.** Every chain/RPC test stubs fetch or injects a
  verifier; test hashes/addresses are fabricated; boost price fetchers, JAP
  fetcher, mail transport, Telegram fetch and ledger backends are injected or
  seamed. There is no live RPC, private key or real payment credential in the
  repository. Demo seed data uses an obviously fake address and
  `demo_seed_settlement` with `verified: false`; `SEED_DEMO_DATA=0` in
  production.
- **Secret hygiene.** JAP key is read from env/secret, never stored in
  listings/snapshots, and scrubbed from errors (`[redacted]`, 300-char cap).
  Mailer never returns provider bodies/tokens/recipients in errors and logs
  masked addresses. Telegram token/webhook secret are never logged or returned.
  Webhook secrets are stored privately, hashed into idempotency fingerprints,
  and verified in constant time. `X402_OFFER_RECEIPT_JWS_KEY` is a dedicated
  P-256 signing key; the DID document exposes only the public JWK.
  `INTERNAL_ACTION_SECRET` guards internal routes with hash-then-timing-safe
  comparison.
- **One transfer buys one thing.** Order replay is guarded across orders and
  serialized around the chain await; metered payments use a SQLite UNIQUE hash;
  boosts/credits reject duplicate hashes; serials are consumed once; hosted-file
  downloads are capped and revocable.
- **Read-only source.** Nothing in the source repository needs to be modified
  to use this skill.

---

## 18. References, sibling skills and atlas

- **Full reference:** [references/payment-reference.md](references/payment-reference.md)
  — feature matrix, routes, state machines, limits, failure matrix, env var
  names, file-by-file list, safety and known gaps.
- **Sibling skills:**
  - [x402-buyer-marketplace](../x402-buyer-marketplace/SKILL.md) — browsing,
    checkout, order tracking, downloads, reviews and buyer messaging.
  - [x402-seller-studio](../x402-seller-studio/SKILL.md) — opening a shop,
    profile, payout, listings, orders, deliveries and boosts from the console.
  - [x402-agent-commerce](../x402-agent-commerce/SKILL.md) — HTTP 402, REST,
    MCP tools, OAuth, discovery docs and machine buying.
  - [x402-platform-ops](../x402-platform-ops/SKILL.md) — Worker + Durable
    Object, console/admin, analytics, security, staging, tests and deploy.
  - [x402-file-atlas](../x402-file-atlas/SKILL.md) — complete file map of the
    repository (docs atlas).
- **Public entry points:** [https://x402.website](https://x402.website),
  `/docs`, `/openapi.json`, `/llms.txt`, `/.well-known/x402.json`,
  `/auth.md`.
