# Order lifecycle

## Domains (independent)

| Domain | Values |
|--------|--------|
| Order | `awaiting_payment` → `confirmed` \| `expired` \| `cancelled` |
| Payment | `pending` → `failed` \| `paid` \| `reconciliation_required` |
| Fulfilment | `unfulfilled` → `processing` → `packed` → `shipped` → `delivered` |
| Reservation | `held` → `committed` \| `released` |
| Refund | `none` → `requested` (sandbox paid path only) |

## Pay later (commercial)

```
Place Order
  → order confirmed, payment pending, fulfilment unfulfilled, stock committed
  → admin: prepare → pack → ship (+ carrier/tracking) → deliver
  → cancel (customer or admin) while unfulfilled (and optionally processing):
       restore stock, order cancelled, reason recorded, audit event
```

Payment may stay `pending` through delivery. Collecting money is out of band until online payments are enabled.

## Sandbox verified payment (tests only)

```
Place → awaiting_payment + held reservation
  → initiate payment + webhook paid → confirmed + committed
  → fulfilment prepare/ship/deliver (requires paid)
  → unpaid cancel/expire releases hold
```

## Audit trail

Each meaningful transition appends `{ event, actor, at [, note] }` to a bounded `audit` array (max 32). Cancellation stores `cancellationReason` and `cancelledBy` (`customer` \| `admin`).

## Eligibility cheat sheet

| Action | Pay later | Sandbox unpaid |
|--------|-----------|----------------|
| Customer cancel | confirmed + pending + unfulfilled | awaiting_payment/expired + pending/failed + unfulfilled |
| Admin fulfil | confirmed + committed + not reconciling | confirmed + **paid** + committed |
| Refund request | not offered | paid + unfulfilled only |
