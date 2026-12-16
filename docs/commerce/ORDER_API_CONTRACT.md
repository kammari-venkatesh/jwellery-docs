# Order API contract (pay later + sandbox)

Base path: `/api/v1`. Envelopes, CSRF (trusted Origin), session cookies, and rate limits follow existing Phase 15/17 rules. Amounts are integer INR paise.

## Feature flags

| Env | Default | Gate |
|-----|---------|------|
| `PAY_LATER_ORDERS_ENABLED` | `false` | Payable pay-later quotes + placement |
| `ONLINE_PAYMENTS_ENABLED` | `false` | Reserved for future online providers |

When pay-later is off, `POST /checkout/quote` returns `status: incomplete` with blockers (no persistence).

## Customer

| Method | Path | Notes |
|--------|------|-------|
| POST | `/checkout/validate` | Cart validation only |
| POST | `/checkout/quote` | Payable when flag on + real stock |
| POST | `/orders` | Body `{ quoteId }` + `Idempotency-Key`. Pay-later → confirmed immediately |
| GET | `/me/orders` | Paginated owned summaries |
| GET | `/me/orders/:id` | Owned detail + snapshots |
| POST | `/orders/:id/cancellation` | Body `{ reason }` — pay-later confirmed/pending/unfulfilled |

Place response includes `id`, `orderNumber` (`AJ-YYYYMMDD-####`), `orderState`, `paymentState`, `paymentMethod`, `placedAt`, `sandbox`.

## Admin

| Method | Path | Notes |
|--------|------|-------|
| GET | `/admin/orders` | Filters: id, orderNumber, q, states, paymentMethod, sandbox |
| GET | `/admin/orders/stats` | KPI facet counts |
| GET | `/admin/orders/:id` | Full detail + audit + notes |
| POST | `/admin/orders/:id/fulfilment` | `prepare` \| `pack` \| `ship` \| `deliver` |
| POST | `/admin/orders/:id/cancellation` | Reason required for commercial |
| POST | `/admin/orders/:id/notes` | `{ body }` |
| POST | `/admin/orders/:id/reconcile` | Sandbox payment only |
| POST | `/admin/orders/reservations/expire` | Sandbox held reservations |

## Initial pay-later state

`orderState=confirmed`, `paymentMethod=pay_later`, `paymentState=pending`, `fulfilmentState=unfulfilled`, `amountPaidPaise=0`, `sandbox=false`, `paymentProvider=null`.
