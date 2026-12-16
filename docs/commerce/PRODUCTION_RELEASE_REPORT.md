# Production release report — 16 December 2026

## Verdict

**LIVE** — shopping bag and Pay Later checkout restored via stock-on-confirmation.

Catalogue pieces sell under `stockPolicy: confirm_on_order` without inventing Inventory counts. Orders confirm immediately with payment pending; administrators confirm physical availability afterwards.

## Merged PRs (stock-on-confirmation fix)

| PR | Repo | Merge commit | State |
|----|------|--------------|-------|
| [#3](https://github.com/ayrishfashionjewellery-lang/jwellery-backend/pull/3) | jwellery-backend | `b600457` | MERGED |
| [#6](https://github.com/ayrishfashionjewellery-lang/jwellery-frontend/pull/6) | jwellery-frontend | `24e52e6` | MERGED |

Earlier Pay Later merges: backend [#2](https://github.com/ayrishfashionjewellery-lang/jwellery-backend/pull/2), frontend [#3](https://github.com/ayrishfashionjewellery-lang/jwellery-frontend/pull/3) / [#5](https://github.com/ayrishfashionjewellery-lang/jwellery-frontend/pull/5).

## Production deployments

| App | Deployment | Status | Domain aliases |
|-----|------------|--------|----------------|
| Backend | `dpl_D7DV3FPKr4xDnPd4KRwUjHi7JouU` | Ready | `jwellery-backend-theta.vercel.app` |
| Frontend | `dpl_…` (fix/stock-on-confirmation merge) | Ready | `ayrishjewels.com`, `www.ayrishjewels.com` |

## Database (`ayra_production`)

- Enabled **154** active priced variants: `saleEnabled=true`, `stockPolicy=confirm_on_order`
- **Did not** change `Inventory.availableStock` (still 2 rows with stock > 0 for tracked pieces)
- Indexes from earlier `prepare-storage` apply remain in place

## Feature flags (Production)

| Flag | Value |
|------|-------|
| `PAY_LATER_ORDERS_ENABLED` | `true` |
| `ONLINE_PAYMENTS_ENABLED` | `false` |
| `DEMONSTRATION_AVAILABILITY` | `false` |

## Live verification (16 Dec 2026)

| Check | Result |
|-------|--------|
| Listing `availability` | `confirm-on-order` + `fulfilment: confirm_on_order` |
| PDP copy | “Available to order — stock confirmed by our team after you place the order.” |
| Shopping bag | Subtotal ₹1,899 (not ₹0); confirm-on-order note; quantity controls; **Proceed to Checkout enabled** |
| Checkout gate | Sign-in required for Place Order (guest bag preserved) |
| Razorpay | Disabled |

## Policy distinction

| Policy | Storefront | Inventory |
|--------|------------|-----------|
| `confirm_on_order` | Orderable; payment pending; ops confirm availability | No debit / no fabricated counts |
| `tracked` | Orderable only when `availableStock > 0` | Reserved on place |
| Demonstration | Browse-only when flag on | Never commercial |
