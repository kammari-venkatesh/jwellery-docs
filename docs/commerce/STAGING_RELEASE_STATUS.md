# Release status — pay-later orders (existing infrastructure)

**Date:** 16 December 2026  
**Verdict:** **READY_FOR_CONTROLLED_PRODUCTION_DEPLOY** (Pay Later stays **disabled** until inventory/pricing eligibility)

New Atlas/Vercel/Firebase projects: **cancelled**. See `CONTROLLED_PRODUCTION_RELEASE.md`.

## Feature commits

| Repo | Branch | HEAD | PR | Checks |
|------|--------|------|----|--------|
| jwellery-backend | `feat/pay-later-orders` | `fe1bbe5` | [#2](https://github.com/ayrishfashionjewellery-lang/jwellery-backend/pull/2) | SUCCESS, MERGEABLE |
| jwellery-frontend | `feat/pay-later-orders` | `7a7b9ac` | [#3](https://github.com/ayrishfashionjewellery-lang/jwellery-frontend/pull/3) | SUCCESS, MERGEABLE |

## Existing infra (verified)

- Atlas `mqh7sqq.mongodb.net` — writable RS; DBs include `ayra_production` + `jewellery_dev`
- Production API ready: `https://jwellery-backend-theta.vercel.app/api/v1/ready`
- Domain / Firebase / Vercel Production projects already configured
- Same-cluster `jewellery_dev` is sufficient if further isolated rehearsal is needed
- Production `commerceorders` count: **0**

## Regression (reconfirmed)

| Suite | Result |
|-------|--------|
| Backend unit | 243 passed |
| Admin unit | 85 passed |
| Prior live + Playwright 3 viewports | passed (isolated local DB; not production) |

## Index plan (`ayra_production`, not applied yet)

Six additive `commerceorders` indexes pending (orderNumber, state filters, paymentLedger requestKey). `--apply` required before/at deploy so commerce readiness does not 503.

## Minimum steps remaining

1. Production flags already being set to `false` (Pay Later / online payments / demonstration).
2. `prepare-storage --plan/--apply ayra_production` (owner-approved write).
3. Merge PR #2 + #3 → Vercel Production deploy.
4. Verify `/ready`; keep ordering disabled.
5. Owner confirms inventory + pricing eligibility.
6. Then set `PAY_LATER_ORDERS_ENABLED=true` only. Keep Razorpay/`ONLINE_PAYMENTS_ENABLED=false`.

Do not create test orders in `ayra_production` before step 5–6.
