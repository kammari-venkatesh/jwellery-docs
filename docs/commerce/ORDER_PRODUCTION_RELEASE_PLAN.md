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
6. **Index migration before traffic:** run `backend/scripts/prepare-storage.mjs --plan` then `--apply` on the target DB so new `CommerceOrder` indexes (orderNumber, state filters, paymentMethod) exist. Until applied, `checkCommerceStorage()` fails and the whole customer commerce surface (`/me/cart`, addresses, orders) returns 503 — not only placement. The `orderNumber` index is unique with `partialFilterExpression: { orderNumber: { $type: 'string' } }` (never sparse; readiness rejects sparse indexes). If an earlier dry run created a sparse `orderNumber_1`, drop it before `--apply`. Verified locally from a pre-feature database: `--apply` ends with "Authentication, catalogue and commerce storage verified".

## Enable sequence

1. Deploy code with flags **off**.
2. Apply additive indexes via `prepare-storage.mjs --apply` and confirm readiness (commerce writes available).
3. Verify health + existing catalogue/admin.
4. Staging: set `PAY_LATER_ORDERS_ENABLED=true`, place one order, confirm Mongo document, cancel restore, admin pack→ship→deliver.
5. Production: enable pay-later only after staging sign-off. Keep `ONLINE_PAYMENTS_ENABLED=false`.

## Rollback

1. Set `PAY_LATER_ORDERS_ENABLED=false` (quotes become incomplete; no new places).
2. Existing confirmed orders remain manageable via admin fulfilment/cancel.
3. Do not delete order collections.

## Staging deploy sequence (approval required before push)

1. Push `feat/pay-later-orders` backend and frontend (no force-push).
2. Deploy backend to staging with `PAY_LATER_ORDERS_ENABLED=false` and `ONLINE_PAYMENTS_ENABLED=false`.
3. Run `MONGODB_URI=… node scripts/prepare-storage.mjs --plan <stagingDb>` then `--apply <stagingDb>`.
4. Confirm readiness / commerce writes available with flags still off.
5. Deploy frontend (client + admin) to staging.
6. Optional staged enable: set `PAY_LATER_ORDERS_ENABLED=true` on staging only; place one real-stock order; verify Mongo + admin address + cancel restore.
7. Keep production flags false until separate owner approval.

Independent audit verdict: **READY_FOR_STAGING** — see `FINAL_INTEGRATION_AUDIT.md`.

## Out of scope this release

- Razorpay / UPI / cards
- Fabricated delivery ETAs or PIN serviceability
- Auto-enable on Vercel production
- Admin “mark payment collected” for out-of-band pay-later capture (collected revenue correctly stays ₹0 until added)
