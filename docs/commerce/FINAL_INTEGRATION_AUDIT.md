# Ayrish Jewels — Final Integration Audit (Pay-Later Orders)

**Audit date:** 16 December 2026  
**Auditor role:** Independent QA / MERN architect / production reliability  
**Verdict:** **READY_FOR_STAGING**

Production Pay Later and online payment flags remain **disabled**. Nothing was pushed or deployed.

---

## 1. Verdict summary

| Gate | Result |
|------|--------|
| Code vs master requirements | Pass after defect fixes in this audit |
| Live Mongo persistence | Pass (`AJ-20261216-0001`, confirmed / pending / ₹0) |
| Customer → admin Playwright | Pass (desktop-1440) |
| Unit regression | Pass (backend 241, client 430, admin 85) |
| Live pay-later suite | Pass (9/9) |
| Index migration dry-run | Pass (`prepare-storage --plan` / `--apply` on isolated DB) |
| Production flags | Fail-closed (`false`) |
| Deploy / push | Not done (awaiting approval) |

---

## 2. Requirements coverage matrix

| # | Criterion | Result | Evidence |
|---|-----------|--------|----------|
| 1 | Place Order → confirmed, pay_later, payment pending, amountPaid 0, unfulfilled | **PASS** | Live API place 201; Mongo `{orderState:confirmed,paymentState:pending,amountPaidPaise:0}` |
| 2 | Unique concurrency-safe order number | **PASS** | `AJ-YYYYMMDD-####` via `$inc` sequence; IST day key |
| 3 | Idempotent place | **PASS** | Live suite concurrent same-key → one order |
| 4 | Inventory allocate / restore once | **PASS** | Live suite allocate + cancel restore |
| 5 | Demo stock blocked in real mode | **PASS** | Live suite + `assertCommercialPurchase` |
| 6 | Flags fail-closed | **PASS** | Env defaults false; online capability forced false until provider wired |
| 7 | Order Confirmed fetches persisted order + animation + reduced motion | **PASS** | Page + Playwright; screenshots in `evidence/` |
| 8 | My Orders + cancel | **PASS** | AccountCommerce + live cancel tests |
| 9 | Checkout: shell, delivery, Pay Later only, review, place | **PASS** | CheckoutPage; E2E |
| 10 | Bag reconciliation after order | **PASS** | BagContext `removeOrderedLines` |
| 11 | No order-request terminology | **PASS** | Checkout/confirmation copy updated; supporting pages corrected |
| 12 | Admin list/search/filter/KPIs + revenue excludes unpaid | **PASS** | Stats + list; `collectedRevenuePaise:0` with pending pay-later |
| 13 | Admin detail address + coordinates | **PASS** | Detail returns contact + lat/lng (audit fix) |
| 14 | Fulfil prepare/pack/ship/deliver | **PASS** | Backend + UI; E2E covers Start Processing |
| 15 | Admin cancel + mandatory reason + restore | **PASS** | Cancel UI + live restore (audit fix) |
| 16 | Capability banner from server | **PASS** | `capabilities.payLaterOrders/onlinePayments` |
| 17 | Security: ownership, CSRF, roles, no fake payment | **PASS** | Live cross-customer 404; online path fail-closed |

---

## 3. Defects found by independent audit and fixed

| ID | Defect | Fix |
|----|--------|-----|
| D1 | Admin detail stripped contact/address | Detail returns full admin payload; list stays PII-light |
| D2 | No admin cancel / notes UI | Cancel + note controls on OrderDetailPage |
| D3 | KPIs counted sandbox `awaiting_payment` only | Stats-driven KPIs + pending payments + collected revenue |
| D5 | Search UUID-only; list showed UUID | Search by order number / UUID / email / mobile; list shows `orderNumber` |
| D6 | “Total payable” while charges pending | Relabelled merchandise total + team confirmation copy |
| D7 | Policy copy said no orders | Supporting pages updated |
| D8 | `ONLINE_PAYMENTS_ENABLED` advertised online capture | Capability always `onlinePayments:false` until provider exists |
| D9 | Confirmed page ignored order state; signed-out error | Uses live states; redirects to sign-in |
| — | Order numbers used UTC day | Switched to Asia/Kolkata business date |

**Accepted staging limitation (documented, not blocking):** there is still no admin UI to record out-of-band payment collection (`amountPaidPaise` / `paymentState=paid`). Collected revenue correctly stays ₹0 for unpaid pay-later orders. Add before production activation if ops need to mark collections in-panel.

---

## 4. Actual test counts

| Suite | Result |
|-------|--------|
| Backend unit (`vitest run`) | **21 files / 241 passed** |
| Client unit | **44 files / 430 passed** |
| Admin unit | **15 files / 85 passed** |
| Live pay-later (`payLaterOrders.live.test.js`) | **9/9 passed** (replica set `127.0.0.1:27419`) |
| Playwright `pay-later-order.spec.js` desktop-1440 | **1 passed** (`E2E_PAY_LATER=1`, isolated servers) |
| Full live suite (pre-existing) | Known non-regression failures on pre-pay-later baseline — not re-blocked here |

---

## 5. Customer → admin E2E evidence

Isolated stack:

- Mongo replica set `127.0.0.1:27419` / DB `paylater_e2e_test`
- API `PORT=5091` with `PAY_LATER_ORDERS_ENABLED=true` (process-only)
- Storefront `5191` proxied to that API
- Fixture from `backend/scripts/seed-pay-later-e2e.mjs`

Journey verified:

1. Authenticated customer adds fixture SKU to bag  
2. Checkout Contact → Delivery → Pay Later → Review → **Place Order**  
3. HTTP 201 with `confirmed` / `pay_later` / `pending` / order number  
4. Order Confirmed page shows number  
5. Admin opens detail; **Start Processing** → `fulfilmentState=processing`, payment still `pending`

Screenshots: `docs/commerce/evidence/`

- `checkout-desktop.png`, `checkout-tablet.png`
- `order-confirmed-desktop.png`, `order-confirmed-mobile.png`
- `my-orders-desktop.png`
- `admin-orders-desktop.png`, `admin-order-detail-desktop.png`

---

## 6. Database persistence evidence

Direct Mongo read after API place:

```text
orderNumber: AJ-20261216-0001
orderState: confirmed
paymentState: pending
amountPaidPaise: 0
paymentMethod: pay_later
deliveryAddress.city: Pune
deliveryAddress.latitude: 18.5204
```

Admin list/detail retrieved the same order with customer name, city, piece count, contact, and coordinates.

---

## 7. Performance measurements (isolated API, loopback)

Measured with authenticated fixture session against `127.0.0.1:5091` (not production):

| Operation | Latency |
|-----------|---------|
| Add to bag | **8.4 ms** |
| Get bag | **2.2 ms** |
| Quantity update | **7.9 ms** |
| Remove from bag | **7.1 ms** |
| Checkout quote | **6.8 ms** |
| Place order | **25.2 ms** |
| Admin stats | **6.4 ms** |
| Admin order list | **2.2 ms** |

Optimistic UI remains client-side for bag mutations; these are authoritative API round-trips on localhost.

---

## 8. Security findings

| Check | Result |
|-------|--------|
| Customer cannot read another customer’s order | Pass (live) |
| Admin routes require admin session cookie (`ayra_admin_session`) | Pass |
| Trusted Origin / CSRF on writes | Preserved |
| Online payment initiate outside test | Fail-closed / unavailable |
| No fake payment references on pay-later place | Pass |
| Feature flags default false | Pass |
| Capability banner does not claim online payments enabled | Pass (forced false) |

---

## 9. Git commits (local only — not pushed)

### Backend `feat/pay-later-orders`

Prior feature commits through `ffcfbee`, plus this audit’s commit (see `git log`).

### Frontend `feat/pay-later-orders`

Prior feature commits through `ea93277`, plus this audit’s commit.

### Parent docs `feature/pay-later-orders`

Audit report, evidence screenshots, release updates.

---

## 10. Production release preparation

See `ORDER_PRODUCTION_RELEASE_PLAN.md` (updated). Highlights:

### Required env (remain disabled until activation)

```env
PAY_LATER_ORDERS_ENABLED=false
ONLINE_PAYMENTS_ENABLED=false
```

### Indexes / migration

- Run `node scripts/prepare-storage.mjs --plan <dbName>` then `--apply <dbName>` against the **staging** replica set with explicit `MONGODB_URI`.
- Dry-run on empty loopback DB completed with: `Authentication, catalogue and commerce storage verified`.
- Critical: `commerceorders.orderNumber` must use **partial filter** (not sparse).

### Deployment sequence (do not execute without approval)

1. Deploy **backend** with flags **false**  
2. Run `prepare-storage --apply` on staging DB  
3. Deploy **frontend** (client + admin)  
4. Staging verification checklist (below)  
5. Only then consider enabling `PAY_LATER_ORDERS_ENABLED=true` on staging  

### Rollback

Set `PAY_LATER_ORDERS_ENABLED=false`. Existing confirmed orders remain admin-manageable; no new places.

### Staging verification checklist

- [ ] prepare-storage verified on staging RS  
- [ ] Flags still false until intentional enable  
- [ ] Place one fixture order with real sale-enabled stock  
- [ ] Confirm Mongo document + admin detail address  
- [ ] Cancel restores stock once  
- [ ] Collected revenue excludes unpaid  
- [ ] Online payment routes still unavailable  

### Production activation checklist (owner approval required)

- [ ] Real catalogue stock + pricing approved  
- [ ] Shipping/tax ops process agreed  
- [ ] Privacy/terms copy legal-reviewed  
- [ ] Staging E2E signed off  
- [ ] Explicit approval to set `PAY_LATER_ORDERS_ENABLED=true`  
- [ ] Online payments remain false until Razorpay phase  

---

## 11. Remaining blockers

| Item | Severity | Owner |
|------|----------|-------|
| Push / deploy not requested | Process | You |
| Staging RS migration not run against shared staging Atlas | Required before staging enable | Ops |
| Out-of-band “mark payment collected” admin action | Nice-to-have before prod | Product |
| Full live suite pre-existing failures unrelated to pay-later | Tech debt | Eng |

---

## 12. Final verdict

# READY_FOR_STAGING

Ready to push feature branches and deploy to **staging with flags off**, then run staging verification.  
**Not** production-ready for flag enablement until staging sign-off and owner approval.
