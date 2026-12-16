# Staging release status — pay-later orders

**Date:** 16 December 2026  
**Code verdict for merge/staging prep:** feature branches pushed (see below)  
**Isolated staging deploy:** **BLOCKED** pending owner-provided staging MongoDB and Vercel staging/preview env

## Pushed commits

| Repo | Branch | HEAD |
|------|--------|------|
| jwellery-backend (client) | `feat/pay-later-orders` | `fe1bbe5` (includes payment ledger) |
| jwellery-frontend (client) | `feat/pay-later-orders` | `7a7b9ac` |

Prior audit HEADs `f39e1f5` / `4af40b2` / `3abde0c` remain ancestors.

## Why staging deploy is blocked

1. **No Vercel CLI** in this environment (`vercel` not installed). Preview/staging deploys need CLI or dashboard action.
2. **No isolated staging MongoDB URI** was provided. Using production Atlas would violate the isolation rule.
3. Creating a new paid Atlas/Vercel project requires explicit approval.

### What is ready once you provide staging credentials

```bash
# Backend staging env (example)
PAY_LATER_ORDERS_ENABLED=false   # first deploy
ONLINE_PAYMENTS_ENABLED=false
MONGODB_URI=<staging-replica-set-uri>/<staging_db>
CLIENT_ORIGIN=https://<staging-frontend>
ADMIN_ORIGIN=https://<staging-frontend>
DEMONSTRATION_AVAILABILITY=false

# Then:
node scripts/prepare-storage.mjs --plan <staging_db>
node scripts/prepare-storage.mjs --apply <staging_db>
# Redeploy backend, then enable PAY_LATER_ORDERS_ENABLED=true on staging only
```

## Local verification completed (this phase)

| Suite | Result |
|-------|--------|
| Backend unit | 243 passed |
| Live pay-later (incl. manual payment) | 10/10 |
| Admin unit | 85 passed |
| Playwright mobile-390 / tablet-768 / desktop-1440 | **3/3 passed** (`--workers=1`) |

Screenshots: `docs/commerce/evidence/responsive-e2e/`

## Manual payment

- `POST /admin/orders/:id/charges` — confirm shipping/tax → determined payable  
- `POST /admin/orders/:id/manual-payments` — external cash/bank/UPI ledger  
- Paid only when outstanding reaches 0  
- Distinct from provider-verified payments (`source: manual_external`)

## Production flags

Remain **disabled**. Do not enable without approval.
