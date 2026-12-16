# Order / pay-later test results

Last run: 2026-12-16 (local, disposable MongoDB 8.2.6 single-node replica set `rs0` on
`127.0.0.1:27419`; nothing deployed, no production API or database touched).

Branches verified: backend `feat/pay-later-orders` @ `6d4dfd7`, frontend `feat/pay-later-orders`
@ `d5a148a`.

## Summary

| Suite | Result | Notes |
|-------|--------|-------|
| Backend unit (`npx vitest run`) | PASS 241/241 (21 files) | Includes `payLaterOrders.test.js`, `env.test.js` |
| Backend live `payLaterOrders.live.test.js` (new) | **PASS 9/9** | Place → persist → retrieve → cancel/restore → fulfil on a real replica set |
| Backend live `commerce.live.test.js` | 18/21 | 3 failures **pre-existing** on `7ea4edd` (before pay-later), identical messages |
| Backend live, full (`vitest.live.config.js`) | 120 pass / 4 fail / 2 skip (126) | All 4 failures + `productMedia` setup failure reproduce on `7ea4edd` |
| Index migration (`prepare-storage.mjs`) from pre-feature DB | PASS | `--apply` ends "Authentication, catalogue and commerce storage verified" |
| Playwright `pay-later-order.spec.js` (`E2E_PAY_LATER=1`) | **PASS** (desktop-1440) | Real browser checkout + admin fulfilment; mobile/tablet skipped by design (stock-consuming journey runs once) |
| Frontend client checkoutGate / checkoutLayout / phase12Checkout | PASS 17/17 | |
| Frontend admin ordersAndReconciliation | PASS 6/6 | |

## Bugs found by the live run and fixed (backend)

1. **`ecacf03` — sparse `orderNumber` index broke commerce readiness.** `CommerceOrder.orderNumber`
   was indexed `{ unique, sparse }` (declared twice). `checkCommerceStorage()` and
   `prepare-storage.mjs` both reject sparse indexes, so on a correctly migrated replica set the
   commerce storage check returned `false`. Effect if shipped: after the documented index
   migration, `prepare-storage --apply` ends with `Storage verification failed` and the entire
   customer commerce surface (`/me/cart`, addresses, orders, placement) returns 503. Fixed by using
   the codebase's `partialFilterExpression: { orderNumber: { $type: 'string' } }` convention.
   - Before: `commerce.live.test.js` → `Error: Phase 17 live tests require a disposable replica set with declared indexes` (21 skipped).
   - Before: `1690a7d` `prepare-storage.mjs --apply` on a pre-feature DB → `Storage verification failed`, exit 1.
   - After: `prepare-storage.mjs --apply` → `Authentication, catalogue and commerce storage verified`; second `--plan` shows all indexes present.
2. **`798b932` — customer cancellation required a body for every order.** The route validated
   `{ reason }` as mandatory, so sandbox cancellations without a body returned 400 before the
   ownership (404) and state (409) checks. Regressed two existing live tests. Body is now optional
   (same shape as the admin route); the service still requires a reason for pay-later orders (409).

## Commands and outputs

Disposable replica set (no `--fork`; macOS build rejects it):

```
~/.cache/mongodb-binaries/mongod-arm64-darwin-8.2.6 --replSet rs0 --bind_ip 127.0.0.1 \
  --port 27419 --dbpath /tmp/ayra-paylater-rs.XXXX --logpath .../mongod.log
# replSetInitiate via driver → { ok: 1 } … PRIMARY rs0
```

Live tests (Atlas `MONGODB_URI` from `backend/.env` explicitly unset; the harness only accepts a
loopback `_test` URI and creates a random `paylater_<uuid>_test` database):

```
cd backend
env -u MONGODB_URI MONGODB_TEST_URI=mongodb://127.0.0.1:27419/paylater_live_test \
  npx vitest run --config vitest.live.config.js \
  src/tests/live/payLaterOrders.live.test.js src/tests/live/commerce.live.test.js --reporter=verbose

 ✓ payLaterOrders › fails closed with the flag off: no quote, no order, no stock movement
 ✓ payLaterOrders › keeps demonstration stock non-payable even with pay-later on
 ✓ payLaterOrders › persists a confirmed pay-later order, commits stock and replays one idempotent key
 ✓ payLaterOrders › lets only the owner and an administrator retrieve the persisted order
 ✓ payLaterOrders › restores committed stock exactly once on customer cancellation with a reason
 ✓ payLaterOrders › lets an administrator cancel during processing and restore stock, but not after shipping
 ✓ payLaterOrders › fulfils pay-later orders through prepare, pack, ship and deliver without restocking
 ✓ payLaterOrders › prevents overselling and allocates distinct order numbers under concurrency
 ✓ payLaterOrders › rejects an expired pay-later quote without moving stock
 × commerce › requires a customer session and fails closed in production … (pre-existing: expected 503, got 401)
 × commerce › resolves an existing bag on a new device … (pre-existing: unexpected `display` on mutation)
 × commerce › keeps live query counts constant … (pre-existing: validation 6 queries, expected 4)
 Tests  3 failed | 27 passed (30)
```

Mutation check (assertions bite): temporarily making `restore` a no-op in `reservations.js`
→ `2 failed | 7 passed` (both cancel/restore tests); file reverted, `git diff` empty.

Full live suite: `env -u MONGODB_URI MONGODB_TEST_URI=mongodb://127.0.0.1:27419/fulllive_test npx vitest run --config vitest.live.config.js`
→ `Test Files 3 failed | 11 passed (14)`, `Tests 4 failed | 120 passed | 2 skipped (126)`.
Baseline `7ea4edd` worktree, same files: `vercelHandler` "expected 503, got 401" at line 245 and
`productMedia` `import-catalogue.mjs` setup failure reproduce identically.

### What the live pay-later suite proves (MongoDB documents read back directly)

- **Persistence:** `commerceorders` document with `sandbox:false`, `paymentMethod:'pay_later'`,
  `orderState:'confirmed'`, `paymentState:'pending'`, `amountPaidPaise:0`,
  `fulfilmentState:'unfulfilled'`, `shippingConfirmation/taxConfirmation:'pending_team'`,
  `reservation.state:'committed'`, integer-paise totals (500000), contact/address snapshot,
  audit `['placed','confirmed']`, `orderNumber` `AJ-YYYYMMDD-0001`; quote `consumedAt` set;
  exactly one order per quote under concurrent same-key retries; a different quote with a used
  key → 409; reused quote → 409.
- **Admin retrieval:** `GET /admin/orders/:id` (contact, address, reservation, audit),
  list by `orderNumber`, `q` (order number and case-insensitive email), `id`,
  `paymentMethod=pay_later&orderState=confirmed` (list omits PII), `/stats`
  `payLaterPaymentPending`, admin notes. Customer sees own order via `/me/orders[/:id]`
  (no audit); other customer 404; customer cookie on admin route 401.
- **Inventory:** place commits stock (`5 → 3` available for qty 2, reserved stays 0);
  customer cancel without reason → 409 with no stock change; with reason → `1 → 4`
  (restored once even when repeated; `reservation.state:'released'`); admin cancel
  during `processing` restores `1 → 2`; customer cancel after `prepare` → 409; admin cancel after
  `ship` → 409; delivered order keeps stock committed; stock 1 with two concurrent buyers →
  `[201, 409]` and `0/0`; five concurrent orders → five distinct order numbers, sequence counter
  equals pay-later order count; expired quote (16 min) → 409, no stock change.
- **Fail-closed:** flag off → quote `incomplete`, `POST /orders` 503, zero quotes/orders; sandbox
  payment initiation on a pay-later order → 503; demonstration stock with flag on stays
  `incomplete` with `COMMERCIAL_PURCHASING_DISABLED`.

### Playwright (real browser, isolated servers)

Playwright's default `webServer` runs `npm run dev --prefix ../backend`, which loads
`backend/.env` (Atlas). It was **not** used; servers were started manually and reused:

```
# isolated fixture DB (script refuses anything except a loopback _test URI)
cd backend && env -u MONGODB_URI MONGODB_TEST_URI=mongodb://127.0.0.1:27419/paylater_e2e_test \
  node scripts/seed-pay-later-e2e.mjs /tmp/ayra-pay-later-fixture.json
# → Seeded paylater_e2e_test with 3 units of pay-later-e2e-ring-variant

# API: clean env, no --env-file, flag on for this process only
env -i PATH="$PATH" HOME="$HOME" NODE_ENV=test PORT=5091 \
  MONGODB_URI=mongodb://127.0.0.1:27419/paylater_e2e_test \
  CLIENT_ORIGIN=http://localhost:5191 ADMIN_ORIGIN=http://localhost:5191 \
  PAY_LATER_ORDERS_ENABLED=true ONLINE_PAYMENTS_ENABLED=false DEMONSTRATION_AVAILABILITY=false \
  AUTH_RATE_LIMIT_MAX=100 LOG_LEVEL=warn node src/server.js

# storefront proxied only to the local API
cd frontend && API_PROXY_TARGET=http://localhost:5091 VITE_CATALOGUE_SOURCE=live \
  npm run dev --workspace @jewellery/client -- --port 5191 --bypass-lock

PW_REUSE_SERVERS=1 E2E_CLIENT_PORT=5191 E2E_API_PORT=5091 E2E_PAY_LATER=1 \
  E2E_PAY_LATER_FIXTURE=/tmp/ayra-pay-later-fixture.json \
  npx playwright test tests/e2e/pay-later-order.spec.js
  ✓  [desktop-1440] › pay-later order journey › customer places a pay-later order and an administrator opens it (1.9s)
  2 skipped, 1 passed
```

Journey: add to bag via API → `/checkout` (saved default address) → Delivery → Payment (Pay
Later) → Review → **Place Order** → `POST /api/v1/orders` 201 `{ paymentMethod:'pay_later',
orderState:'confirmed', paymentState:'pending', sandbox:false, orderNumber:'AJ-20261216-0001' }`
→ `/order-confirmed/:id` shows the order number → admin `/admin/orders/:id` shows
"Order AJ-20261216-0001" → **Mark processing** → 200 `fulfilmentState:'processing'`.

Database read-back after the browser run:

```
orders    [{"orderNumber":"AJ-20261216-0001","totals":{"payablePaise":125000},"sandbox":false,
            "paymentMethod":"pay_later","amountPaidPaise":0,"orderState":"confirmed",
            "fulfilmentState":"processing","paymentState":"pending","reservation":{"state":"committed"},
            "audit":[{"event":"placed"},{"event":"confirmed"},{"event":"fulfilment-processing"}]}]
inventory [{"availableStock":2,"reservedStock":0}]      (seeded 3)
sequence  [{"_id":"AJ-20261216","seq":1}]
bag       [{"lines":[]}]                                (ordered line removed)
```

Without `E2E_PAY_LATER=1` the spec reports `3 skipped`.

## Remaining blockers / follow-ups (not fixed here)

- Pre-existing, unrelated live failures (also on `7ea4edd`): `commerce.live` production 401-vs-503,
  mutation `display` field, checkout validation query count; `vercelHandler` 401-vs-503;
  `productMedia` catalogue-import setup. Stale tests vs. earlier phases; not pay-later regressions.
- Admin order detail always renders the static "Commercial operations are disabled" notice
  (`OrderStudioUi.jsx` `OperationsNotice`), even when pay-later is on and fulfilment works. Copy
  should be flag-aware before launch.
- Staging verification with real catalogue stock and the production index migration still need
  to happen per `ORDER_PRODUCTION_RELEASE_PLAN.md`.

## Security checks

- Pay-later placement fail-closed when flag false (verified live: 503, no writes).
- Online payments stay off; sandbox initiation on pay-later orders → 503.
- Demonstration stock rejected even with pay-later on (verified live).
- Customer cancel scoped to owner (other customer 404); reason required for pay-later (409).
- Admin routes require admin session + trusted origin (customer cookie → 401).
- Idempotency `(ownerKey, requestKey)` verified under concurrent retries.
- Amounts are integer paise; `amountPaidPaise` 0; no fabricated payment references.
- E2E fixture script refuses non-loopback / non-`_test` URIs; fixture file written `0600` to `/tmp`.

## Production enabled?

**No.** Nothing deployed or pushed. `PAY_LATER_ORDERS_ENABLED=false` and
`ONLINE_PAYMENTS_ENABLED=false` remain the defaults in `backend/.env.example`; `backend/.env` was
not modified and does not set either flag. `true` was set only in the environment of the local
test process / isolated test server.
