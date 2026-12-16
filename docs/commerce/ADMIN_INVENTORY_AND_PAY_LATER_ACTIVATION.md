# Admin inventory path + Pay Later activation checklist

**Date:** 16 December 2026  
**Production site:** https://ayrishjewels.com  
**Admin:** https://ayrishjewels.com/admin

Do **not** fabricate stock. Configure only genuine quantities for pieces you intend to sell.

## Exact admin navigation

### A. Update stock (per variant)

1. Open https://ayrishjewels.com/admin and sign in.
2. Left nav → **Operations** → **Inventory**  
   URL: https://ayrishjewels.com/admin/inventory
3. Optional filters: search (name/SKU), stock scope (`Out of stock`), product status.
4. On a row → **Adjust**.
5. Choose **Set available** (or Add / Remove).
6. Enter quantity + reason (required) → save.
7. Confirm **Available** and **Stock status** update in the ledger.

Displayed columns today: product name, finish/size (variant description), SKU, available, reserved, stock status, sale/status hints, Adjust.

### B. Enable / disable sales (per variant)

Stock alone is **not** enough. Storefront purchase requires `saleEnabled === true`.

1. Left nav → **Catalogue** → **Products**  
   URL: https://ayrishjewels.com/admin/products
2. Open a product → **Variants**  
   URL pattern: https://ayrishjewels.com/admin/products/{productId}/variants  
   (Also linked from Inventory row → product name.)
3. **Edit** the variant.
4. Status = **Active**.
5. Check **Available for sale (requires Active status)** → save.

### C. Product-level visibility

1. **Catalogue** → **Products** → open product  
   URL: https://ayrishjewels.com/admin/products/{productId}
2. Publish / keep status **Active** (Draft/Archived hide from storefront catalogue).

### D. Orders after Pay Later is on

**Operations** → **Orders** → https://ayrishjewels.com/admin/orders

## Purchasing eligibility (all must be true)

| Layer | Requirement |
|-------|-------------|
| Product | `status === 'active'` (no product-level `saleEnabled`; publish needs image + taxonomy + ≥1 active priced variant) |
| Variant | `status === 'active'` |
| Variant | `saleEnabled === true` (toggle only on Variants editor — **not** on Inventory) |
| Variant | `pricePaise > 0` |
| Inventory | `availableStock > 0` |
| Platform | `PAY_LATER_ORDERS_ENABLED=true` |
| Platform | `ONLINE_PAYMENTS_ENABLED=false` (keep) |
| Platform | `DEMONSTRATION_AVAILABILITY=false` (keep — demonstration stock is simulated and never commercially orderable) |

Inventory **Adjust** changes stock only; it does not flip `saleEnabled` or status.

## Production snapshot (read-only, before your edits)

| Check | Current |
|-------|---------|
| Products active | 24 / 24 |
| Variants active | 154 / 154 |
| `saleEnabled` | **0 / 154** (all false) |
| `availableStock > 0` | **0 / 154** |
| Pay Later flag | `false` |

Until you set stock **and** enable sale on chosen variants, bag lines stay “Currently unavailable” and Place Order cannot succeed.

## Bulk updates

Existing admin supports **individual** Adjust and per-variant sale toggle only.  
There is **no** multi-select bulk stock API/UI today. For many SKUs, use Inventory → Adjust repeatedly (Set available), then Variants → enable sale on each sellable SKU.

Atomic allocate / cancel-restore / oversell prevention remains in the commerce reservation layer (unchanged).

## After you finish inventory + sale flags

Reply with one of:

- `INVENTORY_READY` — you configured genuine stock + saleEnabled on the SKUs you want live  
- or list SKUs / products that should sell

Then the agent will (without creating a test order unless you approve):

1. Re-check production DB eligibility counts (read-only).
2. Set Production `PAY_LATER_ORDERS_ENABLED=true` (online payments stay false).
3. Confirm backend reload / ready.
4. Browser-verify live checkout shows Pay Later and Place Order for an in-stock, sale-enabled piece.
5. Pause before any real production order.

## What not to do

- No new Mongo/Vercel/staging  
- No Razorpay  
- No automatic stock assignment to all 154 variants  
- No production test order without explicit approval  
