# Order / pay-later test results

Date: 2026-03-16 (local verification)

## Implemented

| Suite | Result | Notes |
|-------|--------|-------|
| `backend` `payLaterOrders.test.js` | PASS | Flags fail closed; blockers; policy shape |
| `backend` `env.test.js` | PASS | Existing env contract + new commerce defaults |
| `backend` `commerceFoundation.test.js` | PASS | Sandbox foundation unchanged |
| `frontend/client` checkoutGate / checkoutLayout / phase12Checkout | PASS (17) | Updated for Pay Later UI; Place Order stays disabled when quote incomplete |
| Playwright `pay-later-order.spec.js` | SKIPPED by default | Requires `E2E_PAY_LATER=1` + isolated inventory |
| Live Mongo pay-later place / cancel / fulfil | BLOCKED locally | Needs replica-set DB + `PAY_LATER_ORDERS_ENABLED=true` + real stock (not demo) |

## Security checks (code-level)

- Pay-later placement fail-closed when flag false (`503` / incomplete quote).
- Online payments remain sandbox-gated; `ONLINE_PAYMENTS_ENABLED` defaults false.
- Demonstration stock still rejected by `assertCommercialPurchase`.
- Customer cancel ownership via session + order scope; reason required for commercial.
- Admin routes retain trusted Origin + admin role.
- Idempotency unique index `(ownerKey, requestKey)` preserved.
- Amounts remain integer paise; no fabricated payment references.

## Performance

No new production load test run. Order-number allocation is a single `findOneAndUpdate` `$inc` inside the existing commerce transaction.

## Production enabled?

**No.** Defaults remain `PAY_LATER_ORDERS_ENABLED=false` and `ONLINE_PAYMENTS_ENABLED=false`.
