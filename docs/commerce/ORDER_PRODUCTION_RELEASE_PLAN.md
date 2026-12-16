# Pay-later production release plan

## Do not enable by default

Production and preview deployments must ship with:

```
PAY_LATER_ORDERS_ENABLED=false
ONLINE_PAYMENTS_ENABLED=false
```

Demonstration availability should be set `false` before commercial launch (`DEMONSTRATION_AVAILABILITY=false`).

## Preconditions

1. Real inventory rows exist (not demonstration-only stock).
2. Replica-set MongoDB with transactions enabled.
3. CSRF origins cover www + admin hosts.
4. Ops runbook for cancel/restore and fulfilment transitions.
5. Legal/ops sign-off on Pay Later (no online capture).

## Enable sequence

1. Deploy code with flags **off**.
2. Verify health + existing catalogue/admin.
3. Staging: set `PAY_LATER_ORDERS_ENABLED=true`, place one order, confirm Mongo document, cancel restore, admin pack→ship→deliver.
4. Production: enable pay-later only after staging sign-off. Keep `ONLINE_PAYMENTS_ENABLED=false`.

## Rollback

1. Set `PAY_LATER_ORDERS_ENABLED=false` (quotes become incomplete; no new places).
2. Existing confirmed orders remain manageable via admin fulfilment/cancel.
3. Do not delete order collections.

## Out of scope this release

- Razorpay / UPI / cards
- Fabricated delivery ETAs or PIN serviceability
- Auto-enable on Vercel production
