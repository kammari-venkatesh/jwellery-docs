# Pay-later order architecture (Ayrish Jewels)

## Intent

Direct **Place Order** with immediate **Order Confirmed**. Payment is deferred (`pay_later`): `amountPaidPaise = 0`, `paymentState = pending`, `paymentProvider = null`. No Razorpay and no fabricated transaction IDs.

This path is **independent** of the existing sandbox verified-payment ledger used only in isolated test namespaces.

## Feature flags (fail closed)

| Flag | Default | Effect |
|------|---------|--------|
| `PAY_LATER_ORDERS_ENABLED` | `false` | Payable pay-later quotes and order placement |
| `ONLINE_PAYMENTS_ENABLED` | `false` | Reserved; online initiate/webhook stay blocked |

Production must leave both `false` until the release checklist in `ORDER_PRODUCTION_RELEASE_PLAN.md` is signed off.

## Modes

| Mode | When | Marker |
|------|------|--------|
| Sandbox payment | `NODE_ENV=test` + dedicated loopback DB + injected policy | `sandbox: true`, payment adapter |
| Pay later | Flag on + authenticated customer + real (non-demo) stock | `sandbox: false`, `paymentMethod: pay_later` |
| Incomplete quote | Flag off, demo stock, or missing shipping/tax policy for online | No persistence; blockers returned |

Demonstration stock never silently becomes commercial inventory. Pay-later placement calls `assertCommercialPurchase` and rejects demonstration lines.

## Initial order state (pay later)

- `orderState`: `confirmed`
- `paymentMethod`: `pay_later`
- `paymentState`: `pending`
- `fulfilmentState`: `unfulfilled`
- `amountPaidPaise`: `0`
- `sandbox`: `false`
- `paymentProvider` / `paymentReference`: unset
- `reservation.state`: `committed` (inventory deducted atomically at place)
- `orderNumber`: `AJ-YYYYMMDD-####` (daily atomic counter)

## Checkout quote

Server-authoritative prices (integer paise). Shipping and tax are stored as `0` with confirmation flags `pending_team` when delivery/tax policy is unconfigured — never fabricated PIN serviceability or ETA. Merchandise subtotal is always computed from catalogue.

Idempotency: `Idempotency-Key` + owner scope unique index. Same key + quote returns the original order; different quote conflicts.

## Inventory

1. Validate cart under catalogue lock  
2. Reserve (available → reserved)  
3. Commit (reserved → sold) in the same transaction as order insert  
4. Cancel before ship restores available stock once  

## Status domains

See `ORDER_LIFECYCLE.md`. Fulfilment no longer requires `paymentState === paid` for pay-later orders; it requires `orderState === confirmed`, committed reservation, and no reconciliation flag.

## Security

Existing CSRF (trusted Origin), session cookies, role guards, rate limits, and ownership filters remain. Pay-later does not weaken verified-payment webhook auth; online payments stay gated by `ONLINE_PAYMENTS_ENABLED`.

## Frontend copy

Allowed: Place Order, Order Confirmed, Payment Pending, My Orders.  
Forbidden: Submit Order Request, Awaiting approval, fake paid receipts.
