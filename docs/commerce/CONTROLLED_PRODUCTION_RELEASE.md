# Controlled production release — existing infrastructure only

**Date:** 16 December 2026  
**Decision:** Stop new Atlas/Vercel/Firebase projects. Use the current cluster, Vercel apps, Firebase project, and `ayrishjewels.com`.

## Infrastructure verdict

| Component | Status |
|-----------|--------|
| Atlas cluster `*.mqh7sqq.mongodb.net` | Connected, writable primary |
| Production DB `ayra_production` | Healthy; live `/api/v1/ready` → 200 |
| Non-prod DB `jewellery_dev` (same cluster) | Sufficient for any remaining isolated verification |
| Vercel `jwellery-backend` / `jwellery-frontend` | Production Ready |
| Firebase admin + client env | Present on Production |
| Domain | `CLIENT_ORIGIN` / `ADMIN_ORIGIN` / `VITE_SITE_ORIGIN` → `https://ayrishjewels.com` |

**Separate DB on the same cluster is enough** if further staging is needed (`jewellery_dev` already exists). A second Atlas cluster is not required.

**Recommended path:** controlled production deploy with Pay Later **disabled**, then enable only after inventory/pricing eligibility sign-off.

## Connectivity evidence (no credentials printed)

- Local URI host suffix: `mqh7sqq.mongodb.net`
- Cluster DBs include `ayra_production` and `jewellery_dev`
- Production API: `https://jwellery-backend-theta.vercel.app/api/v1/ready` → ready, database up
- Production `commerceorders` estimated count: **0** (additive schema risk is low)
- Production catalogue: ~24 products, ~154 variants/inventories

## Schema compatibility

Pay-later fields (`chargeConfirmation`, `paymentLedger`, `orderNumber`, state enums) are **additive**. No document rewrite. No production customer orders exist yet.

### Indexes pending on both `jewellery_dev` and `ayra_production`

Verified via `prepare-storage --plan` on `jewellery_dev` and read-only index inspect on `ayra_production`:

- `commerceorders.orderNumber` (unique, partial `$type: string`)
- `commerceorders.orderState,placedAt`
- `commerceorders.paymentState,placedAt`
- `commerceorders.fulfilmentState,placedAt`
- `commerceorders.paymentMethod,placedAt`
- `commerceorders.publicId,paymentLedger.requestKey` (unique, partial)

**Critical:** After the new backend is live, commerce write readiness requires these indexes. Apply them **before or immediately after** production deploy, otherwise cart/orders can 503.

## Migration / rollback

### Migration (additive only)

```bash
cd backend
# Prefer: apply indexes while old production code still runs (safe), then merge.
# Or: merge, then apply within minutes before enabling Pay Later.
node scripts/prepare-storage.mjs --plan ayra_production
node scripts/prepare-storage.mjs --apply ayra_production
```

Use Production `MONGODB_URI` + `MONGODB_DB_NAME=ayra_production` from Vercel/local secrets. Never paste URI into chat. Confirm connected DB name prints/matches `ayra_production` before `--apply`.

### Rollback

1. Keep or set `PAY_LATER_ORDERS_ENABLED=false` (fail-closed; no new places).
2. Instant code rollback: Vercel → Redeploy previous Production deployment.
3. Leave new indexes in place (harmless to older code).
4. Do not drop collections or delete orders.

## PR and regression status

| Item | Result |
|------|--------|
| Backend PR [#2](https://github.com/ayrishfashionjewellery-lang/jwellery-backend/pull/2) `fe1bbe5` | MERGEABLE, Vercel SUCCESS |
| Frontend PR [#3](https://github.com/ayrishfashionjewellery-lang/jwellery-frontend/pull/3) `7a7b9ac` | MERGEABLE, Vercel SUCCESS |
| Backend unit | 243 passed |
| Admin unit | 85 passed |
| Live pay-later + Playwright 3 viewports | Completed earlier against isolated local DB (not production) |

Production currently runs older `main` (backend `7ea4edd` / frontend `e49539a` lineage). Feature code is not live yet.

## Production flags today

| Flag | Production |
|------|------------|
| `PAY_LATER_ORDERS_ENABLED` | unset → fail-closed off |
| `ONLINE_PAYMENTS_ENABLED` | unset → fail-closed off |
| `DEMONSTRATION_AVAILABILITY` | unset |

Set them explicitly to `false` on Production before merge for clarity.

## Minimum remaining steps to make order-management live

Do **not** create test orders in `ayra_production` until inventory/pricing eligibility is verified and Pay Later is intentionally enabled.

1. **Set Production env (explicit)** on `jwellery-backend`:  
   `PAY_LATER_ORDERS_ENABLED=false`, `ONLINE_PAYMENTS_ENABLED=false`, `DEMONSTRATION_AVAILABILITY=false`.
2. **Apply additive indexes** to `ayra_production` via `prepare-storage --plan` then `--apply` (confirm DB name first). Prefer before merge.
3. **Merge** backend PR #2 and frontend PR #3 into `main` (owner approval) — Vercel Production auto-deploys.
4. **Verify Production** `/api/v1/ready` = ready; Pay Later still disabled; catalogue/admin unaffected; Razorpay remains off.
5. **Owner eligibility check** on live catalogue: real stock, sellable pricing, no demonstration-only inventory for commercial SKUs.
6. **Enable** `PAY_LATER_ORDERS_ENABLED=true` on Production only after step 5. Keep `ONLINE_PAYMENTS_ENABLED=false`.
7. **First real order** (owner-driven): place → admin confirm charges → record payment → fulfil/cancel as needed. No fabricated test spam in production.

Optional same-cluster rehearsal (not required if accepting local live/E2E evidence): use `jewellery_dev` with flags on — never `ayra_production` for test orders.

## Explicitly out of scope

- New Atlas cluster / project  
- New Vercel project  
- DNS / domain changes  
- Razorpay  
- Paid upgrades  
- Enabling commercial ordering before inventory/pricing sign-off  
