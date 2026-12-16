# Production release report — 16 December 2026

## Verdict

**BLOCKED_ON_INVENTORY** for Pay Later activation.

Code is **live on ayrishjewels.com**. Database indexes applied. Pay Later flag remains **false** because every catalogue variant has `availableStock = 0` (do not fabricate stock).

## Merged PRs

| PR | Repo | Merge commit | State |
|----|------|--------------|-------|
| [#2](https://github.com/ayrishfashionjewellery-lang/jwellery-backend/pull/2) | jwellery-backend | `91347c7` | MERGED |
| [#3](https://github.com/ayrishfashionjewellery-lang/jwellery-frontend/pull/3) | jwellery-frontend | `2376305` | MERGED |

Feature HEADs included: backend `235effb`, frontend `7a7b9ac`.

## Production deployments

| App | Deployment | Status | Domain aliases |
|-----|------------|--------|----------------|
| Backend | `dpl_8q8dCfVeybpkroBmwAx4abHExuzf` | Ready | `jwellery-backend-theta.vercel.app` |
| Frontend | `dpl_6LkoQiXdWQecPX6WiamqPCtRjkso` | Ready | `ayrishjewels.com`, `www.ayrishjewels.com` |

Production `main` tips: backend `91347c7`, frontend `2376305`.

## Database migration

- Target confirmed: **`ayra_production`** on existing Atlas RS `atlas-vhmj70-shard-0`
- `prepare-storage --plan` then `--apply` completed
- Storage verification: Authentication, catalogue and commerce storage verified
- Counts unchanged after apply: products 24, users 2, inventories 154, commerceorders 0
- Live `/api/v1/ready/writes` → authentication/catalogue/**commerceStorage** all **up**

### Rollback

1. Keep/set `PAY_LATER_ORDERS_ENABLED=false`
2. Vercel → Redeploy previous Production deployment
3. Leave additive indexes in place (safe)

## Feature flags (Production)

| Flag | Value |
|------|-------|
| `PAY_LATER_ORDERS_ENABLED` | `false` |
| `ONLINE_PAYMENTS_ENABLED` | `false` |
| `DEMONSTRATION_AVAILABILITY` | `false` |

## Live website verification

| Check | Result |
|-------|--------|
| `https://ayrishjewels.com` serves new frontend | Yes (alias on new deploy) |
| `/api/v1/ready` via domain rewrite | ready, database up |
| `/api/v1/ready/writes` | commerceStorage up |
| Sign-in | Live (Google + email) |
| Shopping Bag | Live; bag lines show “Currently unavailable” (zero stock) |
| `/payment-info` | Live Pay Later copy present |
| `/admin/orders` | Redirects to admin login (auth required; no credentials used) |
| Production test order | **Not created** (awaiting approval) |

Screenshots: `docs/commerce/evidence/production-release/`

## Inventory blocker (requires owner approval)

**All 154 active variants have `availableStock: 0`.** Pricing is present (e.g. rings ₹1,999–₹2,299; bracelets up to ₹2,499). Product IDs are `demo-*` catalogue SKUs.

| Product publicId | Variants | Stocked |
|------------------|----------|---------|
| demo-ring-01 … demo-ring-06 | 119 combined | 0 |
| demo-earrings-01 … 06 | 12 | 0 |
| demo-necklace-01 … 06 | 11 | 0 |
| demo-bracelet-01 … 06 | 12 | 0 |

Full dump: `docs/commerce/evidence/production-release/ZERO_STOCK_BLOCKER.json`

### Owner decision needed

Reply with stock quantities to apply (example):

`SET_STOCK demo-ring-01=5 demo-earrings-01=3 …`

or approve a uniform quantity for all sellable variants. After genuine stock is written, agent will:

1. Set `PAY_LATER_ORDERS_ENABLED=true` on Production only  
2. Redeploy/restart backend so the flag loads  
3. Re-verify bag → checkout Pay Later UI on ayrishjewels.com  
4. Pause again before any real production test order  

Razorpay stays disabled. No new clusters/projects/DNS/Firebase changes.
